# ADR-013 -- Configurable Failover Chain

## Status

Accepted (OC). Out-of-scope for OH.

## Context

LLM provider can fail:

- Rate limit (429)
- Server error (5xx)
- Region outage
- Timeout

Without failover: user sees error, must retry. Bad UX.

## Decision

**Configure ordered list of fallback (model, profile) tuples. On failure of primary, automatic switch.**

```yaml
agents:
    bot:
        primary:
            model: claude-3-5-sonnet
            authProfile: prod-anthropic
        failover:
            - model: gpt-4o
              authProfile: prod-openai
            - model: claude-3-5-haiku
              authProfile: backup-anthropic
```

Runtime catches classified errors -> tries next entry.

## Consequences

### Positive

- User sees seamless response despite outage
- Geographic / vendor resilience
- Bound time-to-recover ~seconds

### Negative

- Different model = possibly different response style
- Cost differs (haiku cheaper, gpt-4o pricier)
- Failover state visible in audit (log which model used)
- Some error types not retryable (e.g., 400 bad request)

### Error classification

Retryable:
- 429 rate limit
- 500-599 server error
- Network timeout
- Connection refused

NOT retryable:
- 400 bad request (model + input issue)
- 401 unauthorized (auth issue)
- 403 forbidden
- 422 validation

Map error -> "should failover?" decision.

## Backoff

Between attempts:

```
attempt 1: primary
attempt 2: fallback 0, no wait
attempt 3: fallback 1, 1s wait
attempt 4: fallback 0 again, 2s wait
```

Exponential backoff for repeated failure.

## Audit

Log each failover decision:

```jsonl
{"ts": ..., "tenant": "acme", "primary": "claude-3-5-sonnet", "used": "gpt-4o", "reason": "rate_limit", "attempt": 1}
```

Monitor to detect persistent issues.

## Alternatives considered

- **No failover, return error**: bad UX. Rejected.
- **Hardcoded failover (no config)**: inflexible. Rejected.
- **Failover at gateway level (proxy)**: less context-aware. Mixed.

## When this hurts

- Quality-sensitive tenant: failover to haiku unacceptable. Configure no failover or only same-tier.
- Cost-sensitive: failover to gpt-4o expensive. Limit retry budget.

## Source pins

- `oc/src/runtime/failover.ts`
- See [chapter 7 openclaw-model-failover](../07-models-providers/openclaw-model-failover.md)
