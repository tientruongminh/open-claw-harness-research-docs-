# Bootstrap Injection Pattern

> **TL;DR**
>
> Bootstrap injection = ghep noi dung **file tu disk** vao **system prompt** moi turn. Files: MEMORY.md (luon), AGENTS.md (luon), SOUL.md (OC), CLAUDE.md (project-specific). Caps: `bootstrapMaxChars` (per-file), `bootstrapTotalMaxChars` (total). Pattern nay = mechanism cho **persistent context** ma model luon thay -- nhung phai careful voi token cost. Inject sai = $$$ va prompt cache mat.

---

## 1. Files candidate

| File | Purpose | When inject |
|------|---------|-------------|
| `MEMORY.md` | User/project core memory | Always |
| `AGENTS.md` | Agent identity, personality | Always |
| `SOUL.md` (OC) | Soul / values | Always (if exists) |
| `CLAUDE.md` | Anthropic-convention project instructions | Always (Anthropic ecosystem) |
| `TOOLS.md` | Tool overlay docs | Always (if exists) |
| `<custom>.md` | Custom bootstrap | Config-controlled |

OH discover by walking up dir tree from cwd. OC config explicit list.

---

## 2. Sample injected prompt

```
<base system prompt>

## Memory
<contents of MEMORY.md>

## Agent
<contents of AGENTS.md>

## Project
<contents of CLAUDE.md>

## Tools
<tool specs>

## Environment
- cwd: /home/user/project
- date: 2025-01-15
```

Order: base -> bootstrap files -> tool specs -> env.

---

## 3. Caps

```yaml
bootstrap:
    files:
        - MEMORY.md
        - AGENTS.md
        - CLAUDE.md
    bootstrapMaxChars: 5000        # per file
    bootstrapTotalMaxChars: 10000  # total combined
```

Per-file: 1 file khong dominate.
Total: budget overall.

When exceeded: truncate (tail) or skip with warning.

---

## 4. Discovery (OH)

```python
def discover_bootstrap_files(cwd: Path) -> list[Path]:
    files = []
    for name in BOOTSTRAP_FILE_NAMES:
        # project-local
        path = cwd / name
        while path.parent != path:  # walk up
            if path.exists():
                files.append(path)
                break
            path = path.parent / name
        # fallback to global
        global_path = USER_DIR / name
        if global_path.exists():
            files.append(global_path)
    return files
```

Both project-local + global injected (project takes precedence).

---

## 5. Order matters for prompt cache

```
SYSTEM PROMPT (cached):
  base prompt (stable)
  MEMORY.md content (changes when memory_add)
  AGENTS.md (rarely changes)
  Tool specs (stable)
```

If MEMORY.md frequently changes -> bust cache. To minimize:

- Put **most stable** content first (base prompt)
- Put **changing** content tai end (history)
- MEMORY.md is in between -- accept cache loss when memory_add

---

## 6. OH va OC differ

| | OH | OC |
|-|----|----|
| File discovery | Walk up tree + global | Explicit list in config |
| Files | MEMORY.md, AGENTS.md, CLAUDE.md | MEMORY.md, SOUL.md, custom |
| Caps | `bootstrapMaxChars` | `bootstrapMaxChars`, `bootstrapTotalMaxChars` |
| Per-agent | KHONG | YES (per agent inject different files) |
| Order | Hard-coded | Configurable |

---

## 7. Why these specific files?

| File | Why convention? |
|------|-----------------|
| `MEMORY.md` | OH original convention; "memory always relevant" |
| `AGENTS.md` | Open Codex convention for identity |
| `CLAUDE.md` | Anthropic-recommended for Claude Code projects |
| `SOUL.md` | OC specific; embody personality vs technical AGENTS.md |
| `TOOLS.md` | Document tool conventions for the project |

Multiple files allow concern separation. Memory != identity != tool docs.

---

## 8. Anti-pattern: dump everything

```yaml
bootstrap:
    files:
        - MEMORY.md
        - AGENTS.md
        - CLAUDE.md
        - PROJECT.md
        - GLOSSARY.md
        - CODING_STYLE.md
        - HISTORY.md
        - PROCESSES.md
        # ...
```

System prompt 50K char. Cost 10x. Cache mat khi any change.

**Quy tac**: only "frequently-referenced". Move rare-reference to tool-loaded (`read_file("./CODING_STYLE.md")`).

---

## 9. Skill loading (related pattern)

OH co "skill" loading: model goi `skill_read` to load skill markdown into context **per-turn**. Khac bootstrap (always) -- skill on-demand.

Pattern combo:

| Pattern | When load |
|---------|-----------|
| Bootstrap | Always (per turn, stable head) |
| Tool result | Always (per call) |
| Skill load | On-demand (user/model trigger) |

---

## 10. Stale bootstrap

File on disk changes during session:

| Frequency | Behavior |
|-----------|----------|
| MEMORY.md (tool write) | Next turn re-read, fresh |
| CLAUDE.md (developer edit) | Next turn re-read, fresh |
| Cache impact | Bust if content differs |

Khong cache file contents -- read every turn. Cheap (disk read fast).

---

## 11. Pattern phai theo

### PATTERN -- Minimal bootstrap

3-4 file max. Anything more -> on-demand.

### PATTERN -- Cap aggressively

Per-file 5K-10K. Total 10K-15K. Beyond -> performance suffer.

### PATTERN -- Document bootstrap files in `MEMORY.md`

```markdown
## Bootstrap files
- MEMORY.md (this) -- user/project memory
- AGENTS.md -- agent personality
- CLAUDE.md -- project-specific instructions
```

User know what's loaded.

---

## 12. Anti-pattern

> WARNING -- Inject log files:
>
> "Logs/" dir auto-injected -> system prompt 100K. KHONG.

> WARNING -- Inject every README:
>
> Multi-file repo has many README. Only main one. Others on-demand.

> WARNING -- Inject binary or large file:
>
> CSV/JSON/binary -- skip bootstrap, tool-load.

---

## 13. Related

- [openharness-memory-md](./openharness-memory-md.md)
- [openclaw-memory-md-vs-daily](./openclaw-memory-md-vs-daily.md)
- [chapter 6 system-prompt-assembly](../06-prompt-skills/system-prompt-assembly.md)
- [chapter 6 prompt-cache-design](../06-prompt-skills/prompt-cache-design.md)

---

## Source pins

- `oh/src/openharness/prompts/system_prompt.py` -- discovery + inject
- `oh/src/openharness/memory/manager.py` -- file paths
- `oc/docs/concepts/system-prompt.md` -- OC config
