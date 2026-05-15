# Plugin SDK Surfaces (OC)

> **TL;DR**
>
> OC plugin SDK expose ~10 surface for plugin to declare capabilities: `registerTool`, `registerRuntime`, `registerChannel`, `registerMemoryBackend`, `registerHook` (8 hook types), `registerTrustedToolPolicy`, `contributeProviderPrompt`, `onShutdown`, `onConfigChange`. Each surface narrow + well-defined. Plugin author know exactly where to plug in. Pattern tach concern: tool plugin only register tools, channel plugin only channel.

---

## 1. Surface inventory

| Surface | Purpose | Used by |
|---------|---------|---------|
| `registerTool` | Add agent-callable tool | Tool plugins |
| `registerRuntime` | Add LLM provider | Runtime plugins |
| `registerChannel` | Add I/O transport | Channel plugins |
| `registerMemoryBackend` | Add memory storage | Memory plugins |
| `registerHook(event)` | Lifecycle callbacks | Any plugin |
| `registerTrustedToolPolicy` | Per-tool-call policy | Security plugins |
| `contributeProviderPrompt` | Provider prompt tuning | Runtime plugins |
| `onShutdown` | Cleanup callback | Any plugin |
| `onConfigChange` | React to config reload | Any plugin |
| `registerCommand` | Admin command | Ops plugins |

10 surfaces. Each focused.

---

## 2. `registerTool`

```typescript
api.registerTool({
    name: string,
    description: string,
    inputSchema: TSchema,
    handler: async ({args, ctx}) => result,
    sideEffects?: string[],
    optional?: boolean,
});
```

Already covered: [chapter 4 openclaw-tool-registration](../04-tool-management/openclaw-tool-registration.md).

---

## 3. `registerRuntime`

```typescript
api.registerRuntime("anthropic", AnthropicRuntime);
```

Already covered: [chapter 7 openclaw-provider-plugin](../07-models-providers/openclaw-provider-plugin.md).

---

## 4. `registerChannel`

```typescript
api.registerChannel("telegram", {
    inbound: () => AsyncIterable<MessageEnvelope>,
    sendOutbound: (env) => Promise<void>,
    capabilities: () => ChannelCapabilities,
});
```

Already covered: [channel-plugins](./channel-plugins.md).

---

## 5. `registerMemoryBackend`

```typescript
api.registerMemoryBackend("lance", {
    slots: ["semantic-search"],
    methods: {
        search: async (query, limit) => results,
        index: async (content) => void,
    },
});
```

Already covered: [chapter 5 openclaw-memory-plugin-slots](../05-context-memory/openclaw-memory-plugin-slots.md).

---

## 6. `registerHook` -- 8 events

```typescript
api.registerHook("before_tool_call", async (event) => { ... });
api.registerHook("after_tool_call", async (event) => { ... });
api.registerHook("on_message_received", async (event) => { ... });
api.registerHook("before_model_call", async (event) => { ... });
api.registerHook("after_model_call", async (event) => { ... });
api.registerHook("before_compaction", async (event) => { ... });
api.registerHook("after_session_end", async (event) => { ... });
api.registerHook("before_message_send", async (event) => { ... });
```

Already covered: [chapter 4 before-after-tool-hook](../04-tool-management/before-after-tool-hook.md) + [chapter 10](../10-governance-hooks/hook-surfaces.md).

---

## 7. `registerTrustedToolPolicy`

```typescript
api.registerTrustedToolPolicy(async ({tool, args, ctx}) => {
    if (notAllowed(tool, args, ctx)) {
        return { allow: false, reason: "..." };
    }
    return { allow: true };
});
```

Already covered: [chapter 4 openclaw-trusted-policy](../04-tool-management/openclaw-trusted-policy.md).

---

## 8. `contributeProviderPrompt`

```typescript
api.contributeProviderPrompt("anthropic", {
    interactionStyle: "...",
    toolCallStyle: "...",
    executionBias: "...",
    stablePrefix: "...",
    dynamicSuffix: "...",
});
```

Plugin tune provider-specific prompt. Slot-based.

Already covered: [chapter 6 openclaw-stable-volatile-boundary](../06-prompt-skills/openclaw-stable-volatile-boundary.md).

---

## 9. `onShutdown`

```typescript
api.onShutdown(async () => {
    await this.flushPending();
    await this.closeConnections();
});
```

Plugin cleanup. Gateway wait up to 10s.

---

## 10. `onConfigChange`

```typescript
api.onConfigChange(async (newConfig) => {
    // adapt to new config
    if (newConfig.feature_flag_x !== this.lastConfig.feature_flag_x) {
        await this.reconfigure();
    }
    this.lastConfig = newConfig;
});
```

Config reload (SIGHUP) -> plugin called. Update state.

---

## 11. `registerCommand`

```typescript
api.registerCommand("my-admin-command", async (args) => {
    return { ok: true, message: "..." };
});
```

User invoke:

```bash
openclaw plugin call my-plugin my-admin-command --foo=bar
```

For ops / debug helpers.

---

## 12. Plugin manifest

```json
{
    "id": "my-plugin",
    "version": "1.0.0",
    "surfaces": [
        "registerTool",
        "registerHook(after_tool_call)"
    ],
    "compat": {
        "openclaw": "^2.0"
    },
    "config": {
        "schema": {...}
    }
}
```

Manifest declares which surfaces used. Gateway validate plugin compat.

---

## 13. Test surfaces

```typescript
test("plugin registers expected tools", async () => {
    const mockApi = new MockPluginApi();
    await plugin.onLoad(mockApi);

    expect(mockApi.registeredTools).toContainEqual({name: "my_tool", ...});
});
```

Mock api, check registrations.

---

## 14. Pattern phai theo

### PATTERN -- Use minimal surfaces

1 plugin = focused. Don't sprinkle 10 surfaces.

### PATTERN -- Idempotent register

Reload re-register same. No conflict error.

### PATTERN -- Document surfaces in manifest

Declare upfront.

---

## 15. Anti-pattern

> WARNING -- 1 plugin uses 5+ surfaces:
>
> Hard to maintain. Split.

> WARNING -- Register conditionally:
>
> `if (env === "prod") registerTool(...)` -- non-deterministic. Always register, check inside handler.

> WARNING -- Use undocumented surface:
>
> Plugin SDK has private API. Public surfaces only.

---

## 16. Related

- [concept-gateway](./concept-gateway.md)
- [channel-plugins](./channel-plugins.md)
- [chapter 4 openclaw-tool-registration](../04-tool-management/openclaw-tool-registration.md)
- [chapter 5 openclaw-memory-plugin-slots](../05-context-memory/openclaw-memory-plugin-slots.md)
- [chapter 7 openclaw-provider-plugin](../07-models-providers/openclaw-provider-plugin.md)
- [chapter 10 hook-surfaces](../10-governance-hooks/hook-surfaces.md)

---

## Source pins

- `oc/docs/plugins/sdk-overview.md` -- full surface list
- `oc/docs/plugins/api-reference.md` -- API docs
