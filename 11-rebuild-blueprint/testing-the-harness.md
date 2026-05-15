# Testing the Harness

> **TL;DR**
>
> Test pyramid: (1) **Unit** -- pure functions (sanitize, prompt, compaction); (2) **Integration with mock** -- engine + mock anthropic client; (3) **Integration with real cheap model** -- haiku, costs <$0.01/run; (4) **Property tests** -- pair invariant, max turns; (5) **Snapshot tests** -- prompt drift. Total ~30 tests cover 80% of functionality.

---

## 1. Test layers

```
        +-------------------+
        |  Snapshot tests   |  prompt output
        +-------------------+
        |  Property tests   |  invariants
        +-------------------+
        |  Integration real |  cheap haiku
        +-------------------+
        |  Integration mock |  fast
        +-------------------+
        |  Unit             |  pure functions
        +-------------------+
```

---

## 2. Unit tests -- pure functions

```python
def test_sanitize_orphan_tool_use():
    # last assistant message has tool_use, no follow-up tool_result
    msgs = [
        ConversationMessage(role="user", content="hi"),
        ConversationMessage(role="assistant", content=[
            TextBlock(text="ok"),
            ToolUseBlock(name="bash", input={"cmd": "ls"}),
        ]),
    ]
    out = sanitize(msgs)
    assert len(out) == 1   # orphan trimmed


def test_build_prompt_includes_memory():
    p = build_system_prompt(cwd=".", memory_content="key fact")
    assert "key fact" in p
    assert "Project Memory" in p


def test_pair_safe_boundary():
    msgs = [...]
    b = _find_pair_safe_boundary(msgs, keep_last_n=4)
    # assert b doesn't split pair
```

Fast. Run on every save.

---

## 3. Mock client

```python
class MockAnthropicClient:
    def __init__(self, responses):
        self.responses = responses
        self.calls = []

    @property
    def messages(self):
        return self

    def stream(self, **kwargs):
        self.calls.append(kwargs)
        idx = len(self.calls) - 1
        return MockStream(self.responses[idx])


class MockStream:
    def __init__(self, events):
        self.events = events

    async def __aenter__(self):
        return self

    async def __aexit__(self, *a):
        pass

    async def __aiter__(self):
        for e in self.events:
            yield e
```

Build canned event sequences.

---

## 4. Integration test with mock

```python
@pytest.mark.asyncio
async def test_simple_message_no_tool():
    events = [
        mock_message_start(),
        mock_text_delta("Hello"),
        mock_text_delta("!"),
        mock_message_stop(input_tokens=10, output_tokens=5),
    ]
    client = MockAnthropicClient([events])

    engine = QueryEngine(session_id="t", api_client=client)
    captured = [e async for e in engine.submit_message_stream("hi")]
    texts = [e.text for e in captured if e.type == "assistant_text"]
    assert "".join(texts) == "Hello!"


@pytest.mark.asyncio
async def test_tool_call_and_result():
    turn1 = [
        mock_message_start(),
        mock_tool_use_start("tool-1", "bash"),
        mock_input_delta('{"command":'),
        mock_input_delta('"ls"}'),
        mock_content_stop(),
        mock_message_stop(),
    ]
    turn2 = [
        mock_message_start(),
        mock_text_delta("Done."),
        mock_message_stop(),
    ]
    client = MockAnthropicClient([turn1, turn2])

    engine = QueryEngine(
        session_id="t",
        api_client=client,
        permission_mode=PermissionMode.FULL_AUTO,
    )
    events = [e async for e in engine.submit_message_stream("list files")]
    tool_starts = [e for e in events if e.type == "tool_call_start"]
    assert len(tool_starts) == 1
    assert tool_starts[0].tool_name == "bash"
```

---

## 5. Integration with cheap model

```python
@pytest.mark.integration
@pytest.mark.asyncio
async def test_real_haiku_simple_task(tmp_path):
    engine = QueryEngine(
        session_id="real-test",
        model="claude-3-5-haiku-20241022",   # cheap
        cwd=str(tmp_path),
        permission_mode=PermissionMode.FULL_AUTO,
        session_dir=tmp_path / "sessions",
    )
    
    # create a file
    (tmp_path / "test.txt").write_text("Hello, harness!")
    
    events = []
    async for event in engine.submit_message_stream("read test.txt and tell me what it says"):
        events.append(event)
    
    tool_calls = [e for e in events if e.type == "tool_call_start"]
    assert any(e.tool_name == "read_file" for e in tool_calls)
    
    # final text should mention the file content
    final_text = "".join(e.text for e in events if e.type == "assistant_text")
    assert "harness" in final_text.lower()
```

Run sparingly. Costs ~$0.001 per run.

Marker: `@pytest.mark.integration` -- skipped in CI default.

---

## 6. Property test -- pair invariant

```python
from hypothesis import given, strategies as st


@given(st.lists(st.from_type(ConversationMessage), min_size=0, max_size=20))
def test_sanitize_preserves_pair(messages):
    out = sanitize(messages)
    # property: no tool_use without immediate following tool_result
    for i, msg in enumerate(out):
        if isinstance(msg.content, list):
            for block in msg.content:
                if isinstance(block, ToolUseBlock):
                    # find tool_result in next message
                    if i + 1 >= len(out):
                        pytest.fail(f"orphan tool_use at end: {block.id}")
                    next_msg = out[i + 1]
                    if not isinstance(next_msg.content, list):
                        pytest.fail("orphan tool_use, no tool_result block")
                    matching = [
                        b for b in next_msg.content
                        if isinstance(b, ToolResultBlock) and b.tool_use_id == block.id
                    ]
                    assert matching, f"no tool_result for {block.id}"
```

Hypothesis generates random conversations, checks property.

---

## 7. Snapshot test -- prompt

```python
def test_prompt_snapshot_no_memory(snapshot):
    p = build_system_prompt(cwd="/fake/path")
    p = _normalize_dates(p)
    snapshot.assert_match(p, "prompt_no_memory.txt")


def test_prompt_snapshot_with_memory(snapshot):
    p = build_system_prompt(
        cwd="/fake/path",
        memory_content="- uses pytest\n- main branch is `main`",
    )
    p = _normalize_dates(p)
    snapshot.assert_match(p, "prompt_with_memory.txt")


def _normalize_dates(s: str) -> str:
    return re.sub(r"\d{4}-\d{2}-\d{2}", "DATE_PLACEHOLDER", s)
```

`pytest-snapshot`. Updates with `--snapshot-update`.

Catches prompt drift. CI fails if prompt changed unintentionally.

---

## 8. Test fixtures

```python
@pytest.fixture
def tmp_workspace(tmp_path):
    """Isolated temp workspace with sample files."""
    (tmp_path / "README.md").write_text("# Test Project\n")
    (tmp_path / "main.py").write_text("print('hello')\n")
    return tmp_path


@pytest.fixture
def mock_engine(tmp_workspace):
    """Engine with mocked client, FULL_AUTO permission, isolated session."""
    client = MockAnthropicClient([])
    return QueryEngine(
        session_id="test",
        cwd=str(tmp_workspace),
        api_client=client,
        permission_mode=PermissionMode.FULL_AUTO,
        session_dir=tmp_workspace / "sessions",
    )
```

Reusable across tests.

---

## 9. Test invariants

Beyond properties: invariants to assert in tests:

- `len(messages) >= len(turn_count) - 1` (each turn = 2 messages: user, assistant)
- After any turn: last message is `assistant` (or compaction summary)
- Tool result follows tool use
- Max turn cap respected
- `_messages` and JSONL agree (mod sanitization)

---

## 10. Coverage targets

```bash
pytest --cov=miniharness --cov-report=html
```

Aim for:

| Module | Target |
|--------|--------|
| types.py | 95% |
| store.py | 90% |
| prompt.py | 100% |
| permission.py | 85% |
| compaction.py | 90% |
| runtime.py | 80% (some hard to mock) |
| engine.py | 80% |
| tools/* | 90% |

---

## 11. Run pattern

```bash
# fast unit + mock
pytest -m "not integration" -q

# with coverage
pytest --cov

# integration (uses real API)
pytest -m integration

# specific file
pytest tests/test_engine.py -v

# update snapshots
pytest --snapshot-update
```

CI runs first two. Manual runs last.

---

## 12. Pattern phai theo

### PATTERN -- Pyramid

Many fast unit, fewer mocks, sparse integration.

### PATTERN -- Mark integration tests

Skip in fast CI loops.

### PATTERN -- Property tests for invariants

Catch edge cases manually missed.

### PATTERN -- Snapshot tests for prompts

Drift detection.

### PATTERN -- Fixtures for setup

Isolated workspace per test.

---

## 13. Anti-pattern

> WARNING -- All tests hit real API:
>
> $$$ + flaky + slow.

> WARNING -- No mock framework:
>
> Hard to test edge cases.

> WARNING -- Snapshot tests with non-deterministic content:
>
> CI flaky. Normalize dates / UUIDs.

> WARNING -- No property tests:
>
> Invariants implicit. Bugs slip.

---

## 14. Related

- [minimal-loop-300-loc](./minimal-loop-300-loc.md)
- [compaction-impl](./compaction-impl.md)
- [chapter 5 openharness-sanitize-history](../05-context-memory/openharness-sanitize-history.md)
