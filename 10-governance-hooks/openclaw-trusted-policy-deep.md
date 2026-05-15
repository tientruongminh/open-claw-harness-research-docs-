# OpenClaw Trusted Policy (Deep Dive)

> **TL;DR**
>
> `registerTrustedToolPolicy` = OC's dynamic permission function. Plugin register policy(s); harness call all registered policies per tool call. Any deny -> block. Each policy receive `{tool, args, ctx}`. Can return allow / deny / modify-args / require-approval. Policies composable, ordered, short-circuiting. Pattern enables fine-grained context-aware authorization without modifying tool code.

---

## 1. Registration

```typescript
api.registerTrustedToolPolicy(async ({tool, args, ctx}) => {
    // ... decide
    return { allow: true };
});
```

Multiple registrations allowed. All evaluated.

---

## 2. Context object

```typescript
interface TrustedToolContext {
    tool: ToolDescriptor;
    args: object;
    ctx: {
        userId: string;
        tenantId: string;
        sessionId: string;
        agentId: string;
        channel: string;
        userScopes: string[];
        userRole: string;
        clock: Date;
        callHistory: ToolCall[];   // last N tool calls
    };
}
```

Rich context. Inspect everything.

---

## 3. Decision shape

```typescript
type PolicyDecision =
    | { allow: true }
    | { allow: false; reason: string }
    | { allow: true; modifiedArgs: object }      // mutate args
    | { allow: true; requireApproval: ApprovalSpec }  // human-in-loop
```

Beyond binary.

---

## 4. Composition

```python
async def evaluate_policies(tool, args, ctx):
    decisions = []
    for policy in registered_policies:
        decision = await policy({"tool": tool, "args": args, "ctx": ctx})
        decisions.append(decision)
        if not decision.allow:
            return decision   # short-circuit deny
        if decision.requireApproval:
            return decision   # short-circuit approval

    # if any modified args, apply
    final_args = args
    for d in decisions:
        if d.modifiedArgs:
            final_args = {**final_args, **d.modifiedArgs}

    return {"allow": True, "modifiedArgs": final_args}
```

ALL pass -> allow. ANY deny -> deny.

---

## 5. Example -- role-based

```typescript
api.registerTrustedToolPolicy(async ({tool, ctx}) => {
    if (tool.sideEffects?.includes("payment:charge")) {
        if (!ctx.userScopes.includes("billing:write")) {
            return { allow: false, reason: "insufficient scope: billing:write" };
        }
    }
    return { allow: true };
});
```

Scope-gated tools.

---

## 6. Example -- rate limit

```typescript
const sendCounts = new Map<string, number>();

api.registerTrustedToolPolicy(async ({tool, ctx}) => {
    if (tool.name === "send_email") {
        const key = `${ctx.tenantId}:${ctx.userId}`;
        const count = sendCounts.get(key) ?? 0;
        if (count >= 100) {
            return { allow: false, reason: "rate limit: 100 emails / hour" };
        }
        sendCounts.set(key, count + 1);
    }
    return { allow: true };
});
```

Per-user rate limit via policy.

---

## 7. Example -- arg modification

```typescript
api.registerTrustedToolPolicy(async ({tool, args}) => {
    if (tool.name === "send_email") {
        // force from-address
        return {
            allow: true,
            modifiedArgs: {
                ...args,
                from: "noreply@company.com",
            },
        };
    }
    return { allow: true };
});
```

Override args. Tool can't escape.

---

## 8. Example -- require approval

```typescript
api.registerTrustedToolPolicy(async ({tool, args, ctx}) => {
    if (tool.name === "delete_database") {
        return {
            allow: true,
            requireApproval: {
                level: "admin",
                message: `Delete DB ${args.dbName}?`,
                timeout: 60_000,
            },
        };
    }
    return { allow: true };
});
```

Triggers approval flow. User must confirm.

---

## 9. Example -- time-of-day

```typescript
api.registerTrustedToolPolicy(async ({tool, ctx}) => {
    const hour = ctx.clock.getHours();
    if (tool.name === "send_sms" && (hour < 9 || hour > 17)) {
        return { allow: false, reason: "SMS only during business hours" };
    }
    return { allow: true };
});
```

Business hours enforcement.

---

## 10. Example -- history-aware

```typescript
api.registerTrustedToolPolicy(async ({tool, ctx}) => {
    if (tool.name === "exec_sql") {
        const recent = ctx.callHistory.filter(c => c.toolName === "exec_sql").slice(-10);
        if (recent.length === 10 && recent.every(c => c.args.sql.startsWith("DROP"))) {
            return { allow: false, reason: "DROP storm detected" };
        }
    }
    return { allow: true };
});
```

Pattern detection.

---

## 11. Policy registration order

First registered = first evaluated. Often:

1. Tenant-scope check (cheap, deny early)
2. User-scope check
3. Tool-specific business rules
4. Cost / rate limit
5. Approval gating

Cheap deny first to short-circuit.

---

## 12. Policy testing

```typescript
test("payment scope policy", async () => {
    const decision = await myPolicy({
        tool: { name: "charge_card", sideEffects: ["payment:charge"] },
        args: { amount: 100 },
        ctx: { userScopes: ["read"], ... },
    });
    expect(decision.allow).toBe(false);
});
```

Pure function, easy to test.

---

## 13. Async + external lookup

```typescript
api.registerTrustedToolPolicy(async ({ctx, tool}) => {
    const user = await userDb.lookup(ctx.userId);
    if (user.suspended) {
        return { allow: false, reason: "user suspended" };
    }
    return { allow: true };
});
```

Watch latency. Cache lookups. Time-out (skip policy + alert).

---

## 14. Pattern phai theo

### PATTERN -- Policies = code

Test, version, review like any code.

### PATTERN -- Policies are plugin-able

Different team owns different policies.

### PATTERN -- Short-circuit on deny

Don't waste cycles after first deny.

### PATTERN -- Audit deny + reason

Even denies logged.

---

## 15. Anti-pattern

> WARNING -- Slow policy:
>
> 500ms DB lookup x 5 policies = 2.5s per tool call. Cache.

> WARNING -- Policy with side effects:
>
> Policy that sends Slack notification = not pure. Move side effect to hook.

> WARNING -- Inconsistent policy decision:
>
> Same args, different time -> different decision (not time-based). Bug.

---

## 16. Related

- [permission-model](./permission-model.md)
- [openharness-permission-modes](./openharness-permission-modes.md)
- [hook-surfaces](./hook-surfaces.md)
- [approval-flow-pattern](./approval-flow-pattern.md)
- [chapter 4 openclaw-trusted-policy](../04-tool-management/openclaw-trusted-policy.md)

---

## Source pins

- `oc/docs/security/trusted-tool-policy.md`
- `oc/src/policy-engine.ts`
