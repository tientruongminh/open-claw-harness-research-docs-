# Context & Memory -- OC vs OH Comparison

> **TL;DR**
>
> Cung 5-layer model nhung **chien luoc khac han**: OC = explicit, structured (per-agent dir, daily notes by date, DREAMS consolidate, plugin slot architecture). OH = simpler, file-based (flat memory dir, slug topical, optional dream, locks for multi-process). Compaction: OC proactive threshold, OH reactive error-driven. Bootstrap: OC config list, OH discovery walk. Pattern lon: OC "tu chuc co cau"; OH "minh van work".

---

## 1. Layer-by-layer

| Layer | OC | OH |
|-------|-----|-----|
| L1 Working set | Embedded session state | `_messages: list` trong QueryEngine |
| L2 Transcript | `~/.openclaw/agents/<id>/sessions/<sid>.jsonl` | `~/.openharness/sessions/<sid>.jsonl` |
| L3 Core memory | `MEMORY.md`, bootstrap | `MEMORY.md`, bootstrap |
| L4 Topical/daily | `memory/YYYY-MM-DD.md` (by date) | `memory/<slug>.md` (by topic) |
| L5 Semantic/long | DREAMS.md + plugin slots (lance, qdrant) | Optional, not built-in |

---

## 2. Compaction comparison

| Khia canh | OC | OH |
|-----------|-----|-----|
| Strategy | Proactive (threshold) | Reactive (error pattern) |
| Trigger | Token estimate, message count | API "prompt too long" error |
| Cooldown | Configurable | Implicit (next error) |
| Identifier policy | `keep/abstract/strip` | None builtin |
| User command | `/compact <focus>` | None |
| Successor transcript | YES (append summary) | YES (in-memory replace) |
| Pair invariant | YES | YES |

OC: more configurable. OH: simpler, self-healing.

---

## 3. Session lifecycle

| | OC | OH |
|-|-----|-----|
| Daily reset | YES 4AM | KHONG |
| Idle reset | YES configurable | KHONG |
| Manual reset | `/new`, `/reset` | `engine.clear()` |
| Session ID | UUID, server-gen | UUID |
| Per-agent partition | YES | KHONG |

OC opinionated session boundaries. OH user-driven.

---

## 4. Bootstrap

| | OC | OH |
|-|-----|-----|
| Discovery | Config list | Walk up tree |
| Files | MEMORY.md, AGENTS.md, SOUL.md, custom | MEMORY.md, AGENTS.md, CLAUDE.md |
| Per-agent | YES (different files per agent) | KHONG |
| Caps | `bootstrapMaxChars`, `bootstrapTotalMaxChars` | Soft cap |

---

## 5. Memory write tools

| Tool | OC | OH |
|------|-----|-----|
| Core add | `memory_add(section, content)` | `add_memory_entry(content, section?)` |
| Core remove | `memory_remove(...)` | `remove_memory_entry(...)` |
| Daily/slug append | `memory_note(content)` | `memory_write_note(slug, content)` |
| Search | `memory_search(query)` | `memory_search(query)` |
| Read note | `memory_read(file)` | `memory_read_note(slug)` |

Names differ, semantic similar.

---

## 6. Concurrency

| | OC | OH |
|-|-----|-----|
| Process model | Gateway daemon | Multi-process CLI |
| Lock | TypeScript mutex / lockfile | POSIX fcntl.flock |
| Atomic write | tmp + rename | tmp + os.replace |
| Multi-writer | Daemon serializes | File lock |

---

## 7. Plugin architecture

OC: slot-based, swappable memory backends.

OH: no plugin (single impl, lock at file level).

For semantic search:

- OC: install LanceDB plugin
- OH: write custom tool or use MCP

---

## 8. ASCII diff

### OC

```
~/.openclaw/
  agents/
    <agentId>/
      sessions/*.jsonl
      memory/
        2025-01-15.md
        2025-01-14.md
        ...
      MEMORY.md
      DREAMS.md
      SOUL.md
```

Per-agent, per-day daily, dreams consolidate.

### OH

```
~/.openharness/
  sessions/*.jsonl
  memory/
    auth-refactor.md
    user-preferences.md
    bug-jwt.md
    ...
  MEMORY.md
```

Flat slug, no auto-dream by default.

---

## 9. Context window economics

50-turn session, 200K context window.

| | OC | OH |
|-|-----|-----|
| Bootstrap inject (5K) | YES | YES |
| Recent history (10K) | YES | YES |
| Compaction summary (1K) | YES | YES (via reactive) |
| Auto-trigger at 80% | YES | OOM only |
| Token saved 50 turns | ~30% | Variable (works) |

OC more predictable. OH may incur 1-turn loss but recovers.

---

## 10. Trade-off summary

| Goal | Prefer |
|------|--------|
| Simple onboarding | OH |
| Multi-agent partition | OC |
| Multi-channel | OC |
| Predictable cost | OC (proactive compact) |
| Local dev solo | OH |
| Semantic search | OC (slot plugin) |
| Custom storage | OC (plugin) |
| Audit / forensic | OC (more structure) |
| Multi-process | OH (lock-friendly) |

---

## 11. Borrow patterns

| From OC -> OH | From OH -> OC |
|---------------|---------------|
| Daily file structure | Multi-process file lock |
| DREAMS.md consolidation | Reactive compact fallback |
| Identifier policy | Walk-up bootstrap discovery |
| User `/compact` command | -- |

---

## 12. Mapping Amoiq

Amoiq is server-side, multi-tenant, Python:

- Should: structure memory **per-tenant** (OC-style partition)
- Should: use **plugin/extensible** semantic backend (OC slot)
- Should: keep **OH-style locks** (multi-worker FastAPI process)
- Should: implement **OC-style compaction** (predictable cost)
- Should: support **bootstrap discovery** by project (OH-style)

---

## 13. Pattern phai theo

### PATTERN -- 5 layer, dont skip

Even simple harness should have layer 1, 2, 3. Layer 4, 5 if scale demands.

### PATTERN -- Pair invariant inviolable

Both systems respect. New harness MUST also.

### PATTERN -- Inject minimal

Both cap. Default 5K is good balance.

---

## 14. Related

- [concept-context-vs-memory](./concept-context-vs-memory.md)
- [five-layers-of-memory](./five-layers-of-memory.md)
- All other notes in 05-context-memory/

---

## Source pins

- All sub-notes
- `oc/docs/concepts/memory.md`
- `oh/src/openharness/memory/`
