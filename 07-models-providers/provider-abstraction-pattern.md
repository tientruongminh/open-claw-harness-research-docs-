# Provider Abstraction Pattern -- Tach Loop khoi Provider SDK

> **TL;DR**
>
> Tot nhat: dinh nghia `Runtime` interface (call API, format, parse stream, capabilities). Loop dung interface, khong dung SDK truc tiep. Adapter per provider (Anthropic, OpenAI, Bedrock, ...). Tradeoff: more code, but multi-provider, testable, failover capable. OC follow nay full. OH skip vi 1 provider focus -- couple to Anthropic SDK directly. Khi can multi-provider: introduce abstraction layer.

---

## 1. Layer mental model

```
+--------------------+
| Loop / Engine      |
+--------------------+
        |
        | (uses)
        v
+--------------------+
| Runtime interface  |    <- abstract contract
+--------------------+
        |
        | (implemented by)
        v
+--------------------+
| AnthropicRuntime   |
| OpenAIRuntime      |
| BedrockRuntime     |
| ...                |
+--------------------+
        |
        | (wraps)
        v
+--------------------+
| Provider SDK       |
+--------------------+
```

3 layers between loop and SDK.

---

## 2. Interface contract

```typescript
interface Runtime {
    // Streaming call
    stream(input: StreamInput): AsyncIterable<ModelEvent>;

    // Capabilities advertise
    capabilities(): Capabilities;

    // Token counting (each provider has own tokenizer)
    estimateTokens(messages: Message[]): number;

    // Health check (for failover)
    isHealthy(): Promise<boolean>;
}
```

Concise interface. Add method only when need.

---

## 3. ModelEvent unified

```typescript
type ModelEvent =
    | { type: "text_delta", text: string }
    | { type: "tool_use_start", id: string, name: string }
    | { type: "tool_use_delta", id: string, partial_input: string }
    | { type: "tool_use_complete", id: string, input: object }
    | { type: "turn_complete", usage: TokenUsage, stop_reason: string }
    | { type: "error", error: Error };
```

Each provider's streaming -> normalize to this type. Loop process events without knowing provider.

---

## 4. Adapter per provider

```python
class AnthropicRuntime:
    async def stream(self, input):
        async for chunk in self.client.messages.create(...):
            if chunk.type == "content_block_start":
                if chunk.content_block.type == "text":
                    yield ModelEvent.TextDeltaStart()
                elif chunk.content_block.type == "tool_use":
                    yield ModelEvent.ToolUseStart(id=chunk.content_block.id, name=chunk.content_block.name)
            elif chunk.type == "content_block_delta":
                if chunk.delta.type == "text_delta":
                    yield ModelEvent.TextDelta(chunk.delta.text)
                ...
```

```python
class OpenAIRuntime:
    async def stream(self, input):
        async for chunk in self.client.chat.completions.create(...):
            choice = chunk.choices[0]
            if choice.delta.content:
                yield ModelEvent.TextDelta(choice.delta.content)
            elif choice.delta.tool_calls:
                ...
```

Adapter knows provider format. Loop knows ModelEvent.

---

## 5. Capabilities

```python
class Capabilities:
    supports_tools: bool
    supports_streaming: bool
    supports_caching: bool
    supports_parallel_tools: bool
    supports_image_input: bool
    context_window: int
    max_output_tokens: int
    pricing: Pricing

class Pricing:
    input: float  # USD per 1M token
    output: float
    cache_read: float | None
```

Loop check: `if runtime.capabilities().supports_caching: enable_cache_control()`.

---

## 6. Tokenizer

Each provider:

- Anthropic: ANT tokenizer (Claude family)
- OpenAI: tiktoken (cl100k_base for 3.5/4, etc.)
- Bedrock: same as Anthropic for Claude

Token count differ ~5-10% between tokenizers for same text.

Runtime expose `estimateTokens(messages)`.

---

## 7. Error normalize

Each provider has own errors:

- Anthropic: `RateLimitError`, `APIError`, ...
- OpenAI: `openai.RateLimitError`, `openai.APIError`, ...

Runtime catch + classify:

```python
class RuntimeError(Enum):
    RATE_LIMIT = "rate_limit"
    TIMEOUT = "timeout"
    AUTH = "auth"
    SERVER = "server"
    VALIDATION = "validation"
    CONTENT_FILTER = "content_filter"
    UNKNOWN = "unknown"

class AnthropicRuntime:
    def classify_error(self, e):
        if isinstance(e, RateLimitError):
            return RuntimeError.RATE_LIMIT
        if isinstance(e, APITimeoutError):
            return RuntimeError.TIMEOUT
        ...
```

Loop / failover use normalized class.

---

## 8. Tool spec conversion

Each provider has own tool spec format:

```python
class AnthropicRuntime:
    def convert_tool(self, tool):
        return {
            "name": tool.name,
            "description": tool.description,
            "input_schema": tool.input_model.model_json_schema(),
        }

class OpenAIRuntime:
    def convert_tool(self, tool):
        return {
            "type": "function",
            "function": {
                "name": tool.name,
                "description": tool.description,
                "parameters": tool.input_model.model_json_schema(),
            }
        }
```

Wrap "BaseTool" -> provider-specific spec.

---

## 9. Cost calculation

Runtime knows pricing:

```python
def calculate_cost(self, usage):
    p = self.capabilities().pricing
    return (
        usage.input_tokens * p.input
        + usage.output_tokens * p.output
        + (usage.cache_read_tokens or 0) * (p.cache_read or 0)
    ) / 1_000_000
```

Per-runtime accurate. Loop aggregate session cost.

---

## 10. When to introduce abstraction?

| Stage | Abstraction? |
|-------|--------------|
| MVP, 1 provider | NO (couple to SDK) |
| 1 provider, anticipate change | Light wrapper |
| 2+ providers | YES (formal Runtime) |
| Multi-tenant | YES + auth profile layer |
| Production | YES + failover + observability |

OH = MVP/light. OC = production.

---

## 11. Pattern phai theo

### PATTERN -- Normalize ModelEvent

Don't leak provider format up.

### PATTERN -- Capabilities truthful

Don't claim feature not supported.

### PATTERN -- Tokenizer per runtime

Use provider's own.

### PATTERN -- Error classify

Loop logic on classification.

---

## 12. Anti-pattern

> WARNING -- isinstance check provider type in loop:
>
> ```python
> if isinstance(client, AsyncAnthropic): ...  # ANTI
> ```
>
> Use capabilities flag.

> WARNING -- Hard-code tokenizer:
>
> `tiktoken.encoding_for_model("gpt-4")` in loop. Per-provider.

> WARNING -- 5 provider, 1 monolith runtime:
>
> Switch statement hell. Class per provider.

---

## 13. Related

- [openclaw-runtime-architecture](./openclaw-runtime-architecture.md)
- [openharness-api-client](./openharness-api-client.md)
- [streaming-protocol-anthropic-style](./streaming-protocol-anthropic-style.md)
- [comparison](./comparison.md)

---

## Source pins

- `oc/docs/concepts/agent-runtimes.md`
- `oh/src/openharness/engine/query_engine.py`
