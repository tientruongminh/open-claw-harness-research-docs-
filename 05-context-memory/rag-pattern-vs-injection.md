# RAG Pattern vs Bootstrap Injection

> **TL;DR**
>
> 2 cach lay knowledge vao context: (1) **Injection** -- ghep san vao system prompt moi turn (`MEMORY.md`); (2) **RAG** -- model search ra qua tool (`memory_search`). Tradeoff: injection = guaranteed seen + ton token; RAG = on-demand + may miss. Lay theo nguyen tac **80/20**: critical luon-can-biet vao injection (~5K char), niche/large/specific vao RAG. Hai pattern combine, khong replace.

---

## 1. Hai pattern

| | Injection | RAG |
|-|-----------|-----|
| Mechanism | File contents -> system prompt | Tool returns search result |
| Token cost | Every turn (cap by file size) | Only when tool called |
| Guaranteed seen | YES | NO (depends on model) |
| Volume limit | ~5-10K char (system prompt budget) | Effectively unlimited (per call ~5K) |
| Latency | 0 (already in prompt) | Tool call latency (~50-500ms) |
| Use case | Always-needed (name, prefs) | Sometimes-needed (past notes) |

---

## 2. When to inject

Inject if:

- Data dung **moi turn** (vd: user name, language)
- Data **small** (< 5K char)
- Data **stable** (rarely changes mid-session)
- Data critical for **personalization** (agent tone)

Examples:

- User profile (`MEMORY.md` section "User")
- Active project info
- Core preferences
- Active TODO

---

## 3. When to RAG

RAG if:

- Data **maybe-needed** (depend on query)
- Data **large** (1000s of notes)
- Data **specific** (per-topic)
- Cost saving matter

Examples:

- Past meeting notes
- Code snippets index
- Library documentation
- Issue history

---

## 4. Combination

Both used together:

```
System prompt:
  base
  MEMORY.md (5K)         <- injection (always)
  Tool specs

History:
  ...
  user: "search for auth refactor notes"
  assistant: memory_search(query="auth refactor")   <- RAG
  user: [tool_result: 3 matches]
  assistant: <use info>
```

Combination: small slot for "always", large slot for "on-demand".

---

## 5. Decision matrix

| Data property | Inject | RAG |
|---------------|--------|-----|
| Used every turn | YES | -- |
| Used 1/10 turn | -- | YES |
| Used 1/100 turn | -- | YES |
| Size < 1K | YES | OK either |
| Size 5K-50K | -- | YES |
| Size > 50K | -- | YES (chunked) |
| Stable | YES | OK either |
| Frequently changes | RAG (cache bust!) | OK |

---

## 6. Cost analysis

Assume:

- Session = 50 turns
- Input price: $3 / 1M tokens
- 1K chars ~= 250 tokens

### Injection 5K char:

- Per turn: 1250 token
- Per session: 1250 * 50 = 62,500 token = $0.19

### RAG (called 5/50 turns):

- Per call: 1250 token result + 100 token query = 1350 token
- Per session: 1350 * 5 = 6,750 token = $0.02

If `data used every turn`: injection cheaper (vs RAG every turn 1350 token).
If `data used 1/10 turn`: RAG significantly cheaper.

---

## 7. Hybrid -- selective inject

OC pattern: bootstrap section-level:

```yaml
bootstrap:
    - MEMORY.md:section=User           # only User section
    - MEMORY.md:section=ActiveTodos    # only TODOs
    # rest of MEMORY.md off
```

Injects subset always, search retrieves rest.

---

## 8. RAG quality matter

If RAG return irrelevant chunks -> model misled or doesn't use.

Improvements:

- **Keyword + semantic** (hybrid)
- **Recency boost** (recent notes win ties)
- **MMR diversity** (avoid 5 results all same)
- **Re-rank** (LLM cross-encoder rank top-K)

OH/OC default keyword-only. Plugin upgrade for production.

---

## 9. Cache impact

Injection: cache invalidate on file change. RAG: tool result o end -- khong bust cache.

So RAG = cache-friendly. Injection = cache loss whenever MEMORY.md edited.

Pattern: minimize edit MEMORY.md mid-session. Batch updates.

---

## 10. Pattern phai theo

### PATTERN -- Inject 5K, RAG rest

Default. Cap injection, fill RAG.

### PATTERN -- RAG tool description hint

```python
description = "Search past notes. Use when user references previous sessions or asks 'when did we discuss X'."
```

Model know when to call.

### PATTERN -- Test recall

Periodically: ask question where answer is in slug note. Verify model RAG and answer.

---

## 11. Anti-pattern

> WARNING -- Inject everything "to be safe":
>
> 50K injection = $$$ + cache mat. Pareto-prune.

> WARNING -- RAG everything:
>
> Latency every turn for thing user expects immediate response (name). UX bad.

> WARNING -- RAG with bad indexing:
>
> Keyword only on huge corpus -> miss. Embedding ok-ish.

---

## 12. OC specifics

OC tach lop ro:

- MEMORY.md = injection
- daily notes = RAG
- DREAMS.md = RAG (or selective inject)
- semantic index = RAG (plugin)

Each lop has its place.

OH similar but less granular:

- MEMORY.md = injection
- memory/<slug>.md = RAG

---

## 13. Related

- [bootstrap-injection-pattern](./bootstrap-injection-pattern.md)
- [openclaw-memory-md-vs-daily](./openclaw-memory-md-vs-daily.md)
- [openharness-memory-slug-notes](./openharness-memory-slug-notes.md)
- [openclaw-memory-plugin-slots](./openclaw-memory-plugin-slots.md)
- [chapter 4 tool-search-meta-tool](../04-tool-management/tool-search-meta-tool.md) -- similar pattern

---

## Source pins

- `oc/docs/concepts/memory.md` -- layer design
- `oh/src/openharness/memory/` -- search impl
