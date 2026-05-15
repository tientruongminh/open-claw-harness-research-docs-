# OpenClaw -- Bootstrap Files Inject

> **TL;DR**
>
> OC inject 7+ file vao "Project Context" section: **AGENTS.md, SOUL.md, TOOLS.md, IDENTITY.md, USER.md, HEARTBEAT.md** (if enabled), **BOOTSTRAP.md** (workspace brand-new), **MEMORY.md** (if present). Cap per-file va total. Each file has specific role: AGENTS = identity, SOUL = personality, TOOLS = doc overlay, USER = user info, MEMORY = facts. Tach the nay = concern separation, file-specific edit, easier review.

---

## 1. Files & purpose

`oc/docs/concepts/system-prompt.md:168-178`:

| File | Purpose | Auto-inject? |
|------|---------|--------------|
| `AGENTS.md` | Agent identity, behavior rules | YES |
| `SOUL.md` | Personality, values, tone | YES |
| `TOOLS.md` | Tool conventions, overlay docs | YES (if exists) |
| `IDENTITY.md` | Identity-specific instructions | YES (if exists) |
| `USER.md` | User profile / preferences | YES (if exists) |
| `HEARTBEAT.md` | Heartbeat mode instructions | YES if heartbeats enabled |
| `BOOTSTRAP.md` | First-time setup workspace | YES (workspace brand-new only) |
| `MEMORY.md` | Facts learned over time | YES if present |

---

## 2. Why split?

Vi sao khong 1 file?

| Concern | File |
|---------|------|
| What is the agent? | AGENTS.md |
| How does it feel? | SOUL.md |
| What tools? | TOOLS.md |
| Who is the user? | USER.md |
| What does it remember? | MEMORY.md |

Tach -> edit specific concern without diff noise.

OC convention: each file ~0.5-2K char. Total cap 10K.

---

## 3. Discovery

OC config explicit (per-agent):

```yaml
agent:
    id: customer-bot
    bootstrap:
        files:
            - AGENTS.md
            - SOUL.md
            - USER.md
            # explicit list
```

OR convention-discover all in agent dir.

---

## 4. Order

Stable section order (cache-friendly):

```
1. Identity (built from AGENTS.md + IDENTITY.md)
2. SOUL (from SOUL.md)
3. Tooling (from TOOLS.md)
4. User profile (from USER.md)
5. MEMORY (curated)
6. [BOOTSTRAP.md if new workspace, else omit]
```

Identity / SOUL first -- agent character. Tools next -- capability. User then memory -- specifics.

---

## 5. Each file structure

### AGENTS.md

```markdown
# Agent: Customer Bot

## Role
Help customers with billing.

## Rules
1. Never give refund > $100 without approval
2. Reply in user's language
3. Escalate to human if frustrated

## Capabilities
- Look up account
- Check order status
- Process refunds
```

### SOUL.md

```markdown
# Soul

Tone: warm, professional
Personality: empathetic, patient
Values: honesty, efficiency
Don't: emoji, jargon, hype
Do: clear explanations, follow-through
```

### TOOLS.md

```markdown
# Tools overlay

## get_order_status
- Always confirm order ID with user before lookup
- If status is "shipped", suggest tracking link

## process_refund
- Always quote amount in user's local currency
```

Overlay = extra rules on top of tool description.

### USER.md

```markdown
# User profile

Active user this session:
- Name: Alice
- Customer since: 2020
- Tier: Gold
- Preferred language: Vietnamese
```

Renders from user DB at session start.

### MEMORY.md

```markdown
# Memory

(Facts curated over time)

## User
- Email: alice@example.com
- Timezone: GMT+7
```

---

## 6. Cap per file

```yaml
bootstrap:
    files:
        - file: AGENTS.md
          maxChars: 2000
        - file: SOUL.md
          maxChars: 1000
        - file: USER.md
          maxChars: 1000
```

Default total = `bootstrapTotalMaxChars: 10000`.

Truncate (tail) when exceeded. Log warning.

---

## 7. New workspace bootstrap

`BOOTSTRAP.md` injected **only** when workspace is brand-new (no other Memory yet).

Contains onboarding instructions: "Welcome! To get started, run these commands..."

After first session, agent learns context -> BOOTSTRAP.md omitted next sessions.

---

## 8. Heartbeat-specific

`HEARTBEAT.md` injected ONLY when heartbeats enabled. Contains:

```markdown
# Heartbeat mode

You will receive periodic "heartbeat" pings.
Respond if there's pending action; otherwise stay silent.
Use `silence` directive when nothing to say.
```

Inject heartbeats teaching only when feature on.

---

## 9. Snapshot test fixtures

Each combination = fixture:

```
test/fixtures/agents/prompt-snapshots/
  codex-runtime-happy-path/
    input.json   <- agent + channel + bootstrap files
    output.txt   <- expected prompt
  codex-runtime-heartbeat/
    ...
  codex-runtime-new-workspace/
    ...
```

`pnpm prompt:snapshots:check` -> diff -> CI fail if drift.

---

## 10. So sanh OH

OH discover by walk-up:

| File | OC | OH |
|------|-----|-----|
| AGENTS.md | YES | YES (walk-up) |
| MEMORY.md | YES | YES |
| CLAUDE.md | -- | YES (walk-up) |
| SOUL.md | YES | NO (not convention) |
| TOOLS.md | YES (overlay) | NO |
| USER.md | YES | NO (less multi-user) |

OC structured for production multi-agent. OH lean for solo dev.

---

## 11. Pattern phai theo

### PATTERN -- File per concern

Don't merge into 1 super-file. Separate.

### PATTERN -- Cap per file

Force discipline. Reject growing.

### PATTERN -- Snapshot test all combinations

Empty memory + bootstrap + heartbeat + ... Cover.

---

## 12. Anti-pattern

> WARNING -- 1 megafile:
>
> Hard to find what to edit. Edit AGENTS.md = scroll through 5K char.

> WARNING -- Forget cap:
>
> Grow over time, system prompt 30K, token cost spike.

> WARNING -- Inject user data with secrets:
>
> USER.md "API key: ..." -- leak risk if prompt logged.

---

## 13. Related

- [openclaw-three-layer-assembly](./openclaw-three-layer-assembly.md)
- [openclaw-snapshot-tests](./openclaw-snapshot-tests.md)
- [chapter 5 bootstrap-injection-pattern](../05-context-memory/bootstrap-injection-pattern.md)

---

## Source pins

- `oc/docs/concepts/system-prompt.md:168-178` -- files list
- `oc/docs/concepts/agent.md` -- agent config
