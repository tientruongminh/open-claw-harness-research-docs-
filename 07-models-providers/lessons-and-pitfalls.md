# Models & Providers -- Lessons & Pitfalls

> **TL;DR**
>
> 9 lesson + 7 pitfall ve thiet ke model/provider layer. Tom luoc: tach Model/Provider/Runtime/Auth khai niem rieng; abstraction nhin xuyen provider voi capabilities flag; failover chain cho reliability; cap token at multiple levels; track cost per-profile; mock client for test; alias for version maintenance.

---

## 1. 9 Lessons

### Lesson 1 -- Tach 4 khai niem

Model, Provider, Runtime, Auth profile. Khong conflate.

### Lesson 2 -- Runtime interface

Abstract layer. Loop dont know provider.

### Lesson 3 -- Inject api_client / runtime

Dependency injection. Mock for test.

### Lesson 4 -- Capabilities advertise

Each runtime declares what it supports. Loop check flag.

### Lesson 5 -- Failover chain across provider

Diversify. Anthropic outage != Bedrock outage.

### Lesson 6 -- Auth profile for multi-tenant

Per-user key isolation.

### Lesson 7 -- Cap output tokens always

Cost bound + run-on prevention.

### Lesson 8 -- Track cost per profile per agent

Granular billing.

### Lesson 9 -- Model alias for maintenance

Insulate code from version bump.

---

## 2. 7 Pitfalls

### Pitfall 1 -- Couple loop to SDK

`isinstance(client, AsyncAnthropic)` -- abstraction leak.

### Pitfall 2 -- No max_tokens

Cost spike on run-on.

### Pitfall 3 -- Hard-code provider model

Refactor pain on version bump.

### Pitfall 4 -- Single key for all users

Rate limit shared. 1 user attack = all blocked.

### Pitfall 5 -- Retry without backoff

Thundering herd. Provider 429 -> burst retry -> permanent 429.

### Pitfall 6 -- Failover on validation error

400 = bad input. Fallback wont fix. Waste retry.

### Pitfall 7 -- Stale pricing

Wrong cost calculation. Update on release.

---

## 3. Self-audit checklist

Before merge model integration:

- [ ] Engine accept client/runtime as param (DI)
- [ ] max_tokens set (default 8000)
- [ ] Output cap = min(max_tokens, ctx_window/4, hard cap)
- [ ] Error classify (rate_limit, timeout, auth, server, validation)
- [ ] Retry only retryable errors
- [ ] Backoff exponential
- [ ] Cost tracked per call
- [ ] Token estimate (for compaction)
- [ ] Streaming events normalized (if multi-provider)
- [ ] Mock client test work

---

## 4. PR review questions

1. Hard-code model? Why?
2. Cost impact of this change?
3. Affect cache hit?
4. Test with mock?
5. Failover scenario covered?
6. Per-user key path handle?
7. New error type classified?
8. Pricing update?

---

## 5. Mental model

```
Loop / Engine
    |
    | (interface)
    v
Runtime
    |
    | (encapsulates)
    v
[Provider SDK + Auth + Tokenizer + Pricing]

Failover chain selects Runtime+Auth combo
Loop adapts via capabilities
Cost / Token tracker aggregate
```

Separation = composable.

---

## 6. Buildable MVP

For tu build provider layer:

1. `Runtime` ABC: `stream`, `capabilities`, `estimate_tokens`
2. `AnthropicRuntime` impl
3. `CostTracker` track usage
4. `_bounded_completion_tokens` cap output
5. Error classifier (15 patterns)
6. Retry with exponential backoff
7. Inject into Engine via constructor

~600 LOC. Add OpenAI / Bedrock later as new Runtime subclass.

---

## 7. Common debug

| Symptom | Cause | Fix |
|---------|-------|-----|
| Cost spike | max_tokens unset | Set 8K default |
| Slow first turn | Cache write penalty | Expected, faster after |
| Inconsistent token count | Different tokenizer | Use provider's |
| Failover overshooting cost | Per-attempt cost not bounded | Add cumulative budget |
| Multi-tenant quota shared | Single auth profile | Per-user profile |
| Tool spec mismatch | Direct SDK use | Runtime normalize |

---

## 8. Related

- All notes in 07-models-providers/
- [chapter 4 schema-as-contract](../04-tool-management/schema-as-contract.md) -- tool spec
- [chapter 5 openharness-auto-compaction](../05-context-memory/openharness-auto-compaction.md) -- token error
- [chapter 11 minimal-harness](../11-rebuild-blueprint/minimal-harness-300-loc.md)

---

## Source pins

- All sub-notes
