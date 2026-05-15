# ADR-017 -- Hook System for Cross-Cutting Concerns

## Status

Accepted.

## Context

Concerns that touch many places:

- Audit logging
- Metrics collection
- Cost tracking
- Permission enforcement
- Approval flows
- Filtering / sanitization

Options:

A. Inline in agent loop (loop becomes huge)
B. Subclass loop per concern (rigid)
C. Hook system (callbacks at named events)

## Decision

**Define hook events at loop lifecycle points. Plugins register handlers. Loop calls hooks; handlers can mutate, deny, or continue.**

Events: `on_message_received`, `before_model_call`, `after_model_call`, `before_tool_call`, `after_tool_call`, `before_compaction`, `after_session_end`.

```python
api.registerHook("before_tool_call", async (event) => {
    await audit(event);
    if (not_allowed(event)) return {deny: "..."};
    return "continue";
});
```

## Consequences

### Positive

- Concerns separate from loop
- Multiple plugins can hook same event (audit + metrics + security)
- Test hooks independently
- Optional (no hook = no cost)

### Negative

- Hooks block loop (slow hook = slow agent)
- Hook order matters (registration order)
- Hook errors must be handled
- Plugin SDK overhead

### Performance

5 hooks per event x 5 events per turn = 25 hook calls per turn. Each <10ms = 250ms overhead.

Mitigation:

- Idempotent hooks
- Async hooks where possible (audit -> queue)
- Skip hook if condition not met

### Error handling

Hook throws -> loop catches, logs, continues. Don't crash agent due to metric error.

Exception: `HookDenied` -> propagate, deny tool.

## Alternatives considered

- **Inline in loop**: loop > 1000 LOC. Hard to maintain. Rejected.
- **Subclass loop**: rigid, can't combine concerns. Rejected.
- **AOP / decorators**: language-specific. Less portable. Rejected.

## Source pins

- `oc/src/hooks/runner.ts`
- `oh/src/hooks/hook_manager.py`
- See [chapter 10 hook-surfaces](../10-governance-hooks/hook-surfaces.md)
