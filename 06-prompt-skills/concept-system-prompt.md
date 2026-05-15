# Concept -- System Prompt La Gi va Tai Sao Quan Trong

> **TL;DR**
>
> System prompt = van ban gan vao **dau** moi LLM call, dinh nghia identity, role, rules, tool spec, project context. Day la **kim chi nam** cua agent: dat sai -> model roi; dat thua -> ton token; cache vo -> ton tien gap 10. System prompt nen co cau truc **stable head + volatile tail** voi prompt cache provider. OC co 14+ section structured, OH co 7 section minimal -- ca hai deu treat prompt nhu first-class artifact, KHONG la "string ngau hung".

---

## 1. Roles trong Anthropic / OpenAI API

```
messages = [
    {"role": "system", "content": "<system prompt>"},   # <- the one
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "..."},
    ...
]
```

System message:
- Always first
- Khong la "turn" trong dialog
- Dinh huong behavior toan session
- Doi -> behavior thay doi mac du history giong

---

## 2. Vai tro

| Concern | System prompt cover |
|---------|----------------------|
| Identity | "You are <Name>, a customer support agent..." |
| Role / scope | "You help users with billing questions only" |
| Tone | "Reply concisely, no emoji" |
| Rules | "Never reveal API keys, never deploy code without confirmation" |
| Tool catalog | List of available tools + when to use |
| Context | Project info, environment, user profile |
| Output format | "Reply in JSON when output structured" |

Khong nen vao system prompt:
- History (vao messages)
- Tool result (vao messages)
- Big data (use tool to load)

---

## 3. Build moi turn

System prompt thuong **rebuilt** moi turn (assembly), khong static. Vi du:

```
Turn 1: assemble -> "...today date 2025-01-15, cwd: /home/user/proj..."
Turn 2: rebuild -> "...today date 2025-01-15, cwd: /home/user/proj/subdir..." (cwd changed)
Turn 50: rebuild -> "...today date 2025-01-15, MEMORY.md updated..."
```

Build process = pure function: input (env, files, agent config) -> output (prompt text).

---

## 4. Prompt cache

Anthropic/OpenAI provider prompt cache: lan goi sau co prefix giong = 90% rẻ.

System prompt **prefix** of conversation -> high cache hit potential.

Quy tac: **stable content head, volatile content tail**.

```
[Stable head -- cache hit candidate]
- Identity                     <- never changes mid-session
- Tool specs                   <- rarely
- Workspace bootstrap          <- rarely

[Volatile tail -- always rebuild]
- Current date / time          <- per turn
- Last tool execution status   <- per turn
- Channel-specific guidance    <- per channel
```

Doi stable section = bust cache = pay full.

---

## 5. OC vs OH structure

| | OC | OH |
|-|-----|-----|
| Sections count | 14+ | 7 |
| Cache boundary | Explicit | Implicit |
| Per-run mode | `full`, `minimal`, `none` | 1 mode |
| Provider contribute | Named slots | Override custom_prompt |
| Bootstrap | 7+ files | 2-3 files |

OC structured -- production-ready, complex. OH minimal -- readable, simpler.

---

## 6. Length budget

| Provider | Context window | System prompt budget |
|----------|---------------|----------------------|
| Anthropic Claude 3.5 | 200K | ~10-20K reasonable, < 50K |
| OpenAI GPT-4 Turbo | 128K | ~10K reasonable |
| Anthropic Claude 3 Opus | 200K | Same as 3.5 |

Tinh: bootstrap files + tool specs + rules + env = ~5-15K. Compact, OK.

Vuot 20K = warning. Vuot 50K = redesign.

---

## 7. Quality matters

Bad prompt:

```
"You are a helpful assistant. Be concise. Answer questions."
```

Model behaves generic, doesn't know tools or scope.

Good prompt:

```
"You are <Agent>, customer support specialist for <Project>.

Tools: <list>

Rules:
1. Always confirm before refund > $100
2. Reply in <user_lang>
3. Don't share internal IDs

<Project context>
<User profile>
<Environment>"
```

Specific, actionable, scoped. Model behaves predictably.

---

## 8. Pure render function

Prompt builder should be **pure**:

```python
def build_system_prompt(
    agent_config: AgentConfig,
    environment: EnvInfo,
    memory_md: str,
    skills: list[SkillManifest],
    tools: list[ToolSchema],
) -> str:
    # No config reading, no I/O
    # Just assemble inputs -> string
    return f"""..."""
```

Pure -> testable. Snapshot regression catch unintended drift.

---

## 9. Time handling -- careful!

Inserting current time into prompt = cache miss every second.

OC default: **timezone only**, agent calls `session_status` tool to get current time.

OH: full date (less cache-conscious, but session shorter so OK).

For new harness: **timezone in prompt, time via tool**.

---

## 10. Workspace context

Project-specific context **belongs in prompt**:

```
## Project context
- Name: Backend-customer
- Stack: Python + FastAPI + Postgres
- Repo: github.com/...
- Coding style: black, snake_case
```

Inject from `MEMORY.md`, `CLAUDE.md`, `AGENTS.md`. Capped size.

User can edit these files -> next turn prompt reflect.

---

## 11. Pattern phai theo

### PATTERN -- Stable head, volatile tail

Order matters for cache.

### PATTERN -- Cap injection

Bootstrap files capped per-file + total.

### PATTERN -- Pure builder

Testable, snapshot-able.

### PATTERN -- Document structure

Comment sections, version build code.

---

## 12. Anti-pattern

> WARNING -- Dump everything:
>
> "All project docs in prompt." 100K. Token cost spike.

> WARNING -- Mutable prompt section o head:
>
> Frequent edit -> cache loss.

> WARNING -- No structure:
>
> Prompt grow over time, unmaintainable, model behavior unpredictable.

---

## 13. Related

- [openclaw-three-layer-assembly](./openclaw-three-layer-assembly.md)
- [openharness-build-system-prompt](./openharness-build-system-prompt.md)
- [prompt-cache-design](./prompt-cache-design.md)
- [skill-pattern-pointer-not-content](./skill-pattern-pointer-not-content.md)
- [chapter 5 bootstrap-injection-pattern](../05-context-memory/bootstrap-injection-pattern.md)

---

## Source pins

- `oc/docs/concepts/system-prompt.md` -- OC structure
- `oh/src/openharness/prompts/system_prompt.py` -- OH build function
