# OpenHarness -- Swarm Pattern

> **TL;DR**
>
> Swarm = nhieu sub-agent run **parallel** xu ly subtasks doc lap, merge ket qua. Khac coordinator (sequential). Use case: refactor 10 file (each independent), classify 100 doc, batch translate. Pattern: `asyncio.gather` spawn N sub-engines, await all, compose. Risk: cost spike (N x sub), race conditions if shared state. OH support via `_schedule_auto_dream` async pattern.

---

## 1. Swarm vs Coordinator

| | Coordinator | Swarm |
|-|-------------|-------|
| Execution | Sequential | Parallel |
| Dependencies | Each step needs prev | Independent subtasks |
| Speed | Slow (N x latency) | Fast (1 x latency, N x cost) |
| Use case | Decomposable workflow | Embarrassingly parallel |
| Failure | Fail step = halt | Fail 1 = others continue |

---

## 2. Swarm code

```python
async def swarm_refactor(engine, files):
    tasks = [
        spawn_step(engine, f"refactor {f}", filtered_tools=["read_file", "edit_file"])
        for f in files
    ]
    results = await asyncio.gather(*tasks, return_exceptions=True)

    # Filter success
    success = [r for r in results if not isinstance(r, Exception)]
    failed = [r for r in results if isinstance(r, Exception)]

    return {
        "refactored": success,
        "failed": failed,
    }
```

`asyncio.gather` = parallel run. `return_exceptions=True` = collect even errors.

---

## 3. Use case examples

### Refactor batch

```python
files = glob("src/*.py")
results = await swarm(engine, [f"rename method `oldName` to `newName` in {f}" for f in files])
```

10 files, 10 sub-agents, parallel. ~10x faster than sequential.

### Translate batch

```python
texts = ["text 1", "text 2", ...]
translations = await swarm(translator_engine, [f"translate: {t}" for t in texts])
```

### Classify batch

```python
docs = [...]
classifications = await swarm(classifier, [f"classify: {d}" for d in docs])
```

---

## 4. Cost amplification

Swarm = N x cost.

10 file refactor:
- Coordinator (sequential): 1 main + 10 sub = 11 LLM calls, ~$0.20
- Swarm: 1 main + 10 sub = 11 LLM calls, but **parallel** so user waits less, **same cost**

If swarm with many tools / large prompts -> cost amplify.

---

## 5. Rate limit collision

10 parallel calls to Anthropic -> rate limit hit.

Mitigate:
- Bounded concurrency (semaphore)
- Backoff on rate limit
- Multiple auth profiles for parallelism

```python
sem = asyncio.Semaphore(3)  # max 3 concurrent

async def bounded_spawn(task):
    async with sem:
        return await spawn_step(engine, task)

results = await asyncio.gather(*[bounded_spawn(t) for t in tasks])
```

3 concurrent max. Slower but reliable.

---

## 6. Shared state danger

If swarm sub-agents access same file:

```python
# Sub 1: edit src/utils.py
# Sub 2: edit src/utils.py
# RACE -- last write wins
```

Solutions:
- Per-sub workspace (each fresh copy)
- File-level lock
- Pre-partition task to non-overlapping files

OH default: same workspace -> swarm must partition explicitly.

---

## 7. Error handling

```python
results = await asyncio.gather(*tasks, return_exceptions=True)
for r in results:
    if isinstance(r, Exception):
        log.error(r)
    else:
        process(r)
```

Don't let 1 failure crash all. Collect.

Retry strategy:
- Retry failed sub
- Or report failed + complete partial

---

## 8. Stream all-at-once vs incremental

### All-at-once

```python
results = await asyncio.gather(*tasks)
yield results  # one big chunk
```

User wait full latency.

### Incremental

```python
async def streaming_swarm(tasks):
    pending = set(asyncio.create_task(t) for t in tasks)
    while pending:
        done, pending = await asyncio.wait(pending, return_when=asyncio.FIRST_COMPLETED)
        for task in done:
            yield await task
```

User see results as they arrive. Better UX.

---

## 9. Compose vs report

Swarm result composition:

### Compose

```python
results = await swarm(...)
final_text = await compose_agent.summarize(results)
```

Main agent compose with summary.

### Report

```python
results = await swarm(...)
return f"Processed {len(results)} items: {len(success)} OK, {len(failed)} failed."
```

Direct enumerate.

---

## 10. Idempotency requirement

Sub-agent in swarm = each may retry independently. Operation must be idempotent.

```python
# Bad
await spawn(... "create user...")  # creates dup on retry

# Good
await spawn(... "ensure user exists, create if not...")
```

---

## 11. So sanh OC

OC swarm pattern: same. `spawnSubAgent` returns Promise, `Promise.all`:

```typescript
const results = await Promise.all(
    files.map(f => spawnSubAgent({...}))
);
```

Equivalent semantic.

---

## 12. Pattern phai theo

### PATTERN -- Bounded concurrency

Semaphore. Avoid rate limit hammer.

### PATTERN -- Per-sub workspace if state matters

Avoid race.

### PATTERN -- Streaming incremental

Better UX.

### PATTERN -- Idempotent sub task

Retry safe.

---

## 13. Anti-pattern

> WARNING -- Unbounded swarm:
>
> 1000 file -> 1000 parallel sub -> API rate limit + memory spike + bill spike.

> WARNING -- Sub-tasks not independent:
>
> File A edit depends on B. Sub may race. Sequence or share via DB.

> WARNING -- Swarm fail = main fail:
>
> `asyncio.gather()` no `return_exceptions` -> 1 throw kill all.

> WARNING -- Swarm result ignored:
>
> Spawn 10 sub, use only first done. Other 9 = wasted cost.

---

## 14. Related

- [openharness-sub-agent-coordinator](./openharness-sub-agent-coordinator.md)
- [openclaw-sub-agent-spawn](./openclaw-sub-agent-spawn.md)
- [spawn-and-await-pattern](./spawn-and-await-pattern.md)
- [chapter 4 openharness-43-builtin-survey](../04-tool-management/openharness-43-builtin-survey.md) -- spawn_agent tool

---

## Source pins

- `oh/src/openharness/engine/query_engine.py` -- _schedule_auto_dream pattern
- `oh/src/openharness/tools/swarm_coordinate_tool.py` (if exists)
