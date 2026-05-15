# OpenHarness -- `MEMORY.md`

> **TL;DR**
>
> OH `MEMORY.md` o `~/.openharness/MEMORY.md` (or project-local `./MEMORY.md`). Bootstrap-injected vao system prompt moi turn. Maintained qua tools `add_memory_entry` / `remove_memory_entry`. Truc tiep file, concurrent-safe voi `exclusive_file_lock` + `atomic_write_text`. Khac OC: OH chua tach `MEMORY.md` (core) khoi daily structure -- OH co MEMORY + slug notes (xem `openharness-memory-slug-notes`).

---

## 1. File location

```
~/.openharness/MEMORY.md       # global default
./MEMORY.md                    # project-local, takes priority if exists
```

Discovery order (`oh/src/openharness/memory/manager.py`):

1. Check `./MEMORY.md` in cwd
2. Walk up tree to find `MEMORY.md`
3. Fall back to `~/.openharness/MEMORY.md`
4. If none, create global

---

## 2. Content structure

Free-form markdown, but convention:

```markdown
# Memory

## User
- Name: ...
- Language: ...

## Project
- Description: ...

## Preferences
- ...
```

Sections optional. Tool helpers append by section.

---

## 3. Bootstrap injection

`oh/src/openharness/prompts/system_prompt.py`:

```python
def build_system_prompt(...):
    base = BASE_PROMPT
    memory = load_memory_md()
    if memory:
        base += f"\n\n## Memory\n\n{memory}\n"
    return base
```

Moi turn rebuild prompt -> include latest MEMORY.md.

---

## 4. Add entry

`add_memory_entry` (`oh/src/openharness/memory/manager.py`):

```python
def add_memory_entry(content: str, section: str | None = None):
    with exclusive_file_lock(MEMORY_PATH):
        current = MEMORY_PATH.read_text() if MEMORY_PATH.exists() else "# Memory\n"
        if section:
            new = inject_into_section(current, section, content)
        else:
            new = current + f"\n{content}\n"
        atomic_write_text(MEMORY_PATH, new)
```

Lock + atomic ensure:

- Concurrent process khong corrupt
- Partial write fail -> file unchanged

---

## 5. Remove entry

```python
def remove_memory_entry(line_or_id: str):
    with exclusive_file_lock(MEMORY_PATH):
        current = MEMORY_PATH.read_text()
        new = remove_matching_line(current, line_or_id)
        atomic_write_text(MEMORY_PATH, new)
```

Match by line text or id (if uses unique anchor).

---

## 6. Tools expose

| Tool name | Description |
|-----------|-------------|
| `add_memory_entry` | Append fact to MEMORY.md |
| `remove_memory_entry` | Remove line matching text |
| `read_memory` | Read full MEMORY.md (rare -- usually injected) |

Tool description should include "Use to remember things across sessions".

---

## 7. Size cap

OH default no hard cap, but convention:

```python
MEMORY_SOFT_CAP = 5000  # chars

def add_memory_entry(...):
    if len(new) > MEMORY_SOFT_CAP:
        logger.warning("MEMORY.md exceed soft cap. Consider compact.")
    ...
```

Khong fail, only warn. Compact = user/agent decision.

---

## 8. Project-local vs global

Project-local `./MEMORY.md` cho phep:

- Per-project context (vd: Python project memory # FastAPI, Postgres)
- Version control (commit MEMORY.md voi code)
- Team share (if commit, everyone has same)

Global `~/.openharness/MEMORY.md`:

- Personal preference (cross-project)
- User name, language

OH co the inject **ca hai** -- project takes precedence, global supplement.

---

## 9. Bootstrap files general

OH discover bootstrap files theo convention:

| File | Purpose |
|------|---------|
| `MEMORY.md` | Core memory |
| `AGENTS.md` | Agent identity / instructions |
| `CLAUDE.md` | Project-specific instructions (Anthropic ecosystem convention) |
| `SOUL.md` (OC) | Personality |
| `TOOLS.md` | Tool documentation overlay |

All inject vao system prompt if found. Cap `bootstrapTotalMaxChars` to prevent bloat.

---

## 10. Concurrency

Multiple OH processes (CLI + TUI cung luc):

- Lock-based: only 1 writer at a time
- Atomic write: read+modify+write in lock

```python
with exclusive_file_lock(path):
    content = path.read_text()
    new_content = modify(content)
    atomic_write_text(path, new_content)
```

---

## 11. Pattern phai theo

### PATTERN -- Append minimal

Add 1 line at a time. Bulk add = batch tool call.

### PATTERN -- Tool only

Memory write only via tool. Khong sua truc tiep tu engine.

### PATTERN -- Project memory in git

Commit project's MEMORY.md. Team share knowledge.

---

## 12. Anti-pattern

> WARNING -- Edit MEMORY.md trong middleware:
>
> Bypass tool audit. Always via tool.

> WARNING -- Dump verbose log to MEMORY.md:
>
> Bloat. Use slug notes for verbose.

> WARNING -- Forget lock:
>
> 2 process write same line -> corrupt. Always lock.

---

## 13. Related

- [openharness-memory-slug-notes](./openharness-memory-slug-notes.md) -- Layer 4
- [bootstrap-injection-pattern](./bootstrap-injection-pattern.md) -- inject mechanism
- [openharness-concurrency-locks](./openharness-concurrency-locks.md) -- lock detail
- [openclaw-memory-md-vs-daily](./openclaw-memory-md-vs-daily.md) -- OC version

---

## Source pins

- `oh/src/openharness/memory/manager.py` -- add/remove entry
- `oh/src/openharness/memory/utils.py` -- lock, atomic
- `oh/src/openharness/prompts/system_prompt.py` -- inject
