# OpenClaw -- MEMORY.md vs Daily Notes

> **TL;DR**
>
> OC tach Memory thanh 2 lop ro: **`MEMORY.md`** (curated, bootstrap-injected moi turn, ~5K char cap) va **`memory/YYYY-MM-DD.md`** (daily notes, KHONG inject, search qua tool). Phan biet ban chat: MEMORY.md = "luon nho", daily = "co the can tra cuu". Tach the nay = system prompt nho + search co target.

---

## 1. So sanh

| | MEMORY.md | memory/YYYY-MM-DD.md |
|-|-----------|----------------------|
| Vai tro | Core memory | Daily notes |
| Inject vao Context | YES (bootstrap) | NO (only via tool search) |
| Token cost moi turn | ~1K-5K (CAP) | 0 |
| Update method | Tool `memory_add`, `memory_remove`, `memory_edit` | Tool `memory_note` (append daily) |
| File count | 1 | Many (1 per day) |
| Search | Khong can | YES (`memory_search`) |
| Compact | Manual review hoac LLM | Auto consolidation (dreams) |

---

## 2. MEMORY.md -- noi dung "luon nho"

Vi du:

```markdown
# Memory

## User
- Name: Alice
- Language: Vietnamese
- Timezone: GMT+7

## Project
- Name: Backend-customer
- Stack: Python + FastAPI + Postgres
- Repo: github.com/.../backend-customer

## Preferences
- Code style: black, no comments unless needed
- Reviews: focus on security
- Communication: concise, no emoji

## Active constraints
- Don't push to main directly
- Always create bot/* branches
```

5K char cap. Tools `memory_add` append, `memory_remove` delete, `memory_edit` modify section.

### Why bootstrap-inject?

Moi turn agent phai biet ngay:
- Ten user
- Ngon ngu reply
- Project context

Khong the require model search every time. Cost ban chat = put in prompt.

---

## 3. Daily notes -- noi dung "co the can tra cuu"

`memory/2025-01-15.md`:

```markdown
# 2025-01-15

## 10:00 -- Refactored auth module
Renamed `User.login` to `User.signIn`. Updated 12 callers.
Files: src/auth.py, src/api/users.py

## 14:30 -- Debugged token expiry
Issue was JWT secret rotation timing. Fixed in commit abc123.

## 16:45 -- TODO
- Add tests for token refresh
- Update docs
```

Per day, append. Khong vao prompt mac dinh. Khi agent can "what did I do yesterday?", tool `memory_search` query.

---

## 4. Tool surface

`memory_add` -- vao MEMORY.md:

```python
memory_add(section="User", content="- Email: alice@example.com")
```

`memory_note` -- vao daily:

```python
memory_note(content="Refactored auth.py")
```

Loop auto-determine today's date, write to file.

`memory_search` -- query across MEMORY.md + memory/*.md:

```python
memory_search(query="auth refactor")
-> [
    {"file": "memory/2025-01-15.md", "snippet": "Refactored auth module..."},
    {"file": "MEMORY.md", "section": "...", "text": "..."}
]
```

---

## 5. Bootstrap injection -- chi tiet

Khi build system prompt:

```
SYSTEM PROMPT:
====
You are <Agent Name>...

== MEMORY ==
<contents of MEMORY.md, truncated to bootstrapMaxChars>

== ENVIRONMENT ==
<cwd, time, etc.>

== TOOLS ==
<tool specs>
====
```

`bootstrapMaxChars` = 5000 default. Co the lon hon, nhung token cao moi turn.

`bootstrapTotalMaxChars` = tong tat ca bootstrap (MEMORY.md + SOUL.md + ...) cap. Default 10000.

---

## 6. Update flow

```
1. User: "Remember my email is alice@example.com"
2. Agent: thinks -> memory_add(section="User", content="Email: alice@...")
3. Tool: open MEMORY.md, find User section, append line, write file
4. Tool returns success
5. Agent: "Got it, saved your email."
```

Next turn, system prompt rebuilds -> MEMORY.md include new email.

---

## 7. Compaction MEMORY.md

Khi MEMORY.md grow vuot cap:

| Approach | Detail |
|----------|--------|
| Manual review | User review, clean up |
| LLM-driven | `/memory compact` invoke summarizer |
| Auto trim | Remove oldest section |

OC docs khuyen LLM-driven voi prompt focus on "keep critical, drop redundant".

---

## 8. Daily notes consolidation -- bridge to DREAMS

Sau N ngay (default 7), daily notes consolidated into DREAMS.md (xem [openclaw-dreams](./openclaw-dreams.md)).

```
memory/2025-01-09.md ... memory/2025-01-15.md  -> DREAMS.md
```

DREAMS.md = long-term consolidated knowledge. Daily files deleted hoac archived.

---

## 9. Search behavior

`memory_search` default:

- Hybrid: keyword + semantic (if vector plugin)
- Recent boost: today, yesterday weighted higher
- Format: file + snippet + score

Model parse result -> decide to read full or use snippet.

---

## 10. Pattern phai theo

### PATTERN -- MEMORY.md ngan, daily mo

MEMORY.md only "always relevant". Verbose chi tiet -> daily.

### PATTERN -- Periodic review

Hang tuan / hang thang review MEMORY.md. Loai bo outdated.

### PATTERN -- Mention search trong tool description

Description cua memory_search: "Use this when user asks about past sessions or 'what did we discuss yesterday'". Helps model invoke right.

---

## 11. Anti-pattern

> WARNING -- Dump full session vao MEMORY.md:
>
> Bloat. Token cost moi turn.

> WARNING -- Daily notes khong reset:
>
> 1 year = 365 daily files. Search slow. Auto-consolidate vao DREAMS.md.

> WARNING -- Bootstrap inject het tat ca memory:
>
> Defeats Layer 4 design. Skinny bootstrap, search on-demand.

---

## 12. Related

- [openclaw-dreams](./openclaw-dreams.md) -- consolidation
- [openclaw-memory-plugin-slots](./openclaw-memory-plugin-slots.md) -- search backend
- [bootstrap-injection-pattern](./bootstrap-injection-pattern.md) -- inject mechanism
- [openharness-memory-md](./openharness-memory-md.md) -- OH version
- [openharness-memory-slug-notes](./openharness-memory-slug-notes.md) -- OH slug vs OC daily

---

## Source pins

- `oc/docs/concepts/memory.md` -- 2-tier description
- `oc/docs/concepts/system-prompt.md` -- bootstrap injection
