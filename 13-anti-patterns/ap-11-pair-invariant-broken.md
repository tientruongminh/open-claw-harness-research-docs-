# AP-11 -- Tool_use / Tool_result Pair Invariant Broken

**Severity**: Critical

## What

Sending messages to LLM API where a `tool_use` block has no matching `tool_result` in the next message (or vice versa).

```python
messages = [
    {"role": "user", "content": "list files"},
    {"role": "assistant", "content": [
        {"type": "tool_use", "id": "t1", "name": "bash", "input": {...}},
    ]},
    # MISSING: user message with tool_result for t1
    {"role": "user", "content": "now write a poem"},   # WRONG
]
```

## Why it's tempting

- Truncating history for token savings
- "I'll skip the boring tool result"
- Race condition: trim mid-pair
- Bug: forget to append tool_result after tool exec

## What breaks

- LLM API returns 400 error: "tool_use without matching tool_result"
- Session stuck
- No way to recover except clearing or fixing history

Anthropic / OpenAI both enforce this invariant. It's a training assumption.

## Example failure

Compaction code:

```python
def compact(messages, keep_last_n):
    return messages[-keep_last_n:]   # WRONG: may split pair
```

If `messages[-keep_last_n]` is a user message with `tool_result`, and the matching `tool_use` is at `messages[-keep_last_n - 1]`, API rejects.

## Fix

Pair-safe boundary in compaction:

```python
def find_pair_safe_boundary(messages, target):
    """Find boundary >= target that doesn't split a pair."""
    candidate = max(0, len(messages) - target)
    
    while candidate < len(messages):
        msg = messages[candidate]
        if has_tool_result(msg):
            # this tool_result's tool_use is in previous message
            # cannot start here -> shift forward
            candidate += 1
            continue
        break
    
    return candidate
```

Sanitization in `to_api_messages`:

```python
def sanitize(messages):
    # remove trailing assistant ending with orphan tool_use
    while messages:
        last = messages[-1]
        if has_orphan_tool_use(last, next_msg=None):
            messages.pop()
            continue
        break
    
    # filter orphan tool_result without matching tool_use
    # ... etc.
    
    return messages
```

## Detection

Add CI test:

```python
def test_pair_invariant(messages):
    tool_use_ids = []
    for i, msg in enumerate(messages):
        if isinstance(msg.content, list):
            for b in msg.content:
                if isinstance(b, ToolUseBlock):
                    tool_use_ids.append((i, b.id))
                elif isinstance(b, ToolResultBlock):
                    # must match a tool_use in i-1
                    assert any(
                        tid == b.tool_use_id for (j, tid) in tool_use_ids if j == i - 1
                    )
```

Run on all transcripts. Detect bugs.

## Related ADR

- [ADR-005 sanitize at API boundary](../12-adr/adr-005-sanitize-at-api-boundary.md)
- [ADR-006 reactive vs proactive compaction](../12-adr/adr-006-reactive-vs-proactive-compaction.md)

## Source pins

- See [chapter 5 compaction-pair-rule](../05-context-memory/compaction-pair-rule.md)
- See [chapter 5 openharness-sanitize-history](../05-context-memory/openharness-sanitize-history.md)
