# OpenClaw -- Model Failover

> **TL;DR**
>
> Model failover = chain `[primary, fallback1, fallback2]` cua model/provider. Khi primary fail (rate limit, 5xx, timeout), runtime auto try fallback. Khac voi retry (same provider): failover = **different provider hoac model**. Triggers: classifiable errors. Pattern: fail fast on primary, escalate to fallback voi backoff. Critical cho production reliability -- 1 provider outage khong = entire system down.

---

## 1. Cau truc chain

`oc/docs/concepts/model-failover.md`:

```yaml
agent:
    modelChain:
        primary:
            runtime: anthropic
            authProfile: prod-anthropic
            model: claude-3-5-sonnet

        fallback:
            - runtime: bedrock
              authProfile: prod-bedrock
              model: anthropic.claude-3-5-sonnet-20241022-v2:0
              when: ["rate_limit", "timeout"]

            - runtime: openai
              authProfile: prod-openai
              model: gpt-4-turbo
              when: ["server_error", "rate_limit"]

        budget:
            maxFailoverAttempts: 3
            backoffMs: 1000
```

3 level chain. Each fallback specify which errors trigger it.

---

## 2. Triggerable errors

| Error | Default trigger | Reason |
|-------|-----------------|--------|
| Rate limit (429) | YES | Provider quota |
| Timeout | YES | Network |
| Server error (5xx) | YES | Provider outage |
| Auth error (401, 403) | NO (fix config) | User error |
| Validation (400) | NO | Bad input |
| Content filter | Optional | Content too sensitive |
| Context too long | NO (use compact instead) | Self-fix |

`when:` field config trigger list.

---

## 3. Failover flow

```
1. Try primary.stream(input)
2. Catch error e
3. Classify e -> kind ("rate_limit", "timeout", ...)
4. For each fallback:
     if fallback.when matches kind:
         try fallback.stream(input)
         if ok: return
5. All fallback fail -> raise
```

---

## 4. Same-provider retry vs failover

| Same-provider retry | Failover |
|---------------------|----------|
| Same model, same key | Different model OR different key |
| Backoff (1s, 2s, 4s) | Move on faster |
| For transient (429, 5xx) | For persistent or provider-wide outage |
| Per Anthropic SDK default | Configured chain |

Recommended: 3 retry primary -> failover. Don't skip retry; don't infinite retry.

---

## 5. Cost / quality trade-off

Fallback model might be:

- **Different model, same family**: Claude on Anthropic -> Claude on Bedrock (same quality, different infra)
- **Different model, same provider**: Sonnet -> Haiku (lower cost, lower quality)
- **Different model, different provider**: Claude -> GPT-4 (different vendor lock-in)

Decide based on:
- Outage scenarios (need provider diversity?)
- Cost budget (cheaper fallback OK?)
- Quality SLA (can degrade gracefully?)

---

## 6. State on failover

Conversation history same -> next provider sees same context.

Quirks:
- Tool spec format differ (Anthropic vs OpenAI) -> runtime convert
- Cache marker (Anthropic) lost on OpenAI -> cache miss expected on failover
- Token count differ (different tokenizer)

---

## 7. Observability

Log:

```
[req-123] primary=anthropic:claude-3-5-sonnet FAIL rate_limit
[req-123] fallback=bedrock:claude-3-5-sonnet OK 1.2s
```

Metric:
- Failover rate (% requests hit fallback)
- Per-fallback success rate
- Per-fallback latency

Alert when failover spike (provider issue).

---

## 8. Budget

```yaml
budget:
    maxFailoverAttempts: 3
    backoffMs: 1000
    timeoutPerAttemptMs: 30000
```

Prevent infinite chain. Total wait bounded.

---

## 9. Failover impact on cache

Anthropic primary fail -> Bedrock fallback (also Anthropic, but different infra) -> Anthropic cache no help on Bedrock.

Cache hit only on **same provider + same key + same prompt prefix**.

Failover = expected cache miss. Acceptable for reliability gain.

---

## 10. Tools state on failover

Tool already called primary -> result already in history -> fallback sees result. No re-execution.

In-flight tool when primary fail (mid-stream):

- Discard partial -> retry whole turn with fallback
- Don't try to "resume" -- streaming state ambiguous

---

## 11. Test failover

```typescript
// Inject fault into primary
mockPrimary.injectError(new RateLimitError());

// Expect fallback used
const result = await agent.run(input);
expect(mockFallback.callCount).toBe(1);
expect(result.ok).toBe(true);
```

Test each fallback path. Don't trust untested.

---

## 12. So sanh OH

OH no built-in chain. User can wrap:

```python
async def stream_with_failover(messages):
    try:
        return await primary_client.messages.create(...)
    except RateLimitError:
        return await fallback_client.messages.create(...)
```

Manual. OC handles structured.

---

## 13. Pattern phai theo

### PATTERN -- Chain primary + 1-2 fallback

Don't overspecify (5 fallback = complex test surface).

### PATTERN -- Different provider in fallback

Diversify. Anthropic outage -> Bedrock (still Anthropic infra) OR OpenAI (different vendor).

### PATTERN -- Backoff between attempts

Avoid thundering herd.

---

## 14. Anti-pattern

> WARNING -- No retry, immediate failover:
>
> 429 transient -> fail primary, hit fallback -> fallback quota consumed even when primary recoverable.

> WARNING -- Infinite chain:
>
> 10 fallbacks. Test combinations exponential. Bound budget.

> WARNING -- Failover on 400:
>
> Bad input. Fallback won't fix. Fail fast, log, return.

> WARNING -- Different tokenizer impact ignored:
>
> Token count differs -> compaction threshold inconsistent. Re-compute per provider.

---

## 15. Related

- [openclaw-runtime-architecture](./openclaw-runtime-architecture.md)
- [openclaw-auth-profiles](./openclaw-auth-profiles.md)
- [openclaw-provider-plugin](./openclaw-provider-plugin.md)
- [chapter 3 openclaw-timeouts](../03-agent-loop/openclaw-timeouts.md)
- [chapter 10 audit-and-observability](../10-governance-hooks/audit-and-observability.md)

---

## Source pins

- `oc/docs/concepts/model-failover.md`
- `oc/docs/concepts/agent-runtimes.md`
