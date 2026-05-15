# Anthropic Runtime

> **TL;DR**
>
> `AnthropicRuntime` = thin wrapper around `AsyncAnthropic`. Method `stream(system, messages, tools)` returns async iterator of `ModelEvent`. Normalizes Anthropic SSE into our `ModelEvent` shape. Handles `model`, `max_tokens`. Built-in caps. No failover for blueprint. ~80 LOC.

---

## 1. ModelEvent shape

```python
# miniharness/runtime.py
from dataclasses import dataclass
from typing import Literal, Any, AsyncIterator


@dataclass
class ModelEvent:
    type: Literal[
        "message_start",
        "text_delta",
        "tool_use_start",
        "tool_use_input_delta",
        "tool_use_complete",
        "message_stop",
        "error",
    ]
    text: str = ""
    tool_id: str = ""
    tool_name: str = ""
    tool_input_json_delta: str = ""
    tool_input_final: dict | None = None
    usage: dict | None = None
    error: str = ""
```

Single class. `type` discriminator.

---

## 2. The runtime

```python
import json
from anthropic import AsyncAnthropic


DEFAULT_MAX_OUTPUT = 4096


class AnthropicRuntime:
    def __init__(
        self,
        client: AsyncAnthropic,
        model: str = "claude-3-5-sonnet-20241022",
        max_tokens: int = DEFAULT_MAX_OUTPUT,
    ):
        self.client = client
        self.model = model
        self.max_tokens = min(max_tokens, DEFAULT_MAX_OUTPUT)

    async def stream(
        self,
        system: str,
        messages: list[dict],
        tools: list[dict],
    ) -> AsyncIterator[ModelEvent]:
        async with self.client.messages.stream(
            model=self.model,
            system=system,
            messages=messages,
            tools=tools,
            max_tokens=self.max_tokens,
        ) as stream:
            current_tool = None
            tool_input_buffer = ""

            async for event in stream:
                t = event.type
                if t == "message_start":
                    yield ModelEvent(type="message_start", usage=getattr(event, "message", {}).usage)
                elif t == "content_block_start":
                    block = event.content_block
                    if block.type == "tool_use":
                        current_tool = {"id": block.id, "name": block.name}
                        tool_input_buffer = ""
                        yield ModelEvent(
                            type="tool_use_start",
                            tool_id=block.id,
                            tool_name=block.name,
                        )
                elif t == "content_block_delta":
                    delta = event.delta
                    if delta.type == "text_delta":
                        yield ModelEvent(type="text_delta", text=delta.text)
                    elif delta.type == "input_json_delta":
                        tool_input_buffer += delta.partial_json
                        yield ModelEvent(
                            type="tool_use_input_delta",
                            tool_input_json_delta=delta.partial_json,
                        )
                elif t == "content_block_stop":
                    if current_tool:
                        try:
                            final_input = json.loads(tool_input_buffer) if tool_input_buffer else {}
                        except json.JSONDecodeError:
                            final_input = {}
                        yield ModelEvent(
                            type="tool_use_complete",
                            tool_id=current_tool["id"],
                            tool_name=current_tool["name"],
                            tool_input_final=final_input,
                        )
                        current_tool = None
                        tool_input_buffer = ""
                elif t == "message_stop":
                    final = await stream.get_final_message()
                    yield ModelEvent(
                        type="message_stop",
                        usage={
                            "input_tokens": final.usage.input_tokens,
                            "output_tokens": final.usage.output_tokens,
                        },
                    )
```

~80 LOC. Translates Anthropic stream to our events.

---

## 3. Usage in loop

```python
async for event in runtime.stream(system, messages, tools_schema):
    if event.type == "text_delta":
        print(event.text, end="", flush=True)
    elif event.type == "tool_use_complete":
        tool_uses.append({
            "id": event.tool_id,
            "name": event.tool_name,
            "input": event.tool_input_final,
        })
    elif event.type == "message_stop":
        usage = event.usage
```

Clean. No Anthropic-specific code in loop.

---

## 4. Error handling

```python
class AnthropicRuntime:
    async def stream(self, ...):
        try:
            async with self.client.messages.stream(...) as stream:
                async for event in stream:
                    ...
        except anthropic.APIError as e:
            yield ModelEvent(type="error", error=str(e))
            raise
```

Yield error event then re-raise. Loop sees error stream.

For prompt-too-long errors (compaction trigger), let exception propagate up. See [compaction-impl](./compaction-impl.md).

---

## 5. Token capping

```python
self.max_tokens = min(max_tokens, DEFAULT_MAX_OUTPUT)
```

Simple cap. More sophisticated:

```python
def _bounded_tokens(self, requested: int, context_window: int = 200_000) -> int:
    safe_quarter = context_window // 4
    return min(requested, safe_quarter, DEFAULT_MAX_OUTPUT)
```

See [chapter 7 openharness-completion-token-bounds](../07-models-providers/openharness-completion-token-bounds.md).

---

## 6. Initialization

```python
import os
from anthropic import AsyncAnthropic

client = AsyncAnthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
runtime = AnthropicRuntime(client, model="claude-3-5-sonnet-20241022")
```

API key from env. Secret handling.

---

## 7. Test

```python
import pytest
from unittest.mock import AsyncMock, MagicMock


@pytest.mark.asyncio
async def test_runtime_streams_text_delta(monkeypatch):
    mock_client = MagicMock()
    mock_stream = AsyncMock()

    async def fake_iter():
        # mock anthropic events
        ...

    mock_stream.__aenter__.return_value = AsyncMock()
    mock_stream.__aenter__.return_value.__aiter__ = fake_iter
    mock_client.messages.stream.return_value = mock_stream

    runtime = AnthropicRuntime(mock_client, "claude-3-5-sonnet-20241022")
    events = []
    async for e in runtime.stream("sys", [], []):
        events.append(e)

    # assert sequence
```

Full mock complex. Integration test better with real API + cheap haiku model.

---

## 8. Cost tracking

```python
total_input = 0
total_output = 0

async for event in runtime.stream(...):
    if event.type == "message_stop":
        total_input += event.usage["input_tokens"]
        total_output += event.usage["output_tokens"]

# After session
cost = total_input * INPUT_PRICE + total_output * OUTPUT_PRICE
```

Per-session accumulator. Log + audit.

---

## 9. Multi-provider extension

For blueprint, single provider OK. To support OpenAI:

```python
class Runtime(ABC):
    @abstractmethod
    async def stream(self, system, messages, tools) -> AsyncIterator[ModelEvent]: ...


class AnthropicRuntime(Runtime): ...
class OpenAIRuntime(Runtime): ...   # translates OpenAI events
```

Each provider implements `Runtime`. Loop unchanged.

See [chapter 7 provider-abstraction-pattern](../07-models-providers/provider-abstraction-pattern.md).

---

## 10. Pattern phai theo

### PATTERN -- Normalize events

Provider-agnostic event shape.

### PATTERN -- Cap max_tokens at construction

Defensive default.

### PATTERN -- Errors as events + raise

Loop can react + exception propagates.

### PATTERN -- Track usage

For audit / billing.

---

## 11. Anti-pattern

> WARNING -- Couple loop to Anthropic types:
>
> `event.delta.type == "text_delta"` in loop. Move to runtime.

> WARNING -- No max_tokens cap:
>
> $$$ runaway.

> WARNING -- Drop usage info:
>
> Can't audit cost.

---

## 12. LOC tally

```
runtime.py: ~80 LOC
```

---

## 13. Related

- [streaming-events](./streaming-events.md) -- consumers
- [minimal-loop-300-loc](./minimal-loop-300-loc.md) -- main consumer
- [chapter 7 openharness-api-client](../07-models-providers/openharness-api-client.md)
- [chapter 7 streaming-protocol-anthropic-style](../07-models-providers/streaming-protocol-anthropic-style.md)
