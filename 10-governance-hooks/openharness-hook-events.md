# OpenHarness Hook Events

> **TL;DR**
>
> OH has minimal hook system: `HookEvent` enum with ~6 events (`PRE_TOOL_USE`, `POST_TOOL_USE`, `USER_PROMPT_SUBMIT`, `STOP`, `NOTIFICATION`, `PRE_COMPACT`). User register handler via `register_hook(event, fn)`. Synchronous callback signature. Lighter than OC, no plugin process, no priority order, no deny/mutate spec (handlers return None or raise). Suits CLI tool with simple instrumentation.

---

## 1. HookEvent enum

```python
from enum import Enum

class HookEvent(Enum):
    PRE_TOOL_USE = "pre_tool_use"
    POST_TOOL_USE = "post_tool_use"
    USER_PROMPT_SUBMIT = "user_prompt_submit"
    STOP = "stop"
    NOTIFICATION = "notification"
    PRE_COMPACT = "pre_compact"
```

6 events. Cover most use cases.

---

## 2. Handler signature

```python
async def handler(event: HookEvent, payload: dict) -> dict | None:
    ...
```

Returns:
- `None` -> continue
- modified `payload` dict -> mutate

Raises:
- `HookDenied` -> deny

Simpler signature than OC.

---

## 3. Registration

```python
class QueryEngine:
    def register_hook(self, event: HookEvent, handler: Callable):
        self._hooks[event].append(handler)
```

Multiple handlers per event allowed. Order = registration.

---

## 4. PRE_TOOL_USE

```python
async def log_tool(event, payload):
    tool_name = payload["tool"].name
    args = payload["args"].model_dump()
    print(f"[hook] tool: {tool_name}, args: {args}")
    return None  # continue

engine.register_hook(HookEvent.PRE_TOOL_USE, log_tool)
```

Payload includes: `tool`, `args`, `context`.

---

## 5. POST_TOOL_USE

```python
async def metric_tool(event, payload):
    tool_name = payload["tool"].name
    duration_ms = payload["duration_ms"]
    success = not payload["result"].is_error

    metrics.histogram("tool.duration", duration_ms, tags={"tool": tool_name})
    return None
```

Payload: `tool`, `args`, `result`, `duration_ms`.

---

## 6. USER_PROMPT_SUBMIT

```python
async def filter_input(event, payload):
    text = payload["text"]
    if "DROP TABLE" in text.upper():
        raise HookDenied("dangerous keyword")
    return None
```

Sanitize / block before agent sees.

---

## 7. STOP

```python
async def on_stop(event, payload):
    reason = payload["reason"]  # "completed" / "max_turns" / "user_interrupt"
    session_id = payload["session_id"]
    print(f"[hook] session {session_id} stopped: {reason}")
    return None
```

End-of-session hook.

---

## 8. NOTIFICATION

```python
async def on_notification(event, payload):
    level = payload["level"]  # info / warn / error
    message = payload["message"]
    if level == "error":
        send_to_slack(message)
    return None
```

Notify on internal events (e.g., compaction occurred).

---

## 9. PRE_COMPACT

```python
async def backup_before_compact(event, payload):
    session_id = payload["session_id"]
    msgs = payload["messages_to_compact"]
    backup_path = f"/backups/{session_id}-pre-compact.json"
    with open(backup_path, "w") as f:
        json.dump(msgs, f)
    return None
```

Save state pre-compaction.

---

## 10. Sequential execution

```python
async def _run_hooks(self, event, payload):
    for handler in self._hooks.get(event, []):
        try:
            result = await handler(event, payload)
            if result is not None:
                payload = result   # mutate
        except HookDenied as e:
            raise   # propagate deny
        except Exception as e:
            logger.error(f"hook {handler} failed: {e}")
            # continue with other hooks
```

All hooks run. Deny raises, propagates.

---

## 11. Deny side effects

When `HookDenied` raised:

```python
try:
    payload = await self._run_hooks(HookEvent.PRE_TOOL_USE, payload)
except HookDenied as e:
    return ToolResult(
        output=f"Tool blocked: {e.reason}",
        is_error=True,
    )
```

Tool result with error. Model sees, plans alternative.

---

## 12. Comparison vs OC

| Aspect | OH | OC |
|--------|----|-----|
| Events | 6 | 8 |
| Handler signature | `(event, payload) -> dict\|None` | `(event) -> HookDecision` |
| Deny method | Raise exception | Return `{deny}` |
| Mutate method | Return modified payload | Return `{mutate, event}` |
| Replace method | (none) | Return `{replace, value}` |
| Priority order | Registration order only | Registration order |
| Plugin process | No (in-process) | Yes (separate) |
| Error -> continue | Yes | Yes |

OH simpler, in-process. OC richer, plugin-isolated.

---

## 13. Example -- full audit chain

```python
async def audit(event, payload):
    log_entry = {
        "ts": time.time(),
        "event": event.value,
        "payload": serialize(payload),
    }
    audit_file.write(json.dumps(log_entry) + "\n")
    return None

for event in HookEvent:
    engine.register_hook(event, audit)
```

Audit every hook point.

---

## 14. Limitations

OH hooks lack:

- Plugin isolation (handler crash = engine crash)
- Per-tenant scoping
- Hook priority / ordering control
- `replace` decision (OC has)
- Async parallel hook execution (sequential only)

For CLI / dev = fine. Production = use OC or DIY scaling.

---

## 15. Pattern phai theo

### PATTERN -- Register at engine init

Don't dynamically register mid-session.

### PATTERN -- Idempotent

Hook can be called many times. No accumulating side effect.

### PATTERN -- Fast

Sequential. Slow hook = slow agent.

### PATTERN -- Log + continue on error

Don't crash agent for telemetry bug.

---

## 16. Anti-pattern

> WARNING -- Hook that modifies tool registry:
>
> Runtime modifications break cache + cause race.

> WARNING -- Slow hook in PRE_TOOL_USE:
>
> Every tool call delayed. Cache external calls.

> WARNING -- Throw arbitrary exception:
>
> `HookDenied` is graceful. Other exception logged, continued. Misleading.

---

## 17. Related

- [hook-surfaces](./hook-surfaces.md)
- [audit-and-observability](./audit-and-observability.md)
- [chapter 4 before-after-tool-hook](../04-tool-management/before-after-tool-hook.md)

---

## Source pins

- `oh/src/hooks/hook_manager.py`
- `oh/src/hooks/events.py`
