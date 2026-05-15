# Token Budget Discipline

> **TL;DR**
>
> Token budget = quota cua mot turn / session. Discipline: cap output (`max_tokens`), cap input (compaction), reserve buffer (75% prompt, 25% output), monitor metric (input/output/cache_read tokens), abort when exceed safety threshold (vd 90% context window). Khong discipline = run-away cost va overflow context. Pattern small but big lever cho production cost control.

---

## 1. Components

| | Cap | Why |
|-|-----|-----|
| Output max_tokens | 8K default | Prevent run-on |
| Input compaction | 80% threshold | Avoid overflow |
| Reserve buffer | 25% | Avoid overshoot |
| Session token budget | configurable | Hard limit per session |
| Daily user budget | configurable | Multi-tenant fairness |
| Monthly org budget | configurable | Billing cap |

---

## 2. Per-call budget

```python
class TurnBudget:
    max_output_tokens: int = 8000
    max_input_tokens: int = 150_000  # 75% of 200K window
    max_total_cost_usd: float = 0.50  # per turn cost cap

def check_budget_pre_call(budget, prompt_size):
    if prompt_size > budget.max_input_tokens:
        raise PromptTooLarge()

def check_budget_post_call(budget, usage):
    cost = calculate_cost(usage)
    if cost > budget.max_total_cost_usd:
        raise TurnTooExpensive()
```

---

## 3. Per-session budget

```python
class SessionBudget:
    max_turns: int = 50
    max_total_input_tokens: int = 1_000_000
    max_total_output_tokens: int = 100_000
    max_total_cost_usd: float = 5.0

def check_session(session, budget):
    if session.turn_count >= budget.max_turns:
        raise SessionMaxTurnsExceeded()
    if session.total_cost > budget.max_total_cost_usd:
        raise SessionCostExceeded()
```

---

## 4. Per-user / per-org budget

```python
class UserBudget:
    daily_limit_usd: float = 10.0
    monthly_limit_usd: float = 100.0
    current_daily_spent: float
    current_monthly_spent: float

def can_user_call(user_budget, estimated_cost):
    return (
        user_budget.current_daily_spent + estimated_cost <= user_budget.daily_limit_usd
        and user_budget.current_monthly_spent + estimated_cost <= user_budget.monthly_limit_usd
    )
```

---

## 5. Reserve buffer

For 200K context window:

```
+--------------------------+ 200K
| Buffer (25%)             |  <- always free
+--------------------------+ 150K
| Output reserve           |
+--------------------------+ 142K
| Compaction threshold     |
+--------------------------+ 130K
| History + tools + prompt |
+--------------------------+ 0
```

Compaction trigger at 130K, output cap at 8K, leaves 50K+ free buffer.

---

## 6. Metric tracking

```python
@dataclass
class TokenMetrics:
    session_id: str
    turn_count: int
    cumulative_input_tokens: int
    cumulative_output_tokens: int
    cumulative_cache_read: int
    cumulative_cache_creation: int
    cumulative_cost_usd: float

def update_metrics(metrics, usage, pricing):
    metrics.cumulative_input_tokens += usage.input_tokens
    metrics.cumulative_output_tokens += usage.output_tokens
    metrics.cumulative_cache_read += usage.cache_read_input_tokens or 0
    metrics.cumulative_cache_creation += usage.cache_creation_input_tokens or 0
    metrics.cumulative_cost_usd += calculate_cost(usage, pricing)
```

Log / dashboard / alert.

---

## 7. Cache hit ratio

```python
def cache_hit_ratio(metrics):
    total_input = metrics.cumulative_input_tokens + metrics.cumulative_cache_read
    if total_input == 0:
        return 0
    return metrics.cumulative_cache_read / total_input
```

Target: 70-90% in mature session.

Below 50% = check prompt structure (stable head busted often?).

---

## 8. Alert thresholds

```python
ALERTS = [
    {"metric": "cost_per_session", "threshold": 5.0, "action": "log"},
    {"metric": "cost_per_session", "threshold": 20.0, "action": "abort"},
    {"metric": "turn_count", "threshold": 100, "action": "abort"},
    {"metric": "cache_hit_ratio", "threshold": 0.3, "action": "log"},  # too low
]
```

Tune by org cost SLO.

---

## 9. Pre-flight check

Before API call:

```python
def preflight_check(messages, budget):
    estimated_input = sum_tokens(messages)

    if estimated_input > budget.max_input_tokens:
        if estimated_input > budget.max_input_tokens + COMPACT_HEADROOM:
            raise InputTooLarge()
        compact(messages, target=budget.max_input_tokens)

    if budget.session_cost > budget.max_session_cost:
        raise SessionBudgetExceeded()
```

Catch early before paying.

---

## 10. Post-call check

```python
def postflight(usage, budget):
    cost = calculate_cost(usage, pricing)
    if cost > budget.turn_cost_cap:
        logger.warning("Turn cost %s exceeds cap %s", cost, budget.turn_cost_cap)
        # Optionally cancel session
```

Detect anomaly. Likely run-away tool calling.

---

## 11. Trade-off: discipline vs flexibility

Strict discipline:
- (+) Cost predictable
- (-) Some legit large request blocked

Loose:
- (+) Flexibility
- (-) Cost spike possible

Compromise: tier budget (free tier strict, paid tier loose).

---

## 12. So sanh OH vs OC

| | OH | OC |
|-|----|----|
| Output cap | `_bounded_completion_tokens` | Yes |
| Compaction | Reactive | Proactive threshold |
| Session budget | Manual | Built-in |
| User budget | Manual | YES (multi-tenant) |
| Cost tracking | `CostTracker` simple | Per-profile + per-agent |

OH single-user simpler. OC multi-tenant production-grade.

---

## 13. Pattern phai theo

### PATTERN -- Cap at multiple levels

Output, input, session, user. Defense in depth.

### PATTERN -- Monitor cache hit

Single biggest cost lever.

### PATTERN -- Pre-flight check

Before API call. Save round-trip.

### PATTERN -- Alert thresholds

Don't wait for monthly bill.

---

## 14. Anti-pattern

> WARNING -- No cap:
>
> 1 buggy agent = $1000 bill overnight.

> WARNING -- Single cap (only max_tokens):
>
> Doesn't bound input. Doesn't bound session.

> WARNING -- Estimate token, no measure:
>
> Estimates off ~10%. Use actual from API response.

---

## 15. Related

- [openharness-completion-token-bounds](./openharness-completion-token-bounds.md)
- [chapter 5 openclaw-auto-compaction-triggers](../05-context-memory/openclaw-auto-compaction-triggers.md)
- [chapter 10 audit-and-observability](../10-governance-hooks/audit-and-observability.md)
- [chapter 12 ADR-budget](../12-design-decisions/adr-budget.md)

---

## Source pins

- `oh/src/openharness/engine/query.py` -- _bounded_completion_tokens
- `oc/docs/concepts/agent-runtimes.md` -- budget section
