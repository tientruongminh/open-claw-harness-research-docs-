# Streaming Events

> **TL;DR**
>
> Engine yields `EngineEvent` to caller. Maps from `ModelEvent` (provider) to enriched events with tool calls, results, errors, completion. Caller consumes via `async for`. Renders to terminal / WebSocket / channel. Standard event types: `assistant_text`, `tool_call_start`, `tool_call_result`, `done`. ~50 LOC.

---

## 1. EngineEvent shape

```python
# miniharness/events.py
from dataclasses import dataclass, field
from typing import Literal, Any


@dataclass
class EngineEvent:
    type: Literal[
        "turn_start",
        "assistant_text",
        "tool_call_start",
        "tool_call_result",
        "permission_denied",
        "turn_end",
        "error",
        "compaction_started",
        "compaction_complete",
    ]
    text: str = ""
    tool_name: str = ""
    tool_args: dict = field(default_factory=dict)
    tool_result: str = ""
    tool_is_error: bool = False
    reason: str = ""
    usage: dict | None = None
    metadata: dict = field(default_factory=dict)
```

Higher-level than `ModelEvent`. Includes tool dispatch outcome (not just LLM text).

---

## 2. Why two event layers?

- `ModelEvent` (runtime layer): provider-specific stream, low-level
- `EngineEvent` (engine layer): post-tool-dispatch, high-level

Caller wants high-level. Loop translates.

---

## 3. Translation in loop

```python
# in engine.py
async def submit_message_stream(self, text):
    self.store.append(ConversationMessage(role="user", content=text))

    while True:
        yield EngineEvent(type="turn_start")

        tool_uses_seen = []
        assistant_text = ""

        async for me in self.runtime.stream(
            system=self.system_prompt(),
            messages=self.store.to_api_messages(),
            tools=self.tools.to_api_schema(),
        ):
            if me.type == "text_delta":
                assistant_text += me.text
                yield EngineEvent(type="assistant_text", text=me.text)
            elif me.type == "tool_use_complete":
                tool_uses_seen.append({
                    "id": me.tool_id,
                    "name": me.tool_name,
                    "input": me.tool_input_final,
                })

        # save assistant message
        blocks = [TextBlock(text=assistant_text)] if assistant_text else []
        for tu in tool_uses_seen:
            blocks.append(ToolUseBlock(id=tu["id"], name=tu["name"], input=tu["input"]))
        self.store.append(ConversationMessage(role="assistant", content=blocks))

        if not tool_uses_seen:
            yield EngineEvent(type="turn_end")
            return

        # dispatch each tool, collect results
        tool_results = []
        for tu in tool_uses_seen:
            yield EngineEvent(
                type="tool_call_start",
                tool_name=tu["name"],
                tool_args=tu["input"],
            )

            decision = self.permission.allows(self.tools.get(tu["name"]), tu["input"])
            if not decision.allow:
                tool_results.append(ToolResultBlock(
                    tool_use_id=tu["id"],
                    content=f"Permission denied: {decision.reason}",
                    is_error=True,
                ))
                yield EngineEvent(
                    type="permission_denied",
                    tool_name=tu["name"],
                    reason=decision.reason,
                )
                continue

            tool = self.tools.get(tu["name"])
            if not tool:
                tool_results.append(ToolResultBlock(
                    tool_use_id=tu["id"],
                    content=f"Unknown tool: {tu['name']}",
                    is_error=True,
                ))
                continue

            result = await tool.safe_execute(tu["input"], self.tool_ctx)
            tool_results.append(ToolResultBlock(
                tool_use_id=tu["id"],
                content=result.output,
                is_error=result.is_error,
            ))
            yield EngineEvent(
                type="tool_call_result",
                tool_name=tu["name"],
                tool_result=result.output[:500],   # truncated for display
                tool_is_error=result.is_error,
            )

        # append tool results as user message
        self.store.append(ConversationMessage(role="user", content=tool_results))

        # loop continues -> next turn
```

This is the core dispatch logic. Pattern: yield, dispatch, yield, dispatch.

---

## 4. Caller consumption -- CLI

```python
# miniharness/cli.py
async def main():
    engine = QueryEngine(...)

    while True:
        user_input = input("> ")
        if user_input.strip().lower() in {"exit", "quit"}:
            break

        async for event in engine.submit_message_stream(user_input):
            if event.type == "assistant_text":
                print(event.text, end="", flush=True)
            elif event.type == "tool_call_start":
                print(f"\n[tool] {event.tool_name} {event.tool_args}")
            elif event.type == "tool_call_result":
                marker = "ERROR" if event.tool_is_error else "ok"
                print(f"[tool {marker}] {event.tool_result[:100]}...")
            elif event.type == "permission_denied":
                print(f"\n[denied] {event.reason}")
            elif event.type == "turn_end":
                print()
```

Simple consumer.

---

## 5. WebSocket consumer

```python
async def ws_handler(websocket):
    user_msg = await websocket.recv()
    async for event in engine.submit_message_stream(user_msg):
        await websocket.send(json.dumps({
            "type": event.type,
            "text": event.text,
            "tool_name": event.tool_name,
            ...
        }))
```

JS frontend renders incrementally.

---

## 6. Buffering for efficiency

Single text_delta = 1 char. Many events per second.

For CLI: print directly (terminal handles).

For WebSocket: maybe batch by buffer + flush every 50ms.

```python
buffer = ""
last_flush = time.time()

async for event in engine.submit_message_stream(text):
    if event.type == "assistant_text":
        buffer += event.text
        if time.time() - last_flush > 0.05 or len(buffer) > 100:
            await ws.send_text(buffer)
            buffer = ""
            last_flush = time.time()
```

Smoother UX, less overhead.

---

## 7. Error event

```python
yield EngineEvent(type="error", reason=str(exception))
```

Loop catches model error, yields, decides to halt or retry.

For compaction retry: catch, run compaction, retry without yielding error.

For real error: yield + raise + halt loop.

---

## 8. Pattern phai theo

### PATTERN -- Two event layers

Provider events -> engine events. Higher-level for consumer.

### PATTERN -- Yield often

Granularity = UX. Don't batch hide structure.

### PATTERN -- Consumer agnostic

Engine doesn't know if CLI or WS.

### PATTERN -- Tool result truncate for display

Show first 100-500 chars in event. Full in audit / next turn.

---

## 9. Anti-pattern

> WARNING -- Yield raw provider events:
>
> Caller couples to Anthropic shape.

> WARNING -- Block on yield:
>
> `await print()` slow IO. Use async.

> WARNING -- Skip turn_end:
>
> Consumer doesn't know when done.

---

## 10. LOC tally

```
events.py: ~25 LOC
(integration in engine: ~80 LOC, counted there)
```

---

## 11. Related

- [anthropic-runtime](./anthropic-runtime.md) -- emits ModelEvent
- [minimal-loop-300-loc](./minimal-loop-300-loc.md) -- translates to EngineEvent
- [chapter 3 openclaw-five-steps](../03-agent-loop/openclaw-five-steps.md)
