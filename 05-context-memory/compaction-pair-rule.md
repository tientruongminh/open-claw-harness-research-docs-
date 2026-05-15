# Compaction Pair Rule -- Invariant Quan Trong Nhat

> **TL;DR**
>
> Trong moi history send to API: **moi `tool_use` block PHAI co matching `tool_result` block tiep theo**. Anthropic/OpenAI reject 400 neu vi pham. Compaction PHAI move boundary de tat ca pair intact. Sanitize PHAI strip orphan truoc gui. Pattern nay = **inviolable** -- vi pham = loop break. Hieu pattern = build compactor / sanitizer dung.

---

## 1. Quy tac

```
For every block of type "tool_use" with id=X in message N:
  there MUST exist a block of type "tool_result" with tool_use_id=X
  in message N+1 (immediately following user message).
```

API reject neu:

- Orphan tool_use (no result)
- Orphan tool_result (no use)
- tool_result preceded by no tool_use
- tool_use va tool_result split across more than 1 user message gap

---

## 2. Vi du valid history

```
user: "do task"
assistant: [text, tool_use(tu-1)]
user: [tool_result(tu-1)]
assistant: [text]
user: "next task"
assistant: [text, tool_use(tu-2), tool_use(tu-3)]
user: [tool_result(tu-2), tool_result(tu-3)]
assistant: [text]
```

Tat ca pair. OK.

---

## 3. Vi du invalid

### Case 1: orphan use

```
user: "do task"
assistant: [text, tool_use(tu-1)]
# missing user [tool_result(tu-1)]
user: "next"
assistant: ...
```

API reject. tu-1 orphan.

### Case 2: orphan result

```
user: [tool_result(tu-X)]   # khong co tool_use truoc
```

API reject.

### Case 3: split

```
assistant: [tool_use(tu-1), tool_use(tu-2)]
user: [tool_result(tu-1)]   # only 1, tu-2 orphan
assistant: ...
```

Reject.

---

## 4. Why this rule?

LLM training: tool_use produces tool_result in same exchange. Out-of-order = ambiguous, model could re-call.

API enforce de **consistent training distribution** + cleaner trace.

---

## 5. Compaction respect rule

Boundary move algorithm:

```python
def adjust_to_pair_boundary(messages, intended_cutoff):
    cutoff = intended_cutoff
    while cutoff > 0:
        # Check if cutoff is inside a tool exchange
        if is_assistant_tool_use(messages[cutoff - 1]) and not has_matching_result(messages[cutoff:]):
            cutoff -= 1
            continue
        if is_user_tool_result(messages[cutoff]) and not has_matching_use(messages[:cutoff]):
            cutoff -= 1
            continue
        break
    return cutoff
```

Lui den vi tri an toan.

---

## 6. Sanitize respect rule

```python
def sanitize(messages):
    tool_use_ids = collect_tool_use_ids(messages)
    tool_result_ids = collect_tool_result_ids(messages)

    orphan_uses = tool_use_ids - tool_result_ids

    # Strip trailing orphan tool_use
    while messages and contains_orphan_use(messages[-1], orphan_uses):
        messages.pop()

    # Result orphan (rare, mid-conversation) -> drop result block
    for msg in messages:
        if has_tool_result(msg):
            msg.content = [b for b in msg.content if not is_orphan_result(b, tool_use_ids)]

    return messages
```

---

## 7. Edge case: parallel tool calls

Assistant emit nhieu tool_use 1 luc:

```
assistant: [text, tool_use(a), tool_use(b), tool_use(c)]
user: [tool_result(a), tool_result(b), tool_result(c)]
```

All 3 must pair in immediately next user message. Cannot delay 1 to later message.

Loop execute parallel, collect, batch in 1 user message.

---

## 8. Edge case: tool error

Tool error -> still tool_result block (just with is_error=True):

```
assistant: [tool_use(a)]
user: [tool_result(a, content="error: ...", is_error=true)]
```

KHONG drop or skip. Always emit pair.

---

## 9. Edge case: tool timeout

Tool timeout -> emit synthetic tool_result:

```
user: [tool_result(a, content="Tool timeout after 30s", is_error=true)]
```

Khong leave orphan.

---

## 10. Tests cho compactor / sanitizer

Snapshot tests with edge cases:

```python
@pytest.mark.parametrize("history", [
    history_with_trailing_orphan_use,
    history_with_mid_orphan_result,
    history_with_parallel_tools,
    history_with_error_results,
])
def test_sanitize_preserves_invariant(history):
    sanitized = sanitize(history)
    assert all_pair_valid(sanitized)
```

---

## 11. Why both compactor AND sanitizer?

- Compactor: deterministic, when shrinking
- Sanitizer: defensive, on every API call

Compactor produces valid history (rule applied). Sanitizer cleans up any anomaly that slipped through (race, bug).

Double layer = robust.

---

## 12. OH va OC consistent

Both apply rule. Implementation differs (OH `sanitize_conversation_messages`; OC compaction boundary mover).

Behavior identical: never send orphan to API.

---

## 13. Pattern phai theo

### PATTERN -- Treat rule as inviolable

Khong workaround. Khong "API se accept neu friendly".

### PATTERN -- Test edge cases

Parallel tools, errors, timeouts -- coverage matter.

### PATTERN -- Log when trim

Diagnose history corruption / loop bugs.

---

## 14. Anti-pattern

> WARNING -- Drop tool_use without result:
>
> "Just remove the tool_use" -> model see fewer tool_use in history -> learn fewer to use.

Actually correct **at the boundary** (compaction trim), but problematic mid-history.

> WARNING -- Synthesize tool_result without execution:
>
> Compactor add fake tool_result to satisfy pair -> model think tool ran. Confuse.

> WARNING -- Skip sanitize "to save 1ms":
>
> 1ms vs 400 error retry $$$. Always sanitize.

---

## 15. Related

- [openclaw-compaction-rules](./openclaw-compaction-rules.md)
- [openharness-auto-compaction](./openharness-auto-compaction.md)
- [openharness-sanitize-history](./openharness-sanitize-history.md)
- [chapter 4 error-and-validation](../04-tool-management/error-and-validation.md)
- [chapter 3 concept-the-loop](../03-agent-loop/concept-the-loop.md)

---

## Source pins

- `oc/docs/concepts/compaction.md:17-20` -- explicit rule
- `oh/src/openharness/engine/query.py` -- sanitize impl
- Anthropic API docs -- tool use validation
