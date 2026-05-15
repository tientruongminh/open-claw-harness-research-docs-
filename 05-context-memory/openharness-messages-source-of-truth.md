# OpenHarness -- `_messages` la Source of Truth

> **TL;DR**
>
> `QueryEngine._messages: list[ConversationMessage]` la **canonical state** trong process OH. Moi sua doi history goi qua method cua QueryEngine, **khong** truy cap `_messages` truc tiep tu ngoai. JSONL transcript la mirror persist. Layer khac (Memory.md, slug notes) compute tu `_messages` hoac compute doc lap. Pattern nay = 1 source of truth = bug it, test de.

---

## 1. So do

```
+---------------------+
| QueryEngine         |
|   _messages: list   |  <-- canonical
+---------------------+
        |
        | append-only mirror
        v
+---------------------+
| JSONL transcript    |  <-- persist
+---------------------+

(Compute on read)
+---------------------+
| In-memory derived   |  <-- e.g., last N for prompt
+---------------------+
```

---

## 2. ConversationMessage

`oh/src/openharness/types.py` (or similar):

```python
@dataclass
class ConversationMessage:
    role: Literal["user", "assistant", "system"]
    content: Union[str, list[ContentBlock]]
    timestamp: datetime
    id: str
```

Mutable list, immutable item.

---

## 3. Why "source of truth"?

| Concern | Resolution |
|---------|------------|
| Race conditions | All mutation o QueryEngine method (sync semantic in async loop) |
| Test | Snapshot `_messages` -> verify state |
| Replay | Load JSONL -> rebuild list -> identical to original |
| Debug | Print `_messages` for full picture |

So sanh anti-pattern: store state across 5 places (DB, memory, file, cache, ENV) -> sync nightmare.

---

## 4. Access pattern

### Allowed (public API)

```python
# Read
engine.message_count          # property
engine.get_messages_for_api() # builds API-ready list

# Mutate (qua method)
engine.submit_message(prompt)
engine.continue_pending()
engine.clear()
engine.set_system_prompt(text)
```

### NOT allowed (direct touch)

```python
engine._messages.append(...)         # BAD
engine._messages[5].content = "..."  # BAD
del engine._messages[3]              # BAD
```

Direct mutation bypass:
- JSONL flush
- Hook firing
- Compaction triggers

---

## 5. Tool nhin gi?

Tool **KHONG** nhan reference toi `_messages`. Voi `ToolExecutionContext`:

```python
@dataclass
class ToolExecutionContext:
    cwd: Path
    metadata: dict
    hook_executor: HookExecutor | None
    # no api_client, no _messages
```

Tool isolated. Khong xem history (tranh couple tightly).

---

## 6. Sanitize before API

`sanitize_conversation_messages` (`oh/src/openharness/engine/...`):

```python
def get_messages_for_api(self):
    sanitized = sanitize_conversation_messages(self._messages)
    # Strip system messages (handled separately)
    # Ensure tool_use/result paired
    # Coerce content blocks shape
    return sanitized
```

Function nay run **moi turn** truoc khi gui API. Khong sua `_messages`, chi clean copy.

---

## 7. Append flow

Trong `submit_message`:

```python
async def submit_message(self, prompt: str):
    # 1. Build user message
    user_msg = ConversationMessage(role="user", content=prompt, ...)

    # 2. Append to _messages
    self._messages.append(user_msg)

    # 3. Mirror to JSONL
    await self._transcript.append(user_msg)

    # 4. Run loop -> may append assistant messages
    async for event in run_query(...):
        if isinstance(event, MessagePersistedEvent):
            self._messages.append(event.message)
            await self._transcript.append(event.message)
        yield event
```

JSONL goi cung luc voi `_messages.append`. Khong delay.

---

## 8. Clear flow

```python
def clear(self):
    self._messages.clear()
    # JSONL: write marker, NOT delete content
    self._transcript.append_marker("CLEAR")
```

JSONL append marker thay vi delete -- forensics preserved.

---

## 9. Test pattern

```python
async def test_submit_appends_messages():
    engine = QueryEngine(...)
    assert engine.message_count == 0

    async for event in engine.submit_message("hi"):
        pass

    assert engine.message_count == 2  # user + assistant
    msgs = engine.get_messages_for_api()
    assert msgs[0].role == "user"
    assert msgs[0].content == "hi"
```

Direct introspection via `message_count` property + `get_messages_for_api()` method.

---

## 10. Sync semantic in async code

Python asyncio: trong 1 task, code chay sequential. `_messages.append` khong race within 1 submit_message call.

**Risk**: caller goi 2x submit_message concurrent -> race.

QueryEngine **khong** xu ly. Caller phai serialize:

```python
async def caller():
    async with engine.lock:
        await consume(engine.submit_message("a"))
        await consume(engine.submit_message("b"))
```

OH chap nhan; OC dung session-level queueing.

---

## 11. So sanh OC

| | OH | OC |
|-|----|----|
| Source of truth | `_messages` in QueryEngine | Embedded session state in gateway |
| Access | Method only | RPC bound |
| Persist | JSONL append in same call | JSONL append async |
| Concurrent submit | Caller responsibility | Queue serialize |
| Direct tool access | KHONG | KHONG |

---

## 12. Pattern phai theo

### PATTERN -- Method gate

Tat ca mutate qua method. Khong public field.

### PATTERN -- Mirror persist atomic

JSONL append cung lan append `_messages`. Khong delay (loss risk).

### PATTERN -- Snapshot test

Test `engine.message_count` va serialize `get_messages_for_api()`. Compare expected.

---

## 13. Anti-pattern

> WARNING -- Public `messages` attribute:
>
> `engine.messages` (no underscore) -- external code touch -> bypass mirror. Underscore private convention.

> WARNING -- Concurrent submit khong lock:
>
> 2 task append -> JSONL interleave -> corrupt. Lock at caller.

> WARNING -- Cache stale outside:
>
> ```python
> messages_copy = engine._messages
> # ... time passes ...
> read(messages_copy[5])  # stale
> ```
>
> Always fetch fresh via `get_messages_for_api()`.

---

## 14. Related

- [openharness-jsonl-transcript](./openharness-jsonl-transcript.md) -- mirror layer
- [openharness-sanitize-history](./openharness-sanitize-history.md) -- pair invariant
- [openharness-concurrency-locks](./openharness-concurrency-locks.md) -- concurrent safety
- [chapter 3 openharness-queryengine-anatomy](../03-agent-loop/openharness-queryengine-anatomy.md)

---

## Source pins

- `oh/src/openharness/engine/query_engine.py` -- _messages
- `oh/src/openharness/engine/query.py` -- sanitize
