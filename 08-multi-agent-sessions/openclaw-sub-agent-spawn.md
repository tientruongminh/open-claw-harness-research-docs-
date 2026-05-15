# OpenClaw -- Sub-Agent Spawn

> **TL;DR**
>
> Sub-agent = spawned child by main agent for specific task. Lifecycle: spawn -> run isolated -> return result -> die. Inherits filtered tools / workspace from parent. Prompt mode `minimal` or `none`. Resource limit (max_turns, max_tokens). Main can `await` (block) hoac fire-and-forget. Pattern critical cho complex task decompose va parallel work.

---

## 1. Spawn API

```typescript
const result = await api.spawnSubAgent({
    parentAgentId: "main-bot",
    promptMode: "minimal",
    task: "Translate this paragraph to Vietnamese: ...",
    tools: [],                  # no tools needed
    maxTurns: 1,
    maxTokens: 1000,
    timeout: 30000,
});

# result.output = "Đoạn dịch tiếng Việt..."
```

---

## 2. Parameters

| Param | Use |
|-------|-----|
| `parentAgentId` | For inheritance and audit trail |
| `promptMode` | `full`/`minimal`/`none` |
| `task` | The prompt for sub-agent |
| `tools` | Subset of parent's tools |
| `maxTurns` | Cap loop iterations |
| `maxTokens` | Cap output budget |
| `timeout` | Wall clock |
| `workspace` | Inherit or fresh dir |
| `identity` | Custom identity overlay |

---

## 3. Lifecycle

```
1. Parent emit spawnSubAgent
2. Gateway create sub-session (own ID, own JSONL)
3. Load minimal prompt + task
4. Run loop with sub-config
5. Loop emit final assistant text
6. Return text to parent as result
7. Sub-session ends, JSONL archived
```

Sub-session entirely separate from parent session. Parent receives **result only**.

---

## 4. Tool inheritance

```typescript
await spawnSubAgent({
    tools: ["read_file", "grep"],   # explicit subset
});
```

Sub-agent only see specified tools. Even if parent has 50 tools.

Or:

```typescript
await spawnSubAgent({
    inheritTools: true,           # all parent's tools
});
```

Risk: sub-agent run destructive tools without parent's oversight.

Safer: explicit list.

---

## 5. Workspace

```typescript
# Inherit
await spawnSubAgent({
    workspace: "inherit",   # use parent cwd
});

# Fresh
await spawnSubAgent({
    workspace: "fresh",     # temp dir
});

# Specific
await spawnSubAgent({
    workspace: "/path/to/dir",
});
```

Different workspaces -> isolation.

---

## 6. Identity

Sub-agent can have different identity:

```typescript
await spawnSubAgent({
    promptMode: "none",
    identity: "You are a translator. Translate text only.",
});
```

Sub-agent is **specialized**.

---

## 7. Await vs fire-and-forget

### Await (synchronous)

```typescript
const result = await spawnSubAgent({...});
// parent blocks here
```

Parent halt until sub return. Simple but blocking.

### Fire-and-forget

```typescript
const handle = await spawnSubAgent({...}, { fire: true });
// continue immediately, work in background

// Later
const result = await handle.poll();
```

Parent continue. Multiple sub run parallel. Use case: parallelize subtasks.

---

## 8. Communication

Sub-agent can:
- Return final text
- Stream events to parent (if parent subscribe)
- Call back tools (if granted)

Parent see:
- Stream events (intermediate)
- Final result
- Error or timeout

---

## 9. Cost / audit

Sub-agent calls counted under parent agent's cost.

Audit log:
```
[req-123] spawn sub-agent translator
  [sub-456] turns=1 tokens=500 cost=$0.01
[req-123] sub-agent done, parent resume
```

---

## 10. Failure handling

Sub-agent fail (timeout, error):

```typescript
try {
    const result = await spawnSubAgent({...});
} catch (e) {
    if (e instanceof SubAgentTimeout) {
        // fallback
    }
}
```

Parent decide fallback. Sub doesn't recover itself.

---

## 11. Pattern phai theo

### PATTERN -- Sub-agent transient

Spawn, run, done. Don't keep alive.

### PATTERN -- Explicit tool subset

Filter for safety.

### PATTERN -- Bound resources

maxTurns + maxTokens + timeout = no runaway.

### PATTERN -- Audit parent

Cost / output attributed to parent.

---

## 12. Anti-pattern

> WARNING -- Sub-agent recursive spawn:
>
> Sub-agent spawn another sub -> stack explode. Limit depth.

> WARNING -- Sub-agent unbounded:
>
> No maxTurns. Loop forever.

> WARNING -- Sub-agent inherit all tools:
>
> Run shell, delete file unchecked.

> WARNING -- Sub-agent share state with parent:
>
> Race / mutation. Isolate.

---

## 13. So sanh OH

OH equivalent: `_build_coordinator_context_message` (`oh/src/openharness/engine/query_engine.py`) -- light QueryEngine spawn for sub-task:

```python
sub_engine = QueryEngine(
    api_client=parent.client,
    custom_prompt=task_prompt,
    tool_registry=filtered_registry,
    max_turns=5,
)
result = await consume(sub_engine.submit_message(input))
```

Manual but similar effect.

---

## 14. Related

- [concept-multi-agent](./concept-multi-agent.md) -- distinguish
- [openharness-sub-agent-coordinator](./openharness-sub-agent-coordinator.md)
- [openharness-swarm-pattern](./openharness-swarm-pattern.md)
- [spawn-and-await-pattern](./spawn-and-await-pattern.md)
- [chapter 6 openclaw-prompt-modes](../06-prompt-skills/openclaw-prompt-modes.md)

---

## Source pins

- `oc/docs/concepts/multi-agent.md`
- `oc/docs/api/spawn-sub-agent.md`
