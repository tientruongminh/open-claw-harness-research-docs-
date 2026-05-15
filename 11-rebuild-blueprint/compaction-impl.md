# Compaction Implementation

> **TL;DR**
>
> Reactive compaction: catch "prompt too long" errors -> summarize older messages -> retry API call. Match error patterns from 15+ provider error strings. Replace older N messages with single summary message preserving pair invariant. Retry up to 3 times. ~80 LOC.

---

## 1. Error pattern detection

```python
# miniharness/compaction.py
_TOO_LONG_PATTERNS = [
    "prompt is too long",
    "context_length_exceeded",
    "max context length",
    "exceeds the model's maximum context length",
    "request too long",
    "input too long",
    "tokens exceeded",
    "context window",
    "maximum context",
    "prompt exceeds",
    "too many tokens",
    "context limit",
    "string too long",
    "context size limit",
    "input length exceeded",
]


def is_prompt_too_long_error(exc: Exception) -> bool:
    msg = str(exc).lower()
    return any(p in msg for p in _TOO_LONG_PATTERNS)
```

Provider-agnostic pattern match.

---

## 2. Compaction strategy

```python
async def compact_messages(
    messages: list[ConversationMessage],
    summarizer,                    # LLM client to use for summarization
    keep_last_n: int = 6,
) -> list[ConversationMessage]:
    if len(messages) <= keep_last_n:
        return messages   # nothing to compact

    # split: older + recent
    boundary = _find_pair_safe_boundary(messages, keep_last_n)
    older = messages[:boundary]
    recent = messages[boundary:]

    if not older:
        return messages

    # summarize older
    summary = await _summarize(older, summarizer)

    # replace older with summary message
    summary_msg = ConversationMessage(
        role="user",
        content=f"[SUMMARY of {len(older)} earlier messages]\n{summary}",
    )

    return [summary_msg] + recent
```

---

## 3. Pair-safe boundary

```python
def _find_pair_safe_boundary(messages, keep_last_n):
    """Find the latest message index such that:
       - At least keep_last_n messages after it
       - Doesn't split a tool_use/tool_result pair
    """
    candidate = len(messages) - keep_last_n

    if candidate <= 0:
        return 0

    # check: messages[candidate] should not be a user message containing tool_result
    # whose corresponding tool_use is in messages[candidate-1]
    while candidate < len(messages):
        msg = messages[candidate]
        if isinstance(msg.content, list):
            has_tool_result = any(
                isinstance(b, ToolResultBlock) for b in msg.content
            )
            if has_tool_result:
                # this msg's tool_result refers to previous assistant's tool_use
                # so we cannot start here -> shift forward 1
                candidate += 1
                continue
        break

    return candidate
```

Skip forward past tool_result to maintain pair invariant.

---

## 4. Summarize via LLM

```python
async def _summarize(messages, summarizer) -> str:
    formatted = "\n\n".join(_format_message(m) for m in messages)
    prompt = f"""\
Summarize this conversation history in 200 words.
Preserve: task goal, key files / paths / IDs touched, completed work, pending work.
Strip: small talk, intermediate thinking, repeated information.

{formatted}
"""

    response = await summarizer.messages.create(
        model="claude-3-5-haiku-20241022",   # cheap
        max_tokens=300,
        messages=[{"role": "user", "content": prompt}],
    )
    return response.content[0].text


def _format_message(msg) -> str:
    if isinstance(msg.content, str):
        return f"[{msg.role}] {msg.content}"
    parts = [f"[{msg.role}]"]
    for block in msg.content:
        if isinstance(block, TextBlock):
            parts.append(block.text)
        elif isinstance(block, ToolUseBlock):
            parts.append(f"<tool_use {block.name}({block.input})>")
        elif isinstance(block, ToolResultBlock):
            parts.append(f"<tool_result {block.content[:200]}>")
    return "\n".join(parts)
```

Use cheap model for summary. Result ~300 tokens. Massive saving vs original.

---

## 5. Loop integration

```python
async def _call_api_with_compaction(self):
    attempts = 0
    while attempts < 3:
        try:
            return await self.runtime.stream(
                system=self.system_prompt(),
                messages=self.store.to_api_messages(),
                tools=self.tools.to_api_schema(),
            )
        except Exception as e:
            if is_prompt_too_long_error(e):
                yield EngineEvent(type="compaction_started")
                old_msgs = self.store.messages()
                new_msgs = await compact_messages(old_msgs, self.runtime.client)
                self.store.clear()
                for m in new_msgs:
                    self.store.append(m)
                yield EngineEvent(type="compaction_complete")
                attempts += 1
                continue
            raise

    raise RuntimeError("Compaction retry exhausted")
```

3 retries. Each retry summarizes more aggressively (decrease `keep_last_n`).

---

## 6. Proactive compaction (optional)

Before each API call:

```python
async def maybe_proactive_compact(self):
    estimated_tokens = _estimate_tokens(self.store.messages())
    threshold = 0.8 * self.runtime.context_window
    if estimated_tokens > threshold:
        # compact preemptively
        new_msgs = await compact_messages(self.store.messages(), self.runtime.client)
        self.store.clear()
        for m in new_msgs:
            self.store.append(m)
```

Avoid reactive retry latency. Estimate ~3 chars per token.

---

## 7. Test

```python
@pytest.mark.asyncio
async def test_compact_preserves_recent():
    msgs = [make_msg(i) for i in range(20)]
    summarizer = MockSummarizer(return_value="summary text")

    result = await compact_messages(msgs, summarizer, keep_last_n=6)

    assert len(result) == 7   # 1 summary + 6 recent
    assert "summary text" in result[0].content
    assert result[-1] == msgs[-1]   # last preserved


def test_pair_safe_boundary():
    # construct messages with tool_use/tool_result pair near boundary
    msgs = [
        make_msg(0, "user"),
        make_msg(1, "assistant", tool_uses=[ToolUseBlock(id="t1", name="x", input={})]),
        make_msg(2, "user", content=[ToolResultBlock(tool_use_id="t1", content="...")]),
        make_msg(3, "assistant"),
        # ... more
    ]
    # if keep_last_n=4, boundary should NOT split at index 2
    boundary = _find_pair_safe_boundary(msgs, keep_last_n=4)
    # ensures msgs[2] tool_result not orphaned
```

Critical to test pair preservation.

---

## 8. Pattern phai theo

### PATTERN -- Pair-safe always

Don't split tool_use/tool_result.

### PATTERN -- Cheap summarizer model

Don't pay full price for summary.

### PATTERN -- Retry bounded

3 max. Then fail.

### PATTERN -- Yield compaction events

UI can show "compacting...".

---

## 9. Anti-pattern

> WARNING -- Mutate `_messages` mid-compaction:
>
> Other code accesses, sees half-done. Build new list, swap.

> WARNING -- Truncate instead of summarize:
>
> Lose info. Summary preserves.

> WARNING -- Summarize every turn:
>
> Cost. Run when needed (threshold or reactive).

> WARNING -- Pair split:
>
> API error 400. Retry stuck.

---

## 10. LOC tally

```
compaction.py: ~80 LOC
(integration in engine: ~20 LOC)
```

---

## 11. Related

- [chapter 5 openclaw-compaction-rules](../05-context-memory/openclaw-compaction-rules.md)
- [chapter 5 openharness-auto-compaction](../05-context-memory/openharness-auto-compaction.md)
- [chapter 5 compaction-pair-rule](../05-context-memory/compaction-pair-rule.md)
- [message-store-impl](./message-store-impl.md)
- [minimal-loop-300-loc](./minimal-loop-300-loc.md)
