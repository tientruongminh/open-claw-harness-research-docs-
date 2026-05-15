# OpenHarness -- `api_client` & QueryEngine Integration

> **TL;DR**
>
> OH dung `api_client` (typically `AsyncAnthropic`) truyen vao `QueryEngine.__init__`. Engine khong own client -- inject dependency. Tach -> testable (mock client) + flexible (swap client). Khong co formal runtime layer; coupling thap voi Anthropic SDK voi rieng `messages.create` API shape. Other provider = wrap thanh Anthropic-compat client.

---

## 1. Setup

```python
from anthropic import AsyncAnthropic
from openharness.engine.query_engine import QueryEngine

client = AsyncAnthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))
engine = QueryEngine(
    api_client=client,
    tool_registry=create_default_tool_registry(),
    cost_tracker=CostTracker(),
    ...
)
```

Engine accept `api_client` as constructor arg. No factory inside.

---

## 2. Engine call API

`run_query`:

```python
async def run_query(context, messages):
    while True:
        response = await context.api_client.messages.create(
            model=context.model,
            messages=context.to_api_messages(messages),
            tools=context.tool_registry.to_api_schema(),
            max_tokens=...,
            stream=True,
        )
        ...
```

`messages.create` Anthropic API method. Stream=True for SSE.

---

## 3. Tight coupling to Anthropic shape

Engine assumes:

- `client.messages.create(...)` method
- Response is async iterator of `MessageStreamEvent`
- Event types: `content_block_start`, `content_block_delta`, `message_delta`, `message_stop`
- Tool spec: `{"name": ..., "description": ..., "input_schema": ...}`
- Cache control: `{"cache_control": {"type": "ephemeral"}}`

If you swap Anthropic for OpenAI, must wrap to look like Anthropic.

---

## 4. Wrapper for OpenAI

```python
class OpenAIAnthropicCompat:
    def __init__(self, openai_client):
        self.openai = openai_client
        self.messages = self.Messages(self.openai)

    class Messages:
        def __init__(self, openai):
            self.openai = openai

        async def create(self, model, messages, tools, **kwargs):
            # Convert Anthropic format to OpenAI
            oai_messages = self._convert_messages(messages)
            oai_tools = self._convert_tools(tools)

            response = await self.openai.chat.completions.create(
                model=model,
                messages=oai_messages,
                tools=oai_tools,
                stream=True,
                **kwargs
            )

            # Convert response back to Anthropic format
            async for chunk in response:
                yield self._convert_chunk(chunk)
```

~200 LOC for full Anthropic <-> OpenAI bridge.

OH doesn't ship this. User write if needed.

---

## 5. Dependency injection benefit

Test:

```python
async def test_engine_handles_tool_call():
    mock_client = MagicMock()
    mock_client.messages.create.return_value = mock_stream([...])

    engine = QueryEngine(api_client=mock_client, ...)
    async for event in engine.submit_message("hello"):
        ...

    assert mock_client.messages.create.called
```

No real API call. Fast, deterministic.

---

## 6. Error handling

Engine catch errors from `client.messages.create`:

```python
try:
    response = await client.messages.create(...)
except AnthropicError as e:
    if _is_prompt_too_long_error(e):
        compact_and_retry()
    elif _is_rate_limit_error(e):
        backoff_and_retry()
    else:
        raise
```

15 error pattern (xem [openharness-auto-compaction](../05-context-memory/openharness-auto-compaction.md)).

---

## 7. Token tracking

```python
@dataclass
class CostTracker:
    input_tokens: int = 0
    output_tokens: int = 0
    cache_read_tokens: int = 0
    cache_creation_tokens: int = 0

    def add(self, usage):
        self.input_tokens += usage.input_tokens
        self.output_tokens += usage.output_tokens
        ...

    def total_cost_usd(self, pricing):
        return (
            self.input_tokens * pricing.input
            + self.output_tokens * pricing.output
            + ...
        ) / 1_000_000
```

Engine update tracker after each response.

---

## 8. Cap output tokens

```python
async def call_llm(...):
    max_tok = _bounded_completion_tokens(
        max_tokens or 8000,
        context_window=200_000,
    )
    return await client.messages.create(
        ...,
        max_tokens=max_tok,
    )
```

Always set `max_tokens`. Prevent model run-on output.

---

## 9. Streaming consume

```python
async for chunk in response:
    if chunk.type == "content_block_start":
        yield StreamEvent.ContentBlockStart(...)
    elif chunk.type == "content_block_delta":
        yield StreamEvent.TextDelta(chunk.delta.text)
    elif chunk.type == "message_stop":
        yield StreamEvent.TurnComplete(usage=chunk.usage)
    ...
```

Engine yield `StreamEvent` -- harness-internal type, decouple from Anthropic SDK.

---

## 10. Pattern phai theo

### PATTERN -- Inject client

Don't construct inside engine. Pass via constructor.

### PATTERN -- Anthropic-compat for new provider

Wrap to look like Anthropic. Simpler than new abstraction layer.

### PATTERN -- Track cost from usage

Use API response `usage` field. Trust over local estimate.

### PATTERN -- Cap output tokens

Always set `max_tokens`. Bound runaway.

---

## 11. Anti-pattern

> WARNING -- Create client inside engine:
>
> ```python
> class QueryEngine:
>     def __init__(self):
>         self.client = AsyncAnthropic()  # ANTI -- hard to test
> ```

> WARNING -- Don't catch SDK error:
>
> Provider exception propagate to caller -> bad UX.

> WARNING -- max_tokens unset:
>
> Model can output 4K, 8K, 100K (depend default). Cost spike.

> WARNING -- Sync API call:
>
> Block event loop. Use async client.

---

## 12. So sanh OC

OC `Runtime` is the formal abstraction. OH `api_client` is raw SDK + ad-hoc.

| | OH | OC |
|-|----|----|
| Formal abstraction | KHONG | Runtime class |
| Test | Mock client | Mock Runtime |
| Multi-provider | Wrap | Native |
| Retry | In engine | In Runtime |
| Streaming type | Anthropic event | Normalized ModelEvent |

OC's Runtime is **more architectural**. OH's api_client is **pragmatic**.

---

## 13. Related

- [concept-model-vs-provider](./concept-model-vs-provider.md)
- [openharness-completion-token-bounds](./openharness-completion-token-bounds.md)
- [openharness-auto-compaction](../05-context-memory/openharness-auto-compaction.md)
- [chapter 3 openharness-queryengine-anatomy](../03-agent-loop/openharness-queryengine-anatomy.md)

---

## Source pins

- `oh/src/openharness/engine/query_engine.py` -- api_client field
- `oh/src/openharness/engine/query.py` -- run_query call
