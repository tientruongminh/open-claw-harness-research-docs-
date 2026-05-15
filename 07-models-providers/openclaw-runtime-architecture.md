# OpenClaw -- Runtime Architecture

> **TL;DR**
>
> OC `Runtime` = code adapter cho 1 provider, dieu phoi: API call, message format, streaming parse, error handling, retry, failover. Ships: AnthropicRuntime, OpenAIRuntime, CodexRuntime (local), BedrockRuntime, VertexRuntime. Tach interface chung -> loop khong biet provider nao. Provider-specific quirk (token counting, streaming format) handle trong runtime.

---

## 1. Interface

```typescript
interface AgentRuntime {
    stream(input: RuntimeStreamInput): AsyncIterable<ModelEvent>;
    estimateTokens(messages: Message[]): number;
    capabilities(): RuntimeCapabilities;
}

interface RuntimeCapabilities {
    supportsTools: boolean;
    supportsStreaming: boolean;
    supportsCaching: boolean;
    contextWindow: number;
    maxOutputTokens: number;
    pricing: PricingInfo;
}
```

Loop uses interface. Runtime implementation under it.

---

## 2. Stream signature

```typescript
async function* stream(input: RuntimeStreamInput): AsyncIterable<ModelEvent> {
    const apiMessages = convertToProviderFormat(input.messages);
    const apiTools = convertToProviderTools(input.tools);

    try {
        const response = await provider.messages.create({
            model: input.model,
            messages: apiMessages,
            tools: apiTools,
            stream: true,
            ...
        });

        for await (const chunk of response) {
            yield parseChunkToEvent(chunk);
        }
    } catch (e) {
        yield { type: "error", error: e };
    }
}
```

Generator yield events. Loop consume.

---

## 3. ModelEvent normalized

```typescript
type ModelEvent =
    | { type: "text_delta", text: string }
    | { type: "tool_use_start", id: string, name: string }
    | { type: "tool_use_delta", id: string, partial: string }
    | { type: "tool_use_complete", id: string, input: object }
    | { type: "turn_complete", usage: TokenUsage }
    | { type: "error", error: Error };
```

Each provider's streaming format -> normalized event. Loop process events.

---

## 4. Provider quirks

Each runtime handle quirks:

### Anthropic

- Streaming format: SSE with `content_block_start`, `content_block_delta`, `message_delta`
- Tool spec: `input_schema` field
- Prompt cache: `cache_control` marker
- Headers: `anthropic-version`

### OpenAI

- Streaming format: SSE with `choices[].delta`
- Tool spec: `function` wrapper
- No prompt cache (or different mechanism)
- Headers: `OpenAI-Beta`

### Bedrock

- AWS SDK call (not direct HTTP)
- Different auth (SigV4)
- Model ID format: `anthropic.claude-3-5-sonnet-20241022-v2:0`

### Vertex

- GCP auth
- Different endpoint path
- May need `project_id`

Runtime hide all this.

---

## 5. Retry + failover trong runtime

```typescript
class AnthropicRuntime {
    async stream(input) {
        for (let attempt = 0; attempt < this.maxRetries; attempt++) {
            try {
                return await this._actualStream(input);
            } catch (e) {
                if (this._isRetryable(e)) {
                    await sleep(this._backoff(attempt));
                    continue;
                }
                throw e;
            }
        }
        throw new MaxRetriesExceeded();
    }
}
```

Retry quirk per provider. Anthropic 429 -> exponential. OpenAI 503 -> retry. Bedrock throttle -> jitter.

---

## 6. Capabilities advertise

```typescript
class AnthropicRuntime implements AgentRuntime {
    capabilities() {
        return {
            supportsTools: true,
            supportsStreaming: true,
            supportsCaching: true,
            contextWindow: 200000,
            maxOutputTokens: 8192,
            pricing: { input: 3.0, output: 15.0, cached: 0.3 }
        };
    }
}
```

Loop / config can check `if (runtime.capabilities().supportsCaching)` then enable cache_control.

---

## 7. Token counter

Estimate before send:

```typescript
estimateTokens(messages: Message[]): number {
    // Anthropic uses Claude tokenizer
    return claudeTokenizer.count(messages);
}
```

Used for proactive compaction trigger.

OpenAI uses tiktoken, Anthropic uses different tokenizer.

---

## 8. Register runtime

```typescript
runtimeRegistry.register("anthropic", AnthropicRuntime);
runtimeRegistry.register("openai", OpenAIRuntime);
runtimeRegistry.register("codex", CodexRuntime);
```

Agent config:

```yaml
agent:
    modelChain:
        primary:
            runtime: anthropic
            authProfile: prod
            model: claude-3-5-sonnet
```

Loop resolve: `runtimeRegistry.get("anthropic")` -> instantiate with auth profile.

---

## 9. Codex runtime (special)

`CodexRuntime` is **local Anthropic-compat server**. Use for:

- Privacy (data stays local)
- Offline dev
- Cost (local model free)
- Testing (deterministic response)

Same API as Anthropic, different endpoint.

```yaml
authProfile:
    codex-local:
        provider: codex
        endpoint: http://localhost:8000
```

---

## 10. Provider plugin (extend)

Adding new provider = plugin manifest:

```typescript
api.registerRuntime("my-provider", MyProviderRuntime);
```

Loaded at gateway boot. Available in config.

---

## 11. So sanh OH

OH no formal runtime layer:

```python
client = AsyncAnthropic(...)
engine = QueryEngine(api_client=client, ...)
```

Code couples to Anthropic SDK directly. Swap requires wrap.

OH simpler -- OK for 1 provider. Multi-provider need wrap.

---

## 12. Pattern phai theo

### PATTERN -- Interface contract

Define ModelEvent normalize. Runtime convert.

### PATTERN -- Provider-specific retry

Each provider has own quirk. Runtime knows.

### PATTERN -- Capabilities advertise

Loop ask. Avoid surprise.

---

## 13. Anti-pattern

> WARNING -- Couple loop to provider:
>
> ```python
> if isinstance(response, AnthropicResponse): ...  # ANTI
> ```
>
> Use normalized event.

> WARNING -- Runtime hold state:
>
> Runtime stateless. State -> loop / engine.

> WARNING -- Provider-specific tool format leak:
>
> Tools defined `BaseTool`. Runtime convert to provider format.

---

## 14. Related

- [concept-model-vs-provider](./concept-model-vs-provider.md)
- [openclaw-auth-profiles](./openclaw-auth-profiles.md)
- [openclaw-model-failover](./openclaw-model-failover.md)
- [streaming-protocol-anthropic-style](./streaming-protocol-anthropic-style.md)
- [chapter 3 openclaw-streaming-events](../03-agent-loop/openclaw-streaming-events.md)

---

## Source pins

- `oc/docs/concepts/agent-runtimes.md`
- `oc/docs/concepts/model-failover.md`
