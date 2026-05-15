# OpenHarness -- `_bounded_completion_tokens`

> **TL;DR**
>
> `_bounded_completion_tokens(max_tokens, context_window)` cap output token cua model conservatively. Tinh: lay min(`max_tokens`, 25% `context_window`, hard cap 8000). Tranh model run-on, tranh prompt + output > context window. `_extract_completion_token_limit` parse loi message tu provider de tinh dung cap. Pattern critical chong tinh cost spike va loop overflow.

---

## 1. Source

`oh/src/openharness/engine/query.py`:

```python
DEFAULT_MAX_OUTPUT = 8000

def _bounded_completion_tokens(
    max_tokens: int | None,
    context_window_tokens: int | None = None,
) -> int:
    if max_tokens is None:
        return DEFAULT_MAX_OUTPUT

    if context_window_tokens:
        safe_quarter = context_window_tokens // 4
        return min(max_tokens, safe_quarter, DEFAULT_MAX_OUTPUT)

    return min(max_tokens, DEFAULT_MAX_OUTPUT)
```

3 cap stacked:
- User-specified `max_tokens`
- 25% of context window (reserve 75% for prompt)
- Hard cap 8000

---

## 2. Why cap?

| Concern | Detail |
|---------|--------|
| Cost spike | Model output 4K vs 8K = double output cost |
| Context overflow | Prompt 150K + output 60K = 210K > 200K window |
| Run-on | Model loop emit text indefinitely |
| Latency | Long output = long wait |

Cap = safety net.

---

## 3. The 25% rule

Anthropic Sonnet has 200K context window:

- Prompt: up to 150K (75%)
- Output: up to 50K (25%) -- but `DEFAULT_MAX_OUTPUT` 8K caps lower

Why 25%?
- Typical session: ~50K prompt history, plenty of room
- Long session: prompt grow, output room grow only inverse
- Conservative -- avoid overshoot

---

## 4. Default 8000

Anthropic Sonnet max output is technically higher (Opus 4K, Sonnet 8K). 8000 = safe default.

Override per call if need more (e.g., generating long doc):

```python
await engine.submit_message("write 10K essay", max_tokens=20000)
```

---

## 5. `_extract_completion_token_limit`

```python
def _extract_completion_token_limit(exc: Exception) -> int | None:
    msg = str(exc)
    match = re.search(r"(?:max|maximum).*?(\d{4,7})\s*tokens?", msg, re.I)
    if match:
        return int(match.group(1))
    match = re.search(r"context.*?length.*?(\d{4,7})", msg, re.I)
    if match:
        return int(match.group(1))
    return None
```

Provider error often include actual limit:

```
"Your prompt is 250000 tokens. Max is 200000 tokens."
```

Parse 200000 -> use as `context_window_tokens` for retry.

---

## 6. Self-healing cycle

```
Attempt 1:
  call api with max_tokens=8000, prompt=200K
  -> error "max 200K tokens, you sent 200K + want 8K output"
  -> 408 error
Attempt 2:
  parse limit = 200K
  compact history
  retry with max_tokens=8000, prompt=180K
  -> OK
```

OH learns from error, doesn't repeat.

---

## 7. Hard cap rationale

```python
DEFAULT_MAX_OUTPUT = 8000
```

Why 8K? Empirical:
- 8K = typical assistant message ceiling (verbose response)
- More than 8K usually indicate run-away
- Cost: 8K output @ $15/M = $0.12 per call -- bounded

Tunable per project. Anthropic max higher (some 16K, 32K beta). Default conservative.

---

## 8. Per-call override

```python
class QueryContext:
    max_tokens: int  # for this turn

# Caller
context = QueryContext(max_tokens=4000)  # smaller for simple task
context = QueryContext(max_tokens=16000)  # larger for long output
```

Default 8000 covers most. Adjust for specific scenarios.

---

## 9. Stream interaction

`max_tokens` cap output. If output truncated, response has `stop_reason: "max_tokens"`.

Engine detect, can:
- Inform user "response truncated"
- Continue generation in next turn ("continue" prompt)
- Increase max_tokens and retry

---

## 10. Cost calculation

```
Sonnet pricing:
  input: $3 / 1M
  output: $15 / 1M  (5x input!)
  cache_read: $0.30 / 1M
```

Output expensive. Cap aggressive saves money.

50 turn @ 8K output:
- 50 * 8000 = 400K token = $6
- vs 50 * 4000 = 200K token = $3

Halving cap halves output cost.

---

## 11. Pattern phai theo

### PATTERN -- Always set max_tokens

Never call API without it.

### PATTERN -- 25% context window rule

Reserve 75% for prompt.

### PATTERN -- Parse error for limit

Reactive self-tune.

### PATTERN -- Per-call override

Default conservative. Override when need.

---

## 12. Anti-pattern

> WARNING -- No max_tokens:
>
> Default may be 4K, 8K, or model max. Inconsistent. Cost surprise.

> WARNING -- Set to context window max:
>
> `max_tokens=200000` -> output overflow prompt. API reject or partial.

> WARNING -- Trust user cap blindly:
>
> User sets max_tokens=100K, prompt 100K, context 200K -> at limit. Bound.

---

## 13. Related

- [openharness-api-client](./openharness-api-client.md)
- [openharness-auto-compaction](../05-context-memory/openharness-auto-compaction.md)
- [token-budget-discipline](./token-budget-discipline.md)
- [chapter 3 openharness-run-query-internals](../03-agent-loop/openharness-run-query-internals.md)

---

## Source pins

- `oh/src/openharness/engine/query.py` -- _bounded_completion_tokens, _extract_completion_token_limit
