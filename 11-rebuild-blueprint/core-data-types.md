# Core Data Types

> **TL;DR**
>
> Define `ConversationMessage`, `ContentBlock` (TextBlock, ToolUseBlock, ToolResultBlock), `ToolResult`, `ToolExecutionContext`. These types flow through every layer of the harness. Frozen / immutable where possible. Pydantic for input schemas. Plain dataclasses for outputs. ~50 LOC of types.

---

## 1. ConversationMessage

```python
# miniharness/types.py
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Literal, Union
from uuid import uuid4


def _new_id() -> str:
    return uuid4().hex


def _now() -> datetime:
    return datetime.now(timezone.utc)


@dataclass(frozen=True)
class TextBlock:
    type: Literal["text"] = "text"
    text: str = ""


@dataclass(frozen=True)
class ToolUseBlock:
    type: Literal["tool_use"] = "tool_use"
    id: str = field(default_factory=_new_id)
    name: str = ""
    input: dict = field(default_factory=dict)


@dataclass(frozen=True)
class ToolResultBlock:
    type: Literal["tool_result"] = "tool_result"
    tool_use_id: str = ""
    content: str = ""
    is_error: bool = False


ContentBlock = Union[TextBlock, ToolUseBlock, ToolResultBlock]


@dataclass
class ConversationMessage:
    role: Literal["user", "assistant", "system"]
    content: Union[str, list[ContentBlock]]
    timestamp: datetime = field(default_factory=_now)
    id: str = field(default_factory=_new_id)

    def to_dict(self) -> dict:
        return {
            "role": self.role,
            "content": _serialize_content(self.content),
            "timestamp": self.timestamp.isoformat(),
            "id": self.id,
        }


def _serialize_content(c):
    if isinstance(c, str):
        return c
    return [
        {**block.__dict__, "type": block.type}
        for block in c
    ]
```

`ConversationMessage` mirrors what we send to Anthropic API.

---

## 2. ToolResult

```python
@dataclass(frozen=True)
class ToolResult:
    output: str
    is_error: bool = False
    metadata: dict = field(default_factory=dict)
```

Immutable. Even errors return `ToolResult(is_error=True)`, not exceptions.

---

## 3. ToolExecutionContext

```python
@dataclass
class ToolExecutionContext:
    cwd: str
    metadata: dict = field(default_factory=dict)
```

Minimal. Tool sees `cwd` + free-form `metadata`. Not the engine, not messages, not registry.

For now no `hook_executor`. Add later if hooks added.

---

## 4. Why frozen for TextBlock/ToolUseBlock/ToolResult?

Immutable = safe to pass around. No mutation surprises.

`ConversationMessage` itself not frozen because timestamp may be touched by tests.

---

## 5. Pydantic for tool inputs

Tools define their own input via Pydantic:

```python
from pydantic import BaseModel, Field

class ReadFileInput(BaseModel):
    path: str = Field(min_length=1, description="Absolute path")
    encoding: str = Field(default="utf-8")
```

Tool receives validated args of this type.

---

## 6. Anthropic API shape

Output `_to_api_messages` produces:

```json
[
    {"role": "user", "content": "hi"},
    {"role": "assistant", "content": [{"type": "text", "text": "hello"}]}
]
```

Our internal types serialize to this shape via `_serialize_content`.

---

## 7. ID schema

```
msg-<hex>      ConversationMessage id
tool-<hex>     ToolUseBlock id
```

UUID4 hex. Globally unique enough for in-memory + 1 file's worth of sessions.

For multi-process, add timestamp suffix.

---

## 8. Time

UTC always. `_now()` returns timezone-aware. Don't mix naive + aware.

Format on print as ISO 8601:

```
"2025-01-15T10:23:45.123456+00:00"
```

---

## 9. Validation

`ConversationMessage` allows:

- `content: str` (simple text)
- `content: list[ContentBlock]` (rich)

Both valid for both `user` and `assistant`.

Assert at runtime in factory function if want strict.

---

## 10. JSON serialization

For JSONL persist:

```python
import json

def message_to_jsonl_line(msg: ConversationMessage) -> str:
    return json.dumps(msg.to_dict()) + "\n"
```

Reverse for load:

```python
def jsonl_line_to_message(line: str) -> ConversationMessage:
    d = json.loads(line)
    content = d["content"]
    if isinstance(content, list):
        content = [_deserialize_block(b) for b in content]
    return ConversationMessage(
        role=d["role"],
        content=content,
        timestamp=datetime.fromisoformat(d["timestamp"]),
        id=d["id"],
    )

def _deserialize_block(d):
    t = d["type"]
    if t == "text":
        return TextBlock(text=d.get("text", ""))
    if t == "tool_use":
        return ToolUseBlock(id=d["id"], name=d["name"], input=d.get("input", {}))
    if t == "tool_result":
        return ToolResultBlock(
            tool_use_id=d["tool_use_id"],
            content=d.get("content", ""),
            is_error=d.get("is_error", False),
        )
    raise ValueError(f"Unknown block type: {t}")
```

---

## 11. LOC count

```
types.py: ~80 LOC including blank lines + comments
```

Slightly over 50 but covers everything.

---

## 12. Test

```python
def test_message_roundtrip():
    msg = ConversationMessage(role="user", content="hi")
    line = message_to_jsonl_line(msg)
    msg2 = jsonl_line_to_message(line)
    assert msg2.role == msg.role
    assert msg2.content == msg.content
    assert msg2.id == msg.id

def test_tool_use_message():
    blocks = [
        TextBlock(text="thinking..."),
        ToolUseBlock(name="bash", input={"command": "ls"}),
    ]
    msg = ConversationMessage(role="assistant", content=blocks)
    line = message_to_jsonl_line(msg)
    msg2 = jsonl_line_to_message(line)
    assert len(msg2.content) == 2
    assert msg2.content[0].text == "thinking..."
    assert msg2.content[1].name == "bash"
```

JSONL roundtrip = ensure persistence works.

---

## 13. Pattern phai theo

### PATTERN -- Frozen for content blocks

Immutable, safe.

### PATTERN -- Explicit type discriminator

`type: Literal["text"]` allows dispatch.

### PATTERN -- Serialization symmetric

Roundtrip lossless.

---

## 14. Anti-pattern

> WARNING -- Mutable shared content list:
>
> Pass to tool, tool mutates -> next turn corrupt. Frozen.

> WARNING -- Datetime naive:
>
> Mix timezone -> sort order chaos.

---

## 15. Related

- [tool-base-class](./tool-base-class.md) -- consumes ToolResult
- [message-store-impl](./message-store-impl.md) -- stores ConversationMessage
- [chapter 5 openharness-messages-source-of-truth](../05-context-memory/openharness-messages-source-of-truth.md)
