# Spawn & Await Pattern

> **TL;DR**
>
> Spawn = parent agent invoke sub-agent task. Await = parent block waiting for result. Fire-and-forget = parent continue, poll later. Tools `spawn_agent`, `await_agent`, `agent_status` cua OH (and equivalent OC) cho phep model orchestrate explicit. Pattern: agent decompose -> spawn N sub -> await all -> compose. Critical cho parallelism (latency win) va separation of concerns (each sub focused).

---

## 1. 3 modes

| Mode | Semantic |
|------|----------|
| Await (sync) | Spawn, block until result |
| Fire (async) | Spawn, get handle, continue, await later |
| Fire-and-forget | Spawn, ignore result |

```python
# Await
result = await spawn_agent("translator", input)

# Fire
handle = spawn_agent("translator", input, mode="fire")
# ... do other work
result = await handle.poll()

# Fire-and-forget
spawn_agent("logger", "background log", mode="fire_forget")
# never await
```

---

## 2. Tools (OH-style)

```python
spawn_agent(
    agent_type: str,         # which sub-agent identity
    task: str,                # the prompt
    mode: Literal["await", "fire", "fire_forget"] = "await",
    tools: list[str] = [],    # tool subset
    max_turns: int = 5,
    timeout_seconds: int = 30,
) -> str | AgentHandle
```

Model invoke this tool. Sub-agent run. Result back.

---

## 3. Await flow

```
User: "Refactor utils.py"
Main agent:
  spawn_agent(type="refactorer", task="refactor src/utils.py", mode="await")
  -> result: "Refactored. Changed 3 methods..."
  
Main respond to user: "Done. Refactor summary: ..."
```

Synchronous from model perspective. Blocking but simple.

---

## 4. Fire flow

```
User: "Refactor 10 files"
Main agent:
  handle1 = spawn_agent(... mode="fire", task="refactor file 1")
  handle2 = spawn_agent(... mode="fire", task="refactor file 2")
  ... 10 handles

  # Continue thinking, plan
  
  # Now await all
  for h in handles:
    result = await_agent(h)
  
  # Compose summary
```

Parallel. Faster wall-clock.

---

## 5. Status check

```python
status = agent_status(handle)
# returns: { "state": "running" | "completed" | "failed", "progress": "...", "result": ...}
```

Poll if sub takes long. Or wait.

---

## 6. Handle pattern

```python
class AgentHandle:
    def __init__(self, sub_session_id):
        self.sub_session_id = sub_session_id

    async def poll(self):
        # check status
        ...

    async def await_result(self, timeout=30):
        # block until done or timeout
        ...

    def cancel(self):
        # signal cancel to sub
        ...
```

Handle = reference to background sub. Operate via methods.

---

## 7. Timeout

```python
handle = spawn_agent(... mode="fire")
try:
    result = await handle.await_result(timeout=30)
except TimeoutError:
    handle.cancel()
    result = "Sub-agent took too long, cancelled"
```

Bound time. Don't hang forever.

---

## 8. Cost attribution

Sub-agent cost rolls up to parent:

```
Main session cost: $0.50
  Sub-agent 1 (refactor): $0.05
  Sub-agent 2 (test): $0.03
  ...
```

Aggregate audit. Per-call breakdown.

---

## 9. Concurrency limit

```python
SEMAPHORE = asyncio.Semaphore(5)  # max 5 sub concurrent

async def spawn_with_limit(...):
    async with SEMAPHORE:
        return await spawn_agent(...)
```

Avoid 100 parallel sub-agents -> API rate limit hammer.

---

## 10. Streaming from sub

```python
async def streaming_sub_to_main():
    handle = spawn_agent(... mode="fire", stream_back=True)
    async for event in handle.stream():
        yield event   # forward to user
```

User see sub-agent's intermediate steps.

---

## 11. Error propagation

```python
try:
    result = await spawn_agent(...)
except SubAgentError as e:
    # decide: retry, fallback, abort, continue without
```

Sub error visible to parent. Parent decide policy.

---

## 12. Pattern phai theo

### PATTERN -- Match mode to need

Sync simple, async complex but parallel.

### PATTERN -- Always timeout

No spawn without time bound.

### PATTERN -- Bounded concurrency

Semaphore for swarm.

### PATTERN -- Cost cap per sub

Reject sub if exceed budget.

---

## 13. Anti-pattern

> WARNING -- Spawn forever:
>
> No timeout, no completion. Parent block forever.

> WARNING -- Forget to await:
>
> Fire-and-forget = no error visibility. Logger maybe, but task with critical result = bug.

> WARNING -- Sub spawn sub spawn sub:
>
> Nesting deep. Cap depth.

> WARNING -- Sub leak state to global:
>
> Module-level vars mutated. Stateless sub.

---

## 14. Related

- [openclaw-sub-agent-spawn](./openclaw-sub-agent-spawn.md)
- [openharness-sub-agent-coordinator](./openharness-sub-agent-coordinator.md)
- [openharness-swarm-pattern](./openharness-swarm-pattern.md)
- [chapter 4 openharness-43-builtin-survey](../04-tool-management/openharness-43-builtin-survey.md)

---

## Source pins

- `oc/docs/concepts/multi-agent.md`
- `oh/src/openharness/tools/spawn_agent_tool.py` (if exists)
