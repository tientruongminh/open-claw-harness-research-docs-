# OpenHarness -- Slug Notes `memory/<slug>.md`

> **TL;DR**
>
> OH Layer 4: `~/.openharness/memory/<slug>.md` -- topical notes (vs OC daily-by-date). Slug = filename theo theme: `auth-refactor.md`, `user-preferences.md`. Khong bootstrap-inject. Tools `memory_write_note`, `memory_read_note`, `memory_search` access. Pattern free-form, agent decide slug. Auto-dream consolidate periodically.

---

## 1. Slug vs daily structure

| | OH (slug) | OC (daily) |
|-|-----------|------------|
| Filename | Free-form `<topic>.md` | Date `YYYY-MM-DD.md` |
| Discovery | List dir + search | Date-based |
| Topical | Native | Need theme cluster (dreams) |
| Chronological | Need ts in content | File timestamp = date |
| Strength | Easy retrieve by topic | Easy "what happened day X" |

OH slug optimize for topic retrieval. OC daily optimize for chronology.

---

## 2. Example structure

```
~/.openharness/memory/
  auth-refactor.md
  user-preferences.md
  meeting-notes-2025-q1.md
  refactor-plan-v3.md
  bug-jwt-expiry.md
  ...
```

User / agent define slug as needed. No enforced naming, but kebab-case convention.

---

## 3. Write tool

```python
def memory_write_note(slug: str, content: str, mode: str = "append"):
    """Write to memory/<slug>.md.

    Args:
        slug: filename without .md, e.g. 'auth-refactor'
        content: markdown content
        mode: 'append' or 'overwrite'
    """
    path = MEMORY_DIR / f"{slug}.md"
    with exclusive_file_lock(path):
        if mode == "append":
            if path.exists():
                path.write_text(path.read_text() + "\n" + content)
            else:
                path.write_text(content)
        elif mode == "overwrite":
            atomic_write_text(path, content)
```

---

## 4. Read tool

```python
def memory_read_note(slug: str) -> str:
    path = MEMORY_DIR / f"{slug}.md"
    if not path.exists():
        return f"Note not found: {slug}"
    return path.read_text()
```

Agent read on-demand.

---

## 5. Search tool

```python
def memory_search(query: str, limit: int = 5):
    results = []
    for path in MEMORY_DIR.glob("*.md"):
        content = path.read_text()
        score = score_relevance(content, query)
        if score > 0:
            results.append({
                "slug": path.stem,
                "snippet": extract_snippet(content, query),
                "score": score,
            })
    results.sort(key=lambda r: r["score"], reverse=True)
    return results[:limit]
```

Simple keyword scoring. Plugin upgrade -> embedding (xem [rag-pattern-vs-injection](./rag-pattern-vs-injection.md)).

---

## 6. List tool

```python
def memory_list_notes() -> list[str]:
    return sorted([p.stem for p in MEMORY_DIR.glob("*.md")])
```

Helpful for agent to know what notes exist.

---

## 7. Workflow vidu

```
User: "Let's plan the auth refactor"
Agent:
  - memory_search(query="auth refactor")
  - get back: ["auth-refactor.md (score 0.8)"]
  - memory_read_note(slug="auth-refactor")
  - show user current plan, continue discussion
  - End of session: memory_write_note(slug="auth-refactor", content="Today decided ...", mode="append")
```

Note persistent across session. Agent picks up next time.

---

## 8. Slug discovery hints

Agent need to:

1. Know what slug to read (search ra)
2. Know what slug to write (decide tu user intent)

Tool description guide:

```python
description = """
Write a topical note to memory.
Use existing slug if topic continues; create new slug for new topic.
Examples: 'auth-refactor', 'user-preferences', 'meeting-2025-01-15'.
Slug should be lowercase kebab-case.
"""
```

---

## 9. Slug naming convention

| Pattern | Use case |
|---------|----------|
| `<topic>.md` | Persistent topic (auth-refactor) |
| `<topic>-YYYY-MM-DD.md` | Time-bounded topic (meeting-2025-01-15) |
| `user-<name>.md` | Per-user (multi-user setup) |
| `bug-<id>.md` | Bug tracking |

User / team decide. Document trong project's MEMORY.md.

---

## 10. Auto-dream integration

`_schedule_auto_dream` periodically:

1. List slug notes
2. Identify similar / linkable
3. Suggest consolidation
4. Or run LLM consolidator -> create cross-link note

Optional. Default OH skip dream.

---

## 11. So sanh OC daily

| | OH slug | OC daily + dreams |
|-|---------|-------------------|
| Topic retrieve | Direct (slug name) | Via search |
| Chronology | Need ts in content | File date |
| Consolidation | Auto-dream optional | DREAMS.md scheduled |
| Naming overhead | Agent must pick slug | Auto date |
| Topic discovery | Slug list | Theme cluster in DREAMS |

Tradeoff: slug = topic-first, daily = chrono-first.

---

## 12. Pattern phai theo

### PATTERN -- Slug stable

Khong rename slug (lose history link). New topic = new slug.

### PATTERN -- Append > overwrite

Append preserves history. Overwrite rare.

### PATTERN -- List in MEMORY.md

```markdown
## Active notes
- auth-refactor: refactor plan
- user-preferences: settings
```

Curate trong MEMORY.md -> agent know what slugs matter.

---

## 13. Anti-pattern

> WARNING -- Slug per turn:
>
> `memory/turn-101.md`, `memory/turn-102.md` -- bloat. Group by topic.

> WARNING -- Slug name contain spaces / weird chars:
>
> Filename issues. Stick to `[a-z0-9-]+`.

> WARNING -- Overwrite without backup:
>
> Lost history. Append default, overwrite explicit.

---

## 14. Related

- [openharness-memory-md](./openharness-memory-md.md) -- L3 vs L4
- [openclaw-memory-md-vs-daily](./openclaw-memory-md-vs-daily.md) -- OC contrast
- [rag-pattern-vs-injection](./rag-pattern-vs-injection.md) -- search upgrade
- [openclaw-dreams](./openclaw-dreams.md) -- consolidation pattern

---

## Source pins

- `oh/src/openharness/memory/manager.py` -- note tools
- `oh/src/openharness/memory/utils.py` -- file utilities
