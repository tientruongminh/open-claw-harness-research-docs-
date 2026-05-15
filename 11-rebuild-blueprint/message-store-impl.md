# Message Store Implementation

> **TL;DR**
>
> `MessageStore` = wrapper around `list[ConversationMessage]` with helpers: `append`, `clear`, `to_api_messages` (returns sanitized + serialized), `to_jsonl` (persist). Source of truth in-memory. JSONL mirror on disk. Sanitization happens at `to_api_messages` time (defensive copy). ~70 LOC.

---

## 1. The class

```python
# miniharness/store.py
import json
from pathlib import Path
from datetime import datetime
from miniharness.types import (
    ConversationMessage,
    TextBlock,
    ToolUseBlock,
    ToolResultBlock,
)


class MessageStore:
    def __init__(self, persist_path: Path | None = None):
        self._messages: list[ConversationMessage] = []
        self._persist_path = persist_path

    def append(self, msg: ConversationMessage) -> None:
        self._messages.append(msg)
        if self._persist_path:
            self._write_line(msg)

    def clear(self) -> None:
        self._messages = []
        if self._persist_path and self._persist_path.exists():
            self._persist_path.unlink()

    def load(self) -> None:
        if not self._persist_path or not self._persist_path.exists():
            return
        with open(self._persist_path) as f:
            for line in f:
                line = line.strip()
                if not line:
                    continue
                try:
                    self._messages.append(_line_to_message(line))
                except Exception:
                    continue   # skip corrupt line

    def messages(self) -> list[ConversationMessage]:
        return list(self._messages)   # defensive copy

    def to_api_messages(self) -> list[dict]:
        sanitized = sanitize(self._messages)
        return [_message_to_api_dict(m) for m in sanitized]

    def _write_line(self, msg: ConversationMessage) -> None:
        self._persist_path.parent.mkdir(parents=True, exist_ok=True)
        with open(self._persist_path, "a") as f:
            f.write(json.dumps(msg.to_dict()) + "\n")
            f.flush()
```

Simple but covers core: in-memory + JSONL persist + load.

---

## 2. Sanitization

Enforces the **tool_use/tool_result paired invariant** before sending to API:

```python
def sanitize(messages: list[ConversationMessage]) -> list[ConversationMessage]:
    result = list(messages)

    # remove trailing assistant message that ends with orphan tool_use
    while result:
        last = result[-1]
        if last.role != "assistant":
            break
        blocks = last.content if isinstance(last.content, list) else []
        if not blocks:
            break

        tool_use_ids = [b.id for b in blocks if isinstance(b, ToolUseBlock)]
        if not tool_use_ids:
            break

        # check next message has matching tool_result
        # since this is the last message, there's no next -> orphan
        result.pop()

    # for non-trailing: filter out tool_use blocks without matching tool_result
    # (simplified: trust ordering and assume harness is well-behaved)

    return result
```

For blueprint, keep simple. Production sanitization in chapter 5.

---

## 3. API serialization

```python
def _message_to_api_dict(msg: ConversationMessage) -> dict:
    if isinstance(msg.content, str):
        content = msg.content
    else:
        content = [_block_to_api_dict(b) for b in msg.content]
    return {
        "role": msg.role,
        "content": content,
    }


def _block_to_api_dict(block) -> dict:
    if isinstance(block, TextBlock):
        return {"type": "text", "text": block.text}
    if isinstance(block, ToolUseBlock):
        return {
            "type": "tool_use",
            "id": block.id,
            "name": block.name,
            "input": block.input,
        }
    if isinstance(block, ToolResultBlock):
        return {
            "type": "tool_result",
            "tool_use_id": block.tool_use_id,
            "content": block.content,
            "is_error": block.is_error,
        }
    raise ValueError(f"Unknown block type: {type(block)}")
```

Translates internal type -> Anthropic API shape.

---

## 4. Loading

```python
def _line_to_message(line: str) -> ConversationMessage:
    d = json.loads(line)
    content = d["content"]
    if isinstance(content, list):
        content = [_dict_to_block(b) for b in content]
    return ConversationMessage(
        role=d["role"],
        content=content,
        timestamp=datetime.fromisoformat(d["timestamp"]),
        id=d["id"],
    )


def _dict_to_block(d):
    t = d["type"]
    if t == "text":
        return TextBlock(text=d["text"])
    if t == "tool_use":
        return ToolUseBlock(id=d["id"], name=d["name"], input=d.get("input", {}))
    if t == "tool_result":
        return ToolResultBlock(
            tool_use_id=d["tool_use_id"],
            content=d.get("content", ""),
            is_error=d.get("is_error", False),
        )
    raise ValueError(f"Unknown block: {t}")
```

Symmetric with serialization.

---

## 5. Usage example

```python
store = MessageStore(persist_path=Path("~/.miniharness/sessions/abc.jsonl"))

store.append(ConversationMessage(role="user", content="hello"))
store.append(ConversationMessage(
    role="assistant",
    content=[TextBlock(text="hi"), ToolUseBlock(name="bash", input={"command": "ls"})],
))
store.append(ConversationMessage(
    role="user",
    content=[ToolResultBlock(tool_use_id="...", content="file1\n")],
))

# Get API-ready messages
api_msgs = store.to_api_messages()
# Send to Anthropic
```

---

## 6. Concurrency

Single-threaded async. No locks.

For multi-process (rare), use `fcntl.flock` around `_write_line` (covered in chapter 5).

---

## 7. JSONL on disk

```
{"role": "user", "content": "hello", "timestamp": "...", "id": "..."}
{"role": "assistant", "content": [...blocks...], "timestamp": "...", "id": "..."}
{"role": "user", "content": [{"type": "tool_result", ...}], "timestamp": "...", "id": "..."}
```

Append-only. Human-readable.

Corrupt last line? `load()` skips.

---

## 8. Test

```python
def test_store_append_persist(tmp_path):
    path = tmp_path / "session.jsonl"
    store = MessageStore(persist_path=path)
    store.append(ConversationMessage(role="user", content="hi"))
    store.append(ConversationMessage(role="assistant", content="hello"))

    assert path.exists()
    lines = path.read_text().splitlines()
    assert len(lines) == 2


def test_store_load(tmp_path):
    path = tmp_path / "session.jsonl"
    path.write_text(
        '{"role": "user", "content": "hi", "timestamp": "2025-01-01T00:00:00+00:00", "id": "1"}\n'
    )
    store = MessageStore(persist_path=path)
    store.load()
    msgs = store.messages()
    assert len(msgs) == 1
    assert msgs[0].content == "hi"


def test_store_to_api():
    store = MessageStore()
    store.append(ConversationMessage(role="user", content="hi"))
    api = store.to_api_messages()
    assert api == [{"role": "user", "content": "hi"}]
```

---

## 9. Pattern phai theo

### PATTERN -- Source of truth in memory

`_messages` list. JSONL mirror.

### PATTERN -- Sanitize at API boundary

Don't mutate `_messages`. Defensive copy.

### PATTERN -- Append-only persist

Don't update / delete. Just append.

### PATTERN -- Tolerate corrupt JSONL on load

Skip bad lines, continue.

---

## 10. Anti-pattern

> WARNING -- Caller mutates `messages()` return:
>
> Defensive copy returned. OK to mutate the copy.

> WARNING -- Sanitize-in-place:
>
> Mutates `_messages`. Compaction relies on full history.

> WARNING -- Lock JSONL on every write in single-process:
>
> Wasted cycles. Only needed for multi-process.

---

## 11. LOC tally

```
MessageStore: ~50
sanitize: ~20
_to_api_dict / _to_block: ~30
_line_to_message / _dict_to_block: ~25
                    -----
Total: ~125 LOC
```

A bit over budget. Acceptable.

---

## 12. Related

- [core-data-types](./core-data-types.md)
- [chapter 5 openharness-messages-source-of-truth](../05-context-memory/openharness-messages-source-of-truth.md)
- [chapter 5 openharness-jsonl-transcript](../05-context-memory/openharness-jsonl-transcript.md)
- [chapter 5 openharness-sanitize-history](../05-context-memory/openharness-sanitize-history.md)
- [minimal-loop-300-loc](./minimal-loop-300-loc.md) -- uses store
