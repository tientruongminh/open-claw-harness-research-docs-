# Streaming Protocol -- Anthropic-Style Event Stream

> **TL;DR**
>
> Anthropic streaming = SSE (server-sent events) chuoi event: `message_start`, `content_block_start` (text/tool_use), `content_block_delta` (text_delta/input_json_delta), `content_block_stop`, `message_delta`, `message_stop`. Each event has type + index + payload. Loop consume async iterator, dispatch to event handler. Event-level streaming (vs raw token) cho phep UI render structured: text deltas tu chu cai mot, tool_use deltas tu JSON dan duoc.

---

## 1. Stream structure

```
event: message_start
data: {"type": "message_start", "message": {...metadata...}}

event: content_block_start
data: {"type": "content_block_start", "index": 0, "content_block": {"type": "text"}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {"type": "text_delta", "text": "Hello"}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {"type": "text_delta", "text": " world"}}

event: content_block_stop
data: {"type": "content_block_stop", "index": 0}

event: content_block_start
data: {"type": "content_block_start", "index": 1, "content_block": {"type": "tool_use", "id": "tu-1", "name": "read_file"}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 1, "delta": {"type": "input_json_delta", "partial_json": "{\"path\":"}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 1, "delta": {"type": "input_json_delta", "partial_json": " \"foo.py\"}"}}

event: content_block_stop
data: {"type": "content_block_stop", "index": 1}

event: message_delta
data: {"type": "message_delta", "delta": {"stop_reason": "tool_use"}, "usage": {...}}

event: message_stop
data: {"type": "message_stop"}
```

---

## 2. Event types

| Event | Meaning |
|-------|---------|
| `message_start` | Begin assistant response, metadata |
| `content_block_start` | New block (text or tool_use) start |
| `content_block_delta` | Incremental update to current block |
| `content_block_stop` | Current block end |
| `message_delta` | Mid-message updates (stop_reason, usage) |
| `message_stop` | Response end |

---

## 3. Block types

| Block type | Use |
|------------|-----|
| `text` | Assistant text (multiple deltas accumulate) |
| `tool_use` | Tool call (id, name, input via JSON deltas) |

Future: `thinking` (Claude 3.5 extended thinking), `image`, etc.

---

## 4. Consume async iter

```python
async for chunk in stream:
    handle(chunk)

def handle(chunk):
    if chunk.type == "message_start":
        on_turn_start()
    elif chunk.type == "content_block_start":
        if chunk.content_block.type == "text":
            on_text_start(chunk.index)
        elif chunk.content_block.type == "tool_use":
            on_tool_use_start(chunk.index, chunk.content_block.id, chunk.content_block.name)
    elif chunk.type == "content_block_delta":
        if chunk.delta.type == "text_delta":
            on_text_delta(chunk.index, chunk.delta.text)
        elif chunk.delta.type == "input_json_delta":
            on_tool_input_delta(chunk.index, chunk.delta.partial_json)
    elif chunk.type == "content_block_stop":
        on_block_stop(chunk.index)
    elif chunk.type == "message_delta":
        on_message_delta(chunk.delta, chunk.usage)
    elif chunk.type == "message_stop":
        on_turn_end()
```

State machine over events.

---

## 5. Accumulate state

```python
class StreamAccumulator:
    def __init__(self):
        self.blocks = {}  # index -> block

    def on_block_start(self, idx, block):
        self.blocks[idx] = block

    def on_text_delta(self, idx, text):
        self.blocks[idx].text += text

    def on_tool_input_delta(self, idx, partial):
        self.blocks[idx].input_json_str += partial

    def finalize_tool_use(self, idx):
        self.blocks[idx].input = json.loads(self.blocks[idx].input_json_str)
```

After all events: assemble assistant message from blocks.

---

## 6. Tool input streaming

Anthropic streams tool input as **partial JSON** deltas:

```
delta: "{"
delta: "\"path\":"
delta: " \"foo.py\""
delta: "}"
```

Accumulate concat, parse JSON at block_stop.

UI: don't render until complete (partial JSON not valid).

---

## 7. Error handling mid-stream

Stream can error any time:

```python
try:
    async for chunk in stream:
        handle(chunk)
except APIError as e:
    on_stream_error(e)
```

Partial state (block not closed) = drop or finalize defensively.

---

## 8. Cancel mid-stream

User wants cancel:

```python
async def cancel():
    await stream.close()  # or AbortController in JS
```

Stream stop. Tool already started running -> kill tool process / signal.

---

## 9. OpenAI different format

OpenAI streams:

```
data: {"choices": [{"delta": {"content": "Hello"}}]}
data: {"choices": [{"delta": {"content": " world"}}]}
data: {"choices": [{"delta": {"tool_calls": [{"function": {"name": "read_file", "arguments": "{\"path\":"}}]}}]}
data: {"choices": [{"delta": {"tool_calls": [{"function": {"arguments": " \"foo.py\"}"}}]}]}
data: [DONE]
```

Different shape. Runtime adapter convert to ModelEvent.

---

## 10. Event-level streaming = structured

Vs raw token streaming: get bytes, no structure.

Event-level:
- Distinguish text vs tool_use
- Know when block start/end
- Process structured input

Critical for tool-using agents.

---

## 11. Pattern phai theo

### PATTERN -- State machine

Code consume as state machine. Don't ad-hoc.

### PATTERN -- Accumulate per block

Index-keyed dict. Multi-block possible (text + tool_use parallel).

### PATTERN -- Validate JSON at stop

Don't try mid-stream.

### PATTERN -- Forward error events

UI show "error during streaming, retry".

---

## 12. Anti-pattern

> WARNING -- Parse partial JSON:
>
> Throws or wrong result. Wait for stop.

> WARNING -- Render tool input mid-stream:
>
> User see broken JSON. Wait complete.

> WARNING -- Ignore block stop:
>
> State leak. Always finalize on stop event.

> WARNING -- No cancel:
>
> Stream forever. User wait for nothing.

---

## 13. Related

- [openclaw-runtime-architecture](./openclaw-runtime-architecture.md)
- [provider-abstraction-pattern](./provider-abstraction-pattern.md)
- [chapter 3 openclaw-streaming-events](../03-agent-loop/openclaw-streaming-events.md)

---

## Source pins

- Anthropic streaming docs
- `oh/src/openharness/engine/stream_events.py`
- `oc/docs/concepts/agent-loop.md` -- streaming integration
