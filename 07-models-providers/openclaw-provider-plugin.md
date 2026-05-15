# OpenClaw -- Provider Plugin

> **TL;DR**
>
> Provider plugin = OC plugin extend runtime to support new provider. Register: `api.registerRuntime("my-provider", MyRuntime)`. MyRuntime implements `AgentRuntime` interface. Plugin can also **contribute prompt sections** (interaction_style, tool_call_style, execution_bias) cho provider-specific tuning. Tach prompt contribute thanh slot = plugin tune behavior without replacing core prompt.

---

## 1. Plugin manifest

```json
{
    "id": "openclaw-anthropic-plugin",
    "version": "1.0.0",
    "provides": {
        "runtimes": ["anthropic"]
    },
    "config": {
        "defaultModel": "claude-3-5-sonnet",
        "defaultRetries": 3
    }
}
```

---

## 2. Register runtime

```typescript
import { Plugin } from "@openclaw/sdk";

export const plugin: Plugin = {
    onLoad(api) {
        api.registerRuntime("anthropic", AnthropicRuntime);
    }
};

class AnthropicRuntime implements AgentRuntime {
    async *stream(input) {
        // call Anthropic API, parse SSE, yield ModelEvent
    }

    capabilities() {
        return {
            supportsTools: true,
            supportsCaching: true,
            contextWindow: 200000,
            ...
        };
    }
}
```

Plugin self-contained. Subclass interface.

---

## 3. Contribute prompt

`oc/docs/concepts/system-prompt.md:24-31`:

```typescript
api.registerProviderPromptContribution("anthropic", {
    interactionStyle: "When uncertain, ask for clarification rather than guessing.",
    toolCallStyle: "Use parallel tool calls when reading multiple files; sequential when ordered.",
    executionBias: "Prefer reading files over running them.",

    stablePrefix: "...",      # injected above cache boundary
    dynamicSuffix: "...",     # injected below cache boundary
});
```

Loop's prompt builder merge these contributions in dedicated slots.

### Slots

| Slot | Role |
|------|------|
| `interactionStyle` | How to converse |
| `toolCallStyle` | When/how to call tools |
| `executionBias` | What to prefer when ambiguous |
| `stablePrefix` | Above cache boundary -- contribute stable info |
| `dynamicSuffix` | Below cache boundary -- contribute per-turn info |

---

## 4. Why slots?

Plugin: "Anthropic models work best with X style."
Without slots: plugin replace entire prompt -> OC core intent lost.
With slots: plugin chen 1-2 line into named slot, core intact.

---

## 5. Lifecycle

```
1. Gateway boot -> load plugins
2. Each plugin calls api.registerRuntime + contributeProviderPrompt
3. Agent config references runtime name -> matched to plugin
4. Session start -> resolve runtime + contributions -> build prompt
5. Turn -> runtime.stream(input)
```

Hot reload: plugin update -> re-register -> agent NEXT session use new.

---

## 6. Version

```json
{
    "id": "anthropic-plugin",
    "version": "1.2.0",
    "compatibility": {
        "openclaw": "^2.0.0",
        "anthropic-sdk": "^0.20.0"
    }
}
```

Gateway check compat at load. Mismatch -> reject + warn.

---

## 7. Test provider plugin

```typescript
// Mock provider
const mockRuntime = new MockAnthropicRuntime();
mockRuntime.respondTo(input, mockResponse);

// Run agent
const result = await agent.runWithRuntime(mockRuntime, input);
assert(result.toolCallCount === 2);
```

Integration test: plugin -> runtime -> loop.

---

## 8. Capabilities matrix

Plugin advertise:

```typescript
capabilities() {
    return {
        supportsTools: true,
        supportsStreaming: true,
        supportsCaching: false,        # OpenAI doesn't have Anthropic-style cache
        supportsParallelTools: true,
        supportsImageInput: true,
        supportsAudioInput: false,
        contextWindow: 128000,
        maxOutputTokens: 4096,
        pricing: { input: 10, output: 30 }
    };
}
```

Loop check before use. Plugin claim what they can do.

---

## 9. Pricing info

```typescript
pricing: {
    input: 3.0,           # $ per 1M token
    output: 15.0,
    cached: 0.3,
    cacheWrite: 3.75
}
```

OC track per-session cost. Plugin provide accurate price -> billing accurate.

---

## 10. Auth handling

Plugin accept auth profile:

```typescript
class AnthropicRuntime {
    constructor(authProfile: AuthProfile) {
        this.client = new AnthropicSDK({
            apiKey: authProfile.api_key,
            baseURL: authProfile.endpoint,
        });
    }
}
```

Plugin doesn't generate keys. Plugin uses provided.

---

## 11. So sanh OH

OH no plugin system. Add provider = subclass `BaseRuntime` (if exists) or wrap API client.

```python
class MyProviderRuntime:
    async def stream(self, messages, ...):
        ...

engine = QueryEngine(api_client=MyProviderClient(), ...)
```

Manual integration. Less ergonomic but simpler.

---

## 12. Pattern phai theo

### PATTERN -- Plugin per provider

1 plugin = 1 provider. Don't bundle 5 providers in 1 plugin.

### PATTERN -- Capabilities truthful

Advertise accurately. Don't claim feature not supported.

### PATTERN -- Pricing up-to-date

Refresh per release. Stale price -> bad billing.

---

## 13. Anti-pattern

> WARNING -- Plugin replace prompt entirely:
>
> Loses OC core intent. Use slots.

> WARNING -- Plugin couple to UI:
>
> Runtime should be UI-agnostic. UI -> channel plugin.

> WARNING -- Plugin synchronous loop:
>
> Block gateway. Async everywhere.

---

## 14. Related

- [openclaw-runtime-architecture](./openclaw-runtime-architecture.md)
- [openclaw-auth-profiles](./openclaw-auth-profiles.md)
- [openclaw-model-failover](./openclaw-model-failover.md)
- [chapter 9 plugin-lifecycle](../09-gateway-channels/plugin-lifecycle.md)
- [chapter 6 openclaw-three-layer-assembly](../06-prompt-skills/openclaw-three-layer-assembly.md)

---

## Source pins

- `oc/docs/plugins/sdk-overview.md`
- `oc/docs/concepts/system-prompt.md:24-31` -- provider contribute
- `oc/docs/concepts/agent-runtimes.md`
