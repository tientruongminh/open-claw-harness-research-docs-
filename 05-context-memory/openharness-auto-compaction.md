# OpenHarness -- Reactive Auto-Compaction

> **TL;DR**
>
> Khac voi OC (threshold proactive), OH compact **reactive**: bat khi API tra error pattern matching "prompt too long". `_is_prompt_too_long_error` check 15 patterns tu nhieu provider. Khi match -> compact -> retry. `_extract_completion_token_limit` parse error message lay context size. `_bounded_completion_tokens` cap max_tokens an toan. Pattern nay = lazy + self-healing -- khong tinh truoc, fix khi gap.

---

## 1. Reactive vs proactive

| | Proactive (OC) | Reactive (OH) |
|-|---------------|---------------|
| Trigger | Token/message threshold | API error |
| Predict | Yes (estimate) | No |
| Cost | Compact maybe khong can | Compact khi can |
| Risk | Over-compact | Trigger sau lan loi (1 turn delayed) |
| Implementation | Cron logic in loop | Try/except retry |

OH choose reactive: simpler, no estimate machinery.

---

## 2. Error patterns

`_is_prompt_too_long_error` (`oh/src/openharness/engine/query.py`):

```python
_TOO_LONG_PATTERNS = [
    "prompt is too long",
    "context_length_exceeded",
    "max context length",
    "input is too long",
    "tokens exceed model maximum",
    "exceeds the maximum",
    "request too large",
    "context window",
    "input length",
    "messages array too large",
    # ~ 15 patterns total
]

def _is_prompt_too_long_error(exc):
    msg = str(exc).lower()
    return any(p in msg for p in _TOO_LONG_PATTERNS)
```

Cover Anthropic, OpenAI, Mistral, Google, Cohere variants.

---

## 3. Retry flow

```python
async def call_with_compact_retry(context, messages):
    for attempt in range(MAX_COMPACT_ATTEMPTS):
        try:
            return await api.create(messages=messages, ...)
        except Exception as e:
            if not _is_prompt_too_long_error(e):
                raise

            if attempt == MAX_COMPACT_ATTEMPTS - 1:
                raise CompactExhausted()

            messages = compact(messages, target_size=...)
    raise
```

Max 3 attempt, each compact aggressive hon.

---

## 4. Extract token limit

`_extract_completion_token_limit`:

```python
def _extract_completion_token_limit(exc):
    msg = str(exc)
    match = re.search(r"max (?:tokens|completion).*?(\d+)", msg, re.I)
    if match:
        return int(match.group(1))
    return None
```

Loi message thuong include "max 200000 tokens" -> parse -> compact target size.

---

## 5. Bounded completion tokens

`_bounded_completion_tokens`:

```python
def _bounded_completion_tokens(max_tokens, context_window=None):
    DEFAULT_CAP = 8000
    if max_tokens is None:
        return DEFAULT_CAP

    if context_window:
        safe = context_window // 4  # reserve 75% for prompt
        return min(max_tokens, safe, DEFAULT_CAP)

    return min(max_tokens, DEFAULT_CAP)
```

Cap output tokens conservatively. Avoid model write 100K when prompt 150K -> overshoot.

---

## 6. Compact strategy

```python
def compact(messages, target_size):
    if len(messages) <= 2:
        return messages  # cant compact further

    # Step 1: identify oldest non-recent half
    cutoff = len(messages) // 2

    # Step 2: respect paired invariant
    cutoff = adjust_to_pair_boundary(messages, cutoff)

    # Step 3: summarize via LLM
    summary = summarize(messages[:cutoff])

    # Step 4: replace old with summary message
    return [SummaryMessage(summary)] + messages[cutoff:]
```

Summary message la role="user" voi text "Previous conversation summary: ...". Model treat as context.

---

## 7. So sanh chi tiet OC

| | OH | OC |
|-|----|----|
| Detection | Error pattern match | Token estimate |
| Trigger timing | Sau loi (1 turn loss) | Truoc loi |
| Cooldown | KHONG (rare retry) | YES (60s) |
| Identifier policy | KHONG builtin | YES (keep/abstract/strip) |
| User-driven | KHONG | YES (`/compact`) |
| File persist | replace in _messages | append summary to JSONL |
| Test difficulty | Easier (mock 1 error) | Hard (mock token count) |

---

## 8. Trade-off

**Pros reactive (OH)**:
- Simple code
- No over-compact (only when needed)
- Adapt to provider quirk (each provider has own limit)

**Cons reactive**:
- 1 turn loss (the failing call)
- Token cost spike (full prompt sent then re-compact)
- User sees latency

OC pre-compact avoid the lost turn but at the cost of complexity.

---

## 9. Failure modes

| Failure | Handling |
|---------|----------|
| Error not matched by pattern | Re-throw, no compact |
| Compact 3x still too long | Raise `CompactExhausted`, halt loop |
| Summarizer LLM also too long | Catch in summarizer recursively (rare) |
| Paired invariant break | Adjust boundary, retry |

---

## 10. Pattern phai theo

### PATTERN -- Conservative bound

`_bounded_completion_tokens` default 8K. Khong over-aggressive.

### PATTERN -- Pattern list extensible

When new provider join (vd Mistral), add error pattern.

### PATTERN -- Log compact event

```python
logger.warning("Auto-compact triggered: prompt size %d", current_size)
```

Forensic.

---

## 11. Anti-pattern

> WARNING -- Catch all Exception:
>
> ```python
> except Exception:
>     compact()  # cant work, may not be size issue
> ```
>
> Pattern match specifically.

> WARNING -- Compact too aggressively:
>
> Half history -> next call still too long -> compact again -> mat 75% context. Boundary smarter.

> WARNING -- Skip retry, give up first attempt:
>
> Compact may need 2-3 iterations. Don't give up immediately.

---

## 12. Related

- [openclaw-auto-compaction-triggers](./openclaw-auto-compaction-triggers.md) -- OC proactive
- [compaction-pair-rule](./compaction-pair-rule.md) -- shared invariant
- [openharness-sanitize-history](./openharness-sanitize-history.md) -- pair fixer
- [chapter 3 openharness-run-query-internals](../03-agent-loop/openharness-run-query-internals.md) -- in-loop

---

## Source pins

- `oh/src/openharness/engine/query.py` -- `_is_prompt_too_long_error`, `_extract_completion_token_limit`, `_bounded_completion_tokens`
