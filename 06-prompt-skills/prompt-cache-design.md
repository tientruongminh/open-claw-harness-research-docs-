# Prompt Cache Design Pattern

> **TL;DR**
>
> Anthropic/OpenAI prompt cache giam **input cost 90%** khi prefix giong giua request. Pattern: **structure prompt** voi (1) stable head (cacheable), (2) cache boundary marker, (3) volatile tail (rebuild). Discipline: edit stable rare, batch updates, no time in head. Net: session 50 turn save 50-90% input cost. Day la **first-class concern**, khong la afterthought.

---

## 1. Mechanism

Anthropic `cache_control`:

```json
{
    "messages": [{
        "role": "system",
        "content": [
            {"type": "text", "text": "...stable...", "cache_control": {"type": "ephemeral"}},
            {"type": "text", "text": "...volatile..."}
        ]
    }]
}
```

Cache stored ~5 minutes (ephemeral). Next request within window with same stable prefix = cache hit.

Cache key = full byte content of cached block. Any change -> cache miss.

---

## 2. Cost economics

| Operation | Sonnet 3.5 price |
|-----------|------------------|
| Input no cache | $3 / 1M token |
| Input cached read | $0.30 / 1M token (10%) |
| Input cache write | $3.75 / 1M token (1.25x) |
| Output | $15 / 1M token |

Cache write = small penalty (25%). Cache read = huge save (90%).

Break-even: cache read 2x -> already net positive.

---

## 3. Session 50-turn example

Assume:
- Stable prompt: 10K token
- Volatile per turn: 3K token
- Output per turn: 500 token

### No caching

```
Per turn: 10K + 3K input + 500 output
50 turn: 50 * 13K input = 650K input + 25K output
Cost: 650K * $3/M + 25K * $15/M = $1.95 + $0.375 = $2.33
```

### With caching

```
Turn 1: 10K cache write + 3K input + 500 output
        Cost: 10K * $3.75/M + 3K * $3/M + 500 * $15/M
        = $0.0375 + $0.009 + $0.0075 = $0.054

Turn 2-50: 10K cache read + 3K input + 500 output
           Per turn: 10K * $0.30/M + 3K * $3/M + 500 * $15/M
           = $0.003 + $0.009 + $0.0075 = $0.0195
           49 * $0.0195 = $0.956

Total: $0.054 + $0.956 = $1.01
```

**Save 57%** ($2.33 -> $1.01).

Bigger stable prompt -> bigger saving.

---

## 4. Structure prompt for cache

```
SYSTEM PROMPT structure:

[Cacheable stable section]                    <- "ephemeral" cache_control here
- Identity
- Safety / important
- Tool specs (long)
- Workspace bootstrap files
- MEMORY.md (curated)
- Skill list

[Cache boundary]

[Volatile section]                            <- rebuild per turn
- Current date / time (TZ only if cacheable)
- Channel-specific guidance
- Per-turn task focus
- Session-specific state
```

---

## 5. Section stability rules

| Section | Stability | Rationale |
|---------|-----------|-----------|
| Identity | Permanent | Agent definition |
| Tool specs | Per-deploy | Registered at startup |
| MEMORY.md | Slow-change | Edited via tool, batched |
| Bootstrap files | Slow-change | Project-curated |
| Date | Per-day or per-hour | Time |
| Tool result | Per-call | Volatile by design |

Edit "stable" -> bust. Plan accordingly.

---

## 6. Anti-pattern: time in head

```
[stable]
- Identity
- Current time: 2025-01-15T10:23:45Z       <- changes every call
```

= cache miss every call. Big oops.

Fix:
```
[stable]
- Identity
- Timezone: UTC+7    <- changes once a year (or never)
```

Tool `get_current_time` for actual time.

---

## 7. Anti-pattern: per-user data in head

```
[stable]
- Identity
- User: Alice (alice@example.com)
```

Per-user prompt = per-user cache key. No sharing across users.

Fix (multi-tenant): Per-user blocks below boundary:
```
[stable]
- Identity (shared)

[boundary]

[per-user volatile]
- User: Alice
```

Each user has own volatile cache portion (still 50% saving).

---

## 8. Tool change = bust

Add 1 tool mid-session:

- Tool specs in stable head
- Add tool = bytes change = cache miss next turn

Discipline: register all tools at startup.

If feature flag controls tool list -> flag change = bust. Avoid mid-session flag change.

---

## 9. Memory edit = bust

MEMORY.md edit (via `memory_add`) -> stable head changes -> bust.

Trade-off:
- Memory update is valuable (agent remembers)
- Bust is costly (next turn full price)

Pragmatic: bust acceptable for important updates. Skip trivial.

---

## 10. Measure cache hit

API response:

```json
{
    "usage": {
        "input_tokens": 3500,
        "cache_creation_input_tokens": 0,
        "cache_read_input_tokens": 10000,
        "output_tokens": 500
    }
}
```

- `cache_read_input_tokens` high -> good
- `cache_creation_input_tokens` recurring -> bust check what's changing

Dashboard track over time.

---

## 11. OC implementation

OC explicit boundary:

```
<stable>
[cache_control: ephemeral]
</stable>
<volatile>
[no marker]
</volatile>
```

OC code injects marker.

---

## 12. OH implementation

OH does **not** explicit boundary. Prompt small (~3K). Cache benefit limited but not zero (Anthropic still cache).

When OH adds features, will need boundary.

---

## 13. Pattern phai theo

### PATTERN -- Structure with boundary

Stable vs volatile. Mark explicit.

### PATTERN -- Stable curate

Edit with PR review. Document.

### PATTERN -- TZ only in head

Time via tool.

### PATTERN -- Measure cache stats

Track over time.

---

## 14. Anti-pattern

> WARNING -- Random in stable:
>
> Hash, UUID per turn, timestamp -- bust.

> WARNING -- Append-only stable section grow forever:
>
> 50K stable -> cache write cost dominant. Compact / curate.

> WARNING -- Multiple tenants share prompt:
>
> Cache hit = leakage risk. Per-tenant prompt or per-tenant volatile section.

---

## 15. Related

- [openclaw-stable-volatile-boundary](./openclaw-stable-volatile-boundary.md) -- detail OC
- [chapter 4 prompt-cache-impact](../04-tool-management/prompt-cache-impact.md) -- tool angle
- [chapter 5 bootstrap-injection-pattern](../05-context-memory/bootstrap-injection-pattern.md)

---

## Source pins

- Anthropic prompt caching docs
- `oc/docs/concepts/system-prompt.md:71-79`
