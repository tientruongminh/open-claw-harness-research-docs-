# ADR-005 -- Sanitize Messages at API Boundary

## Status

Accepted.

## Context

Conversation history can develop "structural problems":

- Trailing `tool_use` without matching `tool_result` (orphan from crashed turn)
- Non-standard content shapes
- Empty messages

LLM API rejects these with HTTP 400. Loop must clean.

Options:

A. Mutate `_messages` to fix (destructive)
B. Validate at write time (catch early)
C. Sanitize at API boundary (defensive copy)

## Decision

**Always sanitize a copy of `_messages` immediately before API call. Never mutate `_messages` directly.**

```python
def to_api_messages(self):
    sanitized = sanitize(self._messages)   # returns NEW list
    return [serialize(m) for m in sanitized]


def sanitize(messages):
    result = list(messages)
    # remove trailing orphan tool_use
    # normalize content shape
    # ... (without mutating input)
    return result
```

`_messages` remains pristine (original history). API call uses cleaned copy.

## Consequences

### Positive

- `_messages` retains full history (audit / replay)
- Sanitization = pure function (testable)
- Bug in sanitizer doesn't corrupt source
- Easy to add new rules to sanitizer

### Negative

- Allocates new list every turn (small cost)
- Sanitization logic must stay in sync with API requirements

### Mitigation

- Cache sanitized version if perf matters
- Comprehensive tests for each invariant

## Alternatives considered

- **Mutate `_messages` to fix**: Loss of history. Risk of corrupting next compaction. Rejected.
- **Reject at write time**: Can't always detect (e.g., orphan only known after next turn). Rejected.

## What sanitize handles

- Trailing orphan tool_use -> remove
- Tool_use without follow-up tool_result -> remove tool_use
- Empty content -> filter
- Wrong type discriminator -> error log

Adding rule: add to `sanitize`, add test.

## Source pins

- `oh/src/conversation/sanitize.py`
- See [chapter 5 openharness-sanitize-history](../05-context-memory/openharness-sanitize-history.md)
