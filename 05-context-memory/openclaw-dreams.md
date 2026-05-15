# OpenClaw -- DREAMS.md & Background Consolidation

> **TL;DR**
>
> `DREAMS.md` la noi OC consolidate **daily notes** thanh **long-term insight**. Background process (idle time / overnight) read 7 days of daily, run LLM summarizer, append to DREAMS.md. Goi "dreaming" theo metaphor sleep: agent **xay dung pattern recognition** tu kinh nghiem. DREAMS NOT bootstrap-injected default -- `memory_search` reach. Pattern nay = cau noi giua episodic memory (daily) va semantic memory (long-term knowledge).

---

## 1. DREAMS.md la gi?

File markdown structured theo theme/cluster, **khac voi daily** (theo time):

```markdown
# Dreams

## Theme: Authentication
- User prefers JWT over session cookies
- Bug pattern: token rotation timing matters
- Files frequently touched: src/auth.py, src/api/users.py
- Date range: 2025-01-09 - 2025-01-15

## Theme: Refactoring habits
- User tends to rename methods camelCase -> snake_case
- Always run tests after rename
- Common: 12-20 callers updated per refactor

## Theme: Communication style
- User prefers Vietnamese for narrative, English for technical terms
- Reviews focus on security
- Concise responses preferred
```

Structure thrown theo pattern recognition: theme va observation.

---

## 2. Khi nao consolidate?

Trigger:

- **Cron**: `dreams.consolidateAt: 03:00` -- background thread chay 3AM
- **Idle**: 24h khong activity -> consolidate
- **Manual**: `/dream` command
- **Threshold**: 7 daily file pending -> consolidate

---

## 3. Process

```
1. List memory/*.md files not yet consolidated
2. Bundle 7 day worth (or fewer if early)
3. LLM call -- summarize voi prompt:
   "Find themes, patterns, observations across these daily notes.
    Output as structured markdown with Theme: heading per cluster."
4. Append result to DREAMS.md
5. Mark daily files as consolidated (or archive)
```

LLM model = config (often summarizer model, khac main model).

---

## 4. Vai tro trong recall

| Question | Resolved by |
|----------|-------------|
| "What did I do yesterday?" | Daily note (Layer 4) |
| "Show today TODO" | MEMORY.md or today's note |
| "What auth patterns do I follow?" | DREAMS.md (via memory_search) |
| "How do I usually refactor?" | DREAMS.md |
| "What's my email?" | MEMORY.md (core, bootstrap) |

DREAMS = "wisdom" tu kinh nghiem.

---

## 5. Search integration

`memory_search` query DREAMS.md ngay cung daily:

```
memory_search(query="authentication best practices")
->
[
    {"file": "DREAMS.md", "theme": "Authentication", "snippet": "..."},
    {"file": "memory/2025-01-15.md", "snippet": "..."},
    ...
]
```

DREAMS snippet thuong **more relevant** vi consolidated. Recency boost o daily.

---

## 6. Bootstrap injection?

DREAMS.md **khong** mac dinh inject. Vi sao? Size co the lon (1-50K chars). Token cost moi turn.

Option config:

```yaml
bootstrap:
    files:
        - MEMORY.md
        - SOUL.md
        # - DREAMS.md  # uncomment to inject (token-heavy)
```

Hoac inject **selected sections**:

```yaml
bootstrap:
    files:
        - MEMORY.md
        - DREAMS.md:section=Communication style
```

---

## 7. Khac biet vs sleep human

Metaphor "dreams" tu human sleep neural consolidation. Khac:

| | Human sleep | OC dreams |
|-|-------------|-----------|
| Trigger | Sleep cycle | Cron / idle |
| Mechanism | Hippocampus replay | LLM summarize |
| Frequency | Daily | Configurable |
| Output | Memory consolidation | Markdown clustering |
| Lossy | Yes | Yes (compression) |

Metaphor giup intuit. Implementation = scheduled LLM call.

---

## 8. Khi disable?

Use case khong can dreams:

- Short session, no need long-term pattern
- Local dev, no time for background
- Privacy concern (LLM se see daily data)

Config:

```yaml
dreams:
    enabled: false
```

---

## 9. OH so sanh

OpenHarness co `_schedule_auto_dream` (`oh/src/openharness/engine/query_engine.py`):

```python
def _schedule_auto_dream(self):
    if self._should_dream():
        asyncio.create_task(self._dream_in_background())
```

Pattern tuong duong:

| | OH | OC |
|-|----|----|
| File name | varies (slug) | `DREAMS.md` |
| Trigger | After turn (lazy) | Cron + threshold |
| Background | asyncio task | Cron job |
| Consolidation | Slug merge | Theme cluster |

OH integration trong runtime. OC separate cron.

---

## 10. Pattern phai theo

### PATTERN -- Run idle

Schedule luc user khong active. Khong block main loop.

### PATTERN -- Theme-based output

Cluster theo theme, khong chronology. Khac voi daily.

### PATTERN -- Mark consolidated

Daily file moved to `memory/consolidated/` after dream. Avoid re-process.

---

## 11. Anti-pattern

> WARNING -- Dream every turn:
>
> Token cost spike. Disable, run scheduled only.

> WARNING -- DREAMS.md grow unbounded:
>
> Periodic compact -> reduce older theme to abstract.

> WARNING -- Bootstrap inject DREAMS.md:
>
> 50K char in system prompt = $$$. Only if very specific.

---

## 12. Related

- [openclaw-memory-md-vs-daily](./openclaw-memory-md-vs-daily.md) -- daily layer
- [openclaw-memory-plugin-slots](./openclaw-memory-plugin-slots.md) -- search backend
- [openharness-auto-compaction](./openharness-auto-compaction.md) -- OH dream parallel
- [chapter 11 minimal-harness](../11-rebuild-blueprint/minimal-harness-300-loc.md) -- skip dreams MVP

---

## Source pins

- `oc/docs/concepts/memory.md` -- DREAMS section
- `oh/src/openharness/engine/query_engine.py` -- _schedule_auto_dream
