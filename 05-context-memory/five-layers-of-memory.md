# 5 Lop Memory -- Tu Thoang Den Vinh Cuu

> **TL;DR**
>
> Memory cua agent harness chia **5 lop** theo do ben va do truy cap: (1) **Working set** -- in-memory `messages` 1 session; (2) **Session transcript** -- JSONL persist; (3) **Core memory** -- `MEMORY.md` bootstrap-injected; (4) **Daily/slug notes** -- `memory/*.md` tool-searchable; (5) **Semantic index** -- vector store, plugin. Moi lop co trade-off khac giua **recall speed**, **token cost**, **truy cap pattern**. Hieu 5 lop = thiet ke memory dung context.

---

## 1. So do tong quan

```
+--------------------+
| Layer 5: Semantic  |  vector index, RAG-style
| (memory_search)    |  -- huge volume, slow, plugin
+--------------------+
        |
+--------------------+
| Layer 4: Daily /   |  memory/2025-01-15.md
| Slug notes         |  -- structured, searchable, tool-read
+--------------------+
        |
+--------------------+
| Layer 3: Core      |  MEMORY.md
| memory             |  -- bootstrap-injected, small
+--------------------+
        |
+--------------------+
| Layer 2: Session   |  JSONL transcript file
| transcript         |  -- persist, source of truth
+--------------------+
        |
+--------------------+
| Layer 1: Working   |  list[Message] in-memory
| set                |  -- per-session, volatile
+--------------------+
```

Layer 1 nho nhat va volatile nhat. Layer 5 lon nhat va vinh cuu nhat.

---

## 2. Layer 1: Working set (in-memory)

| | Detail |
|-|--------|
| Form | `list[ConversationMessage]` o OH, `messages[]` o OC |
| Lifetime | 1 session (chet khi process restart hoac session reset) |
| Token cost | 0 to maintain, full cost khi gui API |
| Access | O(1) append, full scan when need |
| Mutate | Append + occasional in-memory compact |

```python
# OH
class QueryEngine:
    _messages: list[ConversationMessage]
```

**Source of truth** trong lifetime cua session (cung voi JSONL persist).

---

## 3. Layer 2: Session transcript (JSONL)

| | Detail |
|-|--------|
| Form | `<session-id>.jsonl` per session |
| Lifetime | Mai (manual delete) |
| Token cost | 0 |
| Access | Sequential read, slow for random |
| Mutate | Append-only |

Vi sao append-only? Crash safety + audit. Crash giua viet co the corrupt single line, khong corrupt full file.

OC path: `~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl`
OH path: `~/.openharness/sessions/<session-id>.jsonl`

---

## 4. Layer 3: Core memory (MEMORY.md)

| | Detail |
|-|--------|
| Form | Markdown file, ~5K char default |
| Lifetime | Cross-session, mai |
| Token cost | Included in **every** system prompt |
| Access | Bootstrap inject moi turn |
| Mutate | Tool `memory_add`, `memory_remove`, `memory_edit` |

**Nguyen tac vang**: chi data **luon can biet**. Vi du:
- User name, language preference
- Project description
- Key conventions
- Active constraints

Khong nen: log full session, dump verbose info.

---

## 5. Layer 4: Daily / Slug notes

| | Detail |
|-|--------|
| Form | `memory/YYYY-MM-DD.md` (daily) or `memory/<slug>.md` (topical) |
| Lifetime | Mai |
| Token cost | 0 unless loaded |
| Access | Tool `memory_search`, `memory_read` |
| Mutate | Tool `memory_write_note` |

Vi du:
- `memory/2025-01-15.md` -- nhat ky ngay
- `memory/refactor-auth-system.md` -- topical
- `memory/user-preferences.md` -- specialized

Khac MEMORY.md: **on-demand load**. Khong vao moi turn. Phai search ra tu khoa.

---

## 6. Layer 5: Semantic index (vector store)

| | Detail |
|-|--------|
| Form | Plugin (LanceDB, Qdrant, Honcho, ...) |
| Lifetime | Mai |
| Token cost | 0 unless RAG result loaded |
| Access | Vector similarity search |
| Mutate | Indexing background |

OC plugin slot: `memory-core` (default LanceDB), `qdrant-memory` (alt), `Honcho-memory` (third party).

OH: optional, not built-in.

Tool: `memory_search(query="...")` -> top-K relevant note.

---

## 7. Decision tree: write o lop nao?

```
Cai gi can save?
    |
    | la fact "always-relevant"? -> MEMORY.md (Layer 3)
    | la session-specific?       -> JSONL (Layer 2)
    | la topic structured?       -> Slug note (Layer 4)
    | la large blob, search by similarity? -> Semantic index (Layer 5)
```

Vi du:

| Data | Layer |
|------|-------|
| "User's name is Alice" | 3 (MEMORY.md) |
| "Today user asked about widgets" | 2 (auto) |
| "Refactor plan v3" | 4 (slug) |
| "100 GitHub issues" | 5 (semantic) |

---

## 8. Read pattern

| Pattern | Lop |
|---------|-----|
| "Last 10 turns" | 1 (in-memory window) |
| "Reconstruct session" | 2 (replay JSONL) |
| "What's my name?" | 3 (bootstrap inject) |
| "What did I work on yesterday?" | 4 (search memory by date) |
| "Find similar issues" | 5 (RAG) |

Loop tu dong handle Layer 1, 2, 3. Layer 4, 5 = explicit tool call.

---

## 9. Token economics

| Lop | Token cost moi turn | Volume cap |
|-----|--------------------|-----------|
| 1 (working) | High (full history) | Limited by context window (compact aggressively) |
| 2 (JSONL) | 0 | Disk space only |
| 3 (MEMORY.md) | ~1K-5K | **MUST cap** -- 5K char default OC |
| 4 (slug) | 0 | Disk only |
| 5 (semantic) | RAG result only | Disk + index |

Layer 3 = **chua canh trong ngan sach context window**. Tat ca lop khac free hoac on-demand.

---

## 10. OC vs OH

| Lop | OC | OH |
|-----|-----|-----|
| 1 | Embedded session state | `_messages` in QueryEngine |
| 2 | JSONL per session | JSONL per session |
| 3 | MEMORY.md, bootstrap | MEMORY.md, bootstrap |
| 4 | memory/YYYY-MM-DD.md | memory/<slug>.md |
| 5 | Plugin: memory-core, qdrant, honcho | Optional, not built-in |

OC nhinh Layer 4 voi daily structure va explicit dreams consolidation. OH free-form slug, optional auto-dream.

---

## 11. Anti-pattern

> WARNING -- Dump tat ca vao MEMORY.md:
>
> Bloat tu 5K -> 50K -> system prompt nang -> tokens cao. Cap nhat 5K. Compact thuong xuyen.

> WARNING -- Khong co Layer 2:
>
> Process crash = mat session. Bao gio cung persist JSONL.

> WARNING -- Layer 5 thay Layer 3:
>
> "Just put everything in vector index" -- search latency cao, recall miss. Co cai luon-can-biet phai vao Layer 3.

---

## 12. Related

- [concept-context-vs-memory](./concept-context-vs-memory.md) -- ranh gioi
- [openclaw-session-transcript](./openclaw-session-transcript.md) -- L2 OC
- [openclaw-memory-md-vs-daily](./openclaw-memory-md-vs-daily.md) -- L3, L4 OC
- [openharness-memory-md](./openharness-memory-md.md) -- L3 OH
- [openharness-memory-slug-notes](./openharness-memory-slug-notes.md) -- L4 OH
- [bootstrap-injection-pattern](./bootstrap-injection-pattern.md) -- L3 -> Context

---

## Source pins

- `oc/docs/concepts/memory.md` -- 5 layer architecture
- `oh/src/openharness/memory/manager.py` -- file operations
- `oh/src/openharness/engine/query_engine.py` -- _messages
