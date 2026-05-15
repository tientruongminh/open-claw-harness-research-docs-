# Hook Surfaces (OC)

> **TL;DR**
>
> OC expose 8 lifecycle hook events: `before_tool_call`, `after_tool_call`, `on_message_received`, `before_model_call`, `after_model_call`, `before_compaction`, `after_session_end`, `before_message_send`. Plugin register handler -> harness call at lifecycle point. Handlers can: continue, deny, mutate event, replace. Pattern enable cross-cutting concerns (audit, security, telemetry, mutation) without touching core code.

---

## 1. The 8 events

| Event | When | Use cases |
|-------|------|-----------|
| `on_message_received` | New user input arrives | Filter input, redact PII |
| `before_model_call` | About to call LLM | Log prompt, inject context |
| `after_model_call` | LLM responded | Log tokens / cost, detect drift |
| `before_tool_call` | About to dispatch tool | Permission, audit |
| `after_tool_call` | Tool completed | Audit, post-process |
| `before_message_send` | About to send to channel | Final filter, format |
| `before_compaction` | About to compact history | Backup, persist memory |
| `after_session_end` | Session terminating | Archive, cleanup |

---

## 2. Handler signature

```typescript
type HookHandler<E> = (event: E) => Promise<HookDecision>;

type HookDecision =
    | "continue"
    | { type: "deny", reason: string }
    | { type: "mutate", event: E }
    | { type: "replace", value: any };
```

---

## 3. on_message_received

```typescript
api.registerHook("on_message_received", async (event) => {
    const { text, userId, channel } = event;

    // detect & redact PII
    const redacted = redactPII(text);
    if (redacted !== text) {
        return { type: "mutate", event: { ...event, text: redacted } };
    }
    return "continue";
});
```

Sanitize before agent sees.

---

## 4. before_model_call

```typescript
api.registerHook("before_model_call", async (event) => {
    const { messages, tools, model } = event;
    const tokens = await estimateTokens(messages);

    metrics.histogram("model.prompt_tokens", tokens, {model});

    if (tokens > 100_000) {
        return { type: "deny", reason: "prompt exceeds 100k cap" };
    }
    return "continue";
});
```

Cost / safety gate before expensive LLM call.

---

## 5. after_model_call

```typescript
api.registerHook("after_model_call", async (event) => {
    const { tokenUsage, latency, model } = event;

    metrics.counter("model.call").inc({ model });
    metrics.histogram("model.latency_ms", latency, { model });
    metrics.histogram("model.output_tokens", tokenUsage.output, { model });

    costTracker.add({
        model,
        inputTokens: tokenUsage.input,
        outputTokens: tokenUsage.output,
    });
    return "continue";
});
```

Telemetry / cost roll-up.

---

## 6. before_tool_call

```typescript
api.registerHook("before_tool_call", async (event) => {
    const { tool, args, ctx } = event;

    // audit
    await auditLog.write({
        ts: Date.now(),
        kind: "tool_call_attempt",
        tool: tool.name,
        args,
        userId: ctx.userId,
    });

    // approval flow
    if (tool.sideEffects?.includes("fs:delete")) {
        const approved = await requestApproval(ctx.userId, tool, args);
        if (!approved) {
            return { type: "deny", reason: "user denied approval" };
        }
    }

    return "continue";
});
```

Already covered: [chapter 4 before-after-tool-hook](../04-tool-management/before-after-tool-hook.md).

---

## 7. after_tool_call

```typescript
api.registerHook("after_tool_call", async (event) => {
    const { tool, args, result, durationMs, ctx } = event;

    await auditLog.write({
        ts: Date.now(),
        kind: "tool_call_complete",
        tool: tool.name,
        success: !result.isError,
        durationMs,
        userId: ctx.userId,
    });

    metrics.histogram("tool.duration_ms", durationMs, { tool: tool.name });
    metrics.counter("tool.call").inc({ tool: tool.name, success: !result.isError });

    return "continue";
});
```

Post-exec telemetry.

---

## 8. before_message_send

```typescript
api.registerHook("before_message_send", async (event) => {
    const { text, channel, peer } = event;

    // strip <think> tags from output
    const cleaned = text.replace(/<think>[\s\S]*?<\/think>/g, "");

    if (cleaned !== text) {
        return { type: "mutate", event: { ...event, text: cleaned } };
    }
    return "continue";
});
```

Output filter.

---

## 9. before_compaction

```typescript
api.registerHook("before_compaction", async (event) => {
    const { sessionId, messagesToCompact } = event;

    // memory plugin flushes pending state
    await myMemoryPlugin.flush(sessionId);

    return "continue";
});
```

Notifies plugins to save state.

---

## 10. after_session_end

```typescript
api.registerHook("after_session_end", async (event) => {
    const { sessionId, agentId, durationSec, totalTokens, totalCost } = event;

    await sessionArchive.archive(sessionId);
    await metrics.session_complete.inc({ agentId });
    await alertOnExpensive(totalCost);

    return "continue";
});
```

Cleanup + archive.

---

## 11. Multiple hooks per event

```typescript
api.registerHook("before_tool_call", auditHandler);
api.registerHook("before_tool_call", approvalHandler);
api.registerHook("before_tool_call", metricsHandler);
```

All called. Order = registration order. Any deny = block.

---

## 12. Hook plugin types

Common pattern:

| Plugin | Hooks used | Purpose |
|--------|-----------|---------|
| Audit plugin | before_tool, after_tool, after_session_end | Full audit log |
| Metrics plugin | before_model, after_model, after_tool | Telemetry |
| Security plugin | before_tool, on_message_received | Policy enforcement |
| Memory plugin | before_compaction | State flushing |
| Cost plugin | after_model | Cost tracking |

1 plugin = focused use of 1-3 hooks.

---

## 13. Hook performance

Hooks run in loop hot path. Slow hook = slow agent.

| Hook | Acceptable time |
|------|----------------|
| Sync simple (regex) | <1ms |
| Async metric increment | <5ms |
| Audit write | <10ms |
| External API | <100ms (cache aggressively) |

Hooks block. Sequential. 5 hooks @ 20ms = 100ms per call.

---

## 14. Hook errors

Hook throws -> harness:

```python
try:
    decision = await hook(event)
except Exception as e:
    logger.error("hook failed", hook=hook.name, error=e)
    # default = continue (don't break loop because of metric error)
    decision = "continue"
```

Don't let metrics hook kill agent. Log + continue.

---

## 15. Pattern phai theo

### PATTERN -- Hooks for cross-cutting

Audit, metrics, security. Not business logic.

### PATTERN -- Idempotent

Hook called twice = same effect.

### PATTERN -- Fast or skip

Slow hook = move to async queue.

### PATTERN -- Error doesn't crash

Hook fail -> log, continue.

---

## 16. Anti-pattern

> WARNING -- Business logic in hook:
>
> `before_tool_call` does customer lookup, format response. That's the agent's job.

> WARNING -- Slow blocking hook:
>
> 500ms call per tool. Multiply per call. Latency dies.

> WARNING -- Hook side effect not idempotent:
>
> Hook increments counter. Retry -> double count.

---

## 17. Related

- [openharness-hook-events](./openharness-hook-events.md)
- [audit-and-observability](./audit-and-observability.md)
- [chapter 4 before-after-tool-hook](../04-tool-management/before-after-tool-hook.md)
- [chapter 9 plugin-sdk-surfaces](../09-gateway-channels/plugin-sdk-surfaces.md)

---

## Source pins

- `oc/docs/plugins/hooks.md`
- `oc/src/hook-runner.ts`
