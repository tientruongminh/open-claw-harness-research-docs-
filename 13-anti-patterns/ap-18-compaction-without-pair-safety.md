# AP-18 -- Compaction Without Pair Safety

**Severity**: Critical

## What

Compaction algorithm summarizes / removes old messages without preserving the `tool_use` / `tool_result` pair invariant.

```python
def compact(messages, keep_last_n):
    older = messages[:-keep_last_n]
    summary = summarize(older)
    return [summary_msg] + messages[-keep_last_n:]   # WRONG: may split pair
```

If `messages[-keep_last_n]` is a user message with `tool_result` and the matching `tool_use` is in `older`, API rejects.

## Why it's tempting

- Simple slicing
- Looks correct
- Works in tests with simple text-only messages

## What breaks

- API 400 error after compaction
- Loop retries -> same error
- Session unrecoverable
- Cost wasted on failed calls

## Example failure

```python
messages = [
    user("hi"),
    assistant("ok", tool_use="t1"),
    user(tool_result="t1": "..."),
    assistant("done"),
    user("more"),
    assistant("ok", tool_use="t2"),
    user(tool_result="t2": "..."),
    assistant("final"),
]
```

`compact(messages, keep_last_n=4)`:

```python
older = messages[:4]
recent = messages[4:]   # ["more", assistant_tool_use_t2, tool_result_t2, "final"]
return [summary] + recent
```

Looks OK! BUT:

```python
compact(messages, keep_last_n=3)
older = messages[:5]
recent = messages[5:]   # [assistant_tool_use_t2, tool_result_t2, "final"]
```

Wait, this is fine. Let me reconstruct:

```python
compact(messages, keep_last_n=2)
older = messages[:6]   # includes user(tool_result_t2)'s assistant_tool_use_t2 -- wait
recent = messages[6:]  # [tool_result_t2, "final"]
```

`recent[0]` is tool_result_t2 but tool_use_t2 was discarded into older. API: 400.

## Fix

Pair-safe boundary detection:

```python
def find_pair_safe_boundary(messages, target):
    """Find boundary such that:
     - At least target messages remain after boundary
     - Boundary doesn't split tool_use/tool_result pair
    """
    candidate = max(0, len(messages) - target)
    
    while candidate < len(messages):
        msg = messages[candidate]
        if has_tool_result(msg):
            # this message's tool_result requires previous tool_use
            # cannot start boundary here -> shift forward
            candidate += 1
            continue
        break
    
    return candidate


def compact(messages, target_keep):
    boundary = find_pair_safe_boundary(messages, target_keep)
    if boundary == 0:
        return messages   # nothing to compact
    
    older = messages[:boundary]
    recent = messages[boundary:]
    
    if not older:
        return messages
    
    summary = summarize(older)
    return [summary] + recent
```

`boundary` always at "safe" position. Resulting message list has pair invariant preserved.

## Test

```python
def test_compact_preserves_pair():
    msgs = [
        user("hi"),
        assistant("ok", tool_use="t1"),
        user(tool_result="t1"),
        assistant("done"),
        # ...
    ]
    
    for target in range(1, len(msgs)):
        result = compact(msgs, target)
        assert pair_invariant_holds(result)


def pair_invariant_holds(messages):
    for i, msg in enumerate(messages):
        if isinstance(msg.content, list):
            for block in msg.content:
                if isinstance(block, ToolUseBlock):
                    # next message must have matching tool_result
                    if i + 1 >= len(messages):
                        return False
                    next_msg = messages[i + 1]
                    if not isinstance(next_msg.content, list):
                        return False
                    matching = any(
                        isinstance(b, ToolResultBlock) and b.tool_use_id == block.id
                        for b in next_msg.content
                    )
                    if not matching:
                        return False
    return True
```

Property test catches.

## Related ADR

- [ADR-005 sanitize at API boundary](../12-adr/adr-005-sanitize-at-api-boundary.md)
- [ADR-006 reactive vs proactive compaction](../12-adr/adr-006-reactive-vs-proactive-compaction.md)

## Source pins

- See [chapter 5 compaction-pair-rule](../05-context-memory/compaction-pair-rule.md)
- See [chapter 5 openclaw-compaction-rules](../05-context-memory/openclaw-compaction-rules.md)
