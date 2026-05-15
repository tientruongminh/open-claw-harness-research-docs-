# OpenClaw -- Prompt Modes: full / minimal / none

> **TL;DR**
>
> OC ho tro 3 prompt mode: **`full`** (default, all sections), **`minimal`** (omit Memory Recall, Self-Update, Model Aliases, User Identity, Output Directives, Messaging, Silent Replies, Heartbeats), **`none`** (only base identity line). Sub-agent dung `minimal` de giam token cost. Mode = runtime decision tu agent config + adapter. Pattern nay = pragmatic scaling: light context cho sub-task, full context cho main agent.

---

## 1. 3 mode

`oc/docs/concepts/system-prompt.md:114-128`:

| Mode | Use case | Sections included |
|------|----------|-------------------|
| `full` | Main agent | All 14+ sections |
| `minimal` | Sub-agent | Core only -- skip 8+ optional |
| `none` | Special task | Just "You are X" |

---

## 2. `minimal` omits

`minimal` skip:

| Section | Why skip |
|---------|----------|
| Memory Recall | Sub-agent doesn't need user memory |
| OpenClaw Self-Update | No control plane for sub-agent |
| Model Aliases | Inherit from caller |
| User Identity | Sub-agent task-focused, not user-facing |
| Assistant Output Directives | Caller will format |
| Messaging | Sub-agent talks back to coordinator, not channel |
| Silent Replies | Same reason |
| Heartbeats | Sub-agent short-lived |

Saved ~5-10K token. Sub-agent run ~10x cheaper.

---

## 3. `none` -- only identity

```
You are <Sub-agent Name>.
```

That's it. ~30 char.

Use case: tool-like sub-agent that does 1 thing (translate, classify, etc.). Full system prompt overkill.

---

## 4. Set mode

```yaml
agent:
    id: translator-sub
    promptMode: minimal       # or "none"
    parentAgent: customer-bot
```

OR dynamic in spawn call:

```typescript
api.spawnSubAgent({
    agentId: "translator-sub",
    promptMode: "none",       # override
    task: "Translate this paragraph to Vietnamese",
});
```

---

## 5. When to use which

Decision matrix:

| Sub-agent task | Mode |
|----------------|------|
| Multi-turn conversation | `full` |
| Multi-step planning | `full` or `minimal` |
| Specific narrow task | `minimal` |
| Single-turn translate / classify | `none` |
| Tool wrapper | `none` |

Default `minimal` for sub-agent. Promote to `full` when sub-agent needs context.

---

## 6. Cost impact

| Mode | Token cost / call |
|------|-------------------|
| `full` | ~10-20K |
| `minimal` | ~3-5K |
| `none` | ~50 |

For coordinator spawning 10 sub-agents per session: `none` save $5+ per session.

---

## 7. So sanh OH

OH **khong** mode. Always full prompt. Sub-agent (via swarm/coordinator) shares same prompt builder.

For OH:
- Main agent: build_system_prompt(custom_prompt=None) -> base prompt
- Sub-agent: build_system_prompt(custom_prompt="task-specific") -> override base entirely

OH `custom_prompt` is like OC `none` mode -- replace, not slot.

---

## 8. Test fixtures per mode

OC snapshot tests cover:

```
codex-runtime-happy-path-full
codex-runtime-sub-agent-minimal
codex-runtime-tool-none
```

Each mode has its own expected output.

---

## 9. Pattern phai theo

### PATTERN -- Default mode by agent role

Main agent = `full`. Sub-agent = `minimal` or `none`.

### PATTERN -- Mode in adapter, not in renderer

Layer 3 (runtime adapter) decides mode based on context. Layer 1 (renderer) accepts mode as param, conditional render.

### PATTERN -- Reuse base identity across modes

Even `none` has identity line. Identity is invariant.

---

## 10. Anti-pattern

> WARNING -- Sub-agent in full mode:
>
> 10K token, 10 spawns = 100K wasted token. Minimal at minimum.

> WARNING -- None mode for stateful task:
>
> Sub-agent doesn't know project context. Wrong tool, wrong output.

> WARNING -- Custom mode per ad-hoc:
>
> `mode: 'kinda-full-but-no-heartbeat'` -- combinatorial explosion. Stick to 3 modes.

---

## 11. Related

- [openclaw-three-layer-assembly](./openclaw-three-layer-assembly.md)
- [chapter 8 sub-agent-coordinator](../08-multi-agent-sessions/sub-agent-coordinator.md)
- [chapter 8 swarm-pattern](../08-multi-agent-sessions/swarm-pattern.md)

---

## Source pins

- `oc/docs/concepts/system-prompt.md:114-128`
- `oc/docs/concepts/multi-agent.md`
