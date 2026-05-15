# Context & Memory -- Lessons & Pitfalls

> **TL;DR**
>
> 12 bai hoc + 9 anti-pattern tu thiet ke memory cua OC + OH. Mental model goi gon: 1 source of truth (in-memory `_messages`), JSONL mirror, MEMORY.md cap nho, slug/daily on-demand, compact respect pair invariant, lock for multi-process, inject minimal. Vi pham bat ki -> bug "agent dumb" hoac "loop break".

---

## 1. 12 Lessons

### Lesson 1 -- Context != Memory

Context volatile per turn. Memory persist. Tach.

### Lesson 2 -- 1 source of truth

`_messages` in-memory canonical. JSONL mirror. Other layer = compute or independent.

### Lesson 3 -- Pair invariant inviolable

tool_use + tool_result always paired. Compaction respect. Sanitize check.

### Lesson 4 -- Append-only transcript

Never rewrite. Crash-safe, audit-friendly.

### Lesson 5 -- Bootstrap minimal

5K char total. Token cost moi turn. Prune.

### Lesson 6 -- File-based memory wins

No DB, no daemon. Just markdown files. Lock + atomic for safety.

### Lesson 7 -- Compaction summarize, not truncate

Truncate lose info. Summary preserve.

### Lesson 8 -- Tool-only memory write

Audit trail. Hook surface. Never sneak around tool.

### Lesson 9 -- Identifier policy default keep

User reference files / IDs. Don't strip.

### Lesson 10 -- RAG for niche, inject for critical

80/20 split. Both used together.

### Lesson 11 -- Multi-process lock

Even single-user CLI may have 2 process. Lock from day 1.

### Lesson 12 -- Reactive compact = backup plan

Even with proactive, error pattern catch missed cases.

---

## 2. 9 Pitfalls

### Pitfall 1 -- Truncate to fit

```python
messages = messages[-20:]  # ANTI
```

Lose context, may break pair. Use compaction.

### Pitfall 2 -- Dump everything into MEMORY.md

Bloat -> $$$ + cache loss.

### Pitfall 3 -- Forget pair invariant

API 400 errors. Always validate.

### Pitfall 4 -- Compact every turn

Heavy LLM call. Cooldown.

### Pitfall 5 -- Bootstrap inject log files

System prompt 100K. Skip non-essential.

### Pitfall 6 -- Edit Memory mid-loop

Race condition. Use tool with lock.

### Pitfall 7 -- Mock memory in tests with shared state

Test pollution. Use isolated tmp dir per test.

### Pitfall 8 -- Disable session reset

Session bloat over months. Daily reset (or equivalent).

### Pitfall 9 -- RAG with bad index

Keyword on huge corpus -> miss. Upgrade embedding when scale.

---

## 3. Self-audit checklist

Before merge memory feature:

- [ ] `_messages` source of truth, public API only
- [ ] JSONL append-only, fsync on critical write
- [ ] Pair invariant validate in sanitize/compact
- [ ] Bootstrap files capped (per + total)
- [ ] Memory write only via tool
- [ ] Lock for multi-writer
- [ ] Atomic write for full rewrite
- [ ] Test: load + sanity check after JSONL replay
- [ ] Test: compact respect pair
- [ ] Test: RAG quality on benchmark

10 items.

---

## 4. PR review questions

1. Where is the source of truth?
2. How is concurrent write handled?
3. Will this bust prompt cache?
4. Bootstrap inject delta from before?
5. Compaction strategy tested?
6. Pair invariant test included?
7. JSONL replay still works?
8. Tool description help model invoke?
9. Permission gate memory write?
10. Audit log for memory mutations?

---

## 5. Mental model

```
                Volatile               Persistent
    +-----------+-----------+--------------------+
    | per turn  | per session | cross session    |
    +-----------+-------------+------------------+
Lay |  Context  | _messages   | JSONL, MEMORY.md |
    |  (system  | + transcript| + slug notes     |
    |   prompt) |             | + dreams         |
    +-----------+-------------+------------------+
```

Context = read of Memory. Never the other way.

---

## 6. When to add semantic search?

| Trang thai | Add? |
|------------|------|
| < 50 slug notes | KHONG (keyword OK) |
| 50-500 notes | Optional (keyword + recency) |
| 500-5000 notes | NEN (hybrid keyword + embed) |
| > 5000 notes | BAT BUOC (dedicated vector store) |

---

## 7. Buildable MVP

For tu build:

1. `_messages: list` in QueryEngine
2. Append + JSONL mirror
3. Sanitize pair invariant
4. Bootstrap inject MEMORY.md
5. `add_memory_entry` tool
6. `memory_search` tool (keyword)
7. Reactive auto-compact

That's it. 7 components. ~500 LOC.

Layer add later:
- Slug notes
- Auto-dream
- Plugin slots
- Semantic embedding

---

## 8. Common debug

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| "Agent forgets user name" | MEMORY.md not injected | Check bootstrap path / cap |
| "Random 400 API error" | Pair invariant violated | Sanitize before send |
| "Compact runs every turn" | Threshold too low | Tune `tokenPercent` |
| "Concurrent write corrupts" | No lock | Add `exclusive_file_lock` |
| "Slow agent responses" | Bootstrap too big | Reduce inject |
| "Search returns garbage" | Bad index | Upgrade scoring |

---

## 9. Related

- All notes in 05-context-memory/
- [chapter 6 system-prompt-assembly](../06-prompt-skills/system-prompt-assembly.md)
- [chapter 11 minimal-harness](../11-rebuild-blueprint/minimal-harness-300-loc.md)
- [chapter 12 ADR](../12-design-decisions/index.md)

---

## Source pins

- All sub-notes
