# OpenClaw -- Prompt Cache Boundary

> **TL;DR**
>
> OC giu **stable prefix** o tren cache boundary (cache-hittable) va **volatile suffix** duoi cache boundary (always rebuild). Stable: Project Context, MEMORY.md, Identity, Tool specs. Volatile: Channel UI guidance, Messaging hints, Voice, Group Chat Context, Reactions, Heartbeats, Runtime, Date/Time. Doi 1 section stable -> bust cache toan bo. Day la chi tiet tinh te nhat cua OC, save 50-90% input cost cho session lon.

---

## 1. Cache boundary o dau?

`oc/docs/concepts/system-prompt.md:71-79`:

> "OpenClaw keeps **large stable content**, including Project Context, **above the internal prompt cache boundary**. Volatile channel/session sections such as Control UI embed guidance, Messaging, Voice, Group Chat Context, Reactions, Heartbeats, and Runtime are **appended below that boundary** so local backends with prefix caches can reuse the stable workspace prefix across channel turns."

So do:

```
SYSTEM PROMPT
+---------------------------+
| STABLE PREFIX             |
| - Identity                |
| - Tooling                 |
| - Execution Bias          |
| - Safety                  |
| - Skills (list)           |
| - Workspace bootstrap     |
| - MEMORY.md               |
+---------------------------+
| === CACHE BOUNDARY ===    |  <- Anthropic prompt_caching cache_control here
+---------------------------+
| VOLATILE SUFFIX           |
| - Channel UI guidance     |
| - Messaging hints         |
| - Voice                   |
| - Group Chat Context      |
| - Reactions               |
| - Heartbeats              |
| - Runtime                 |
| - Current Date (TZ only)  |
+---------------------------+
```

---

## 2. Cache control technicalia

Anthropic API `cache_control`:

```json
{
    "messages": [
        {
            "role": "system",
            "content": [
                {"type": "text", "text": "<stable head>", "cache_control": {"type": "ephemeral"}},
                {"type": "text", "text": "<volatile tail>"}
            ]
        }
    ]
}
```

Marker `cache_control` tells Anthropic: cache up to here.

OC build prompt with marker positioned at boundary.

---

## 3. Sections stable

Why these sections stable?

| Section | Rationale stable |
|---------|------------------|
| Identity | Set at agent creation, rarely changes |
| Tooling | Tool list registered at startup |
| Execution Bias | Hard-coded principles |
| Safety | Hard-coded rules |
| Skills (list, not content) | Skills registered at startup |
| Workspace bootstrap | Files curated, infrequent edit |
| MEMORY.md | Edited via tool, low frequency |

Edit any of these mid-session = bust cache, expensive.

---

## 4. Sections volatile

Why these volatile?

| Section | Why volatile |
|---------|--------------|
| Channel UI | Different per channel (CLI, web, Slack) |
| Messaging hints | Channel-specific quirks |
| Voice | Per voice session |
| Group Chat Context | Other speakers / readers list changes |
| Reactions | Available reaction emoji per channel |
| Heartbeats | Heartbeat metadata changes |
| Runtime | Current state (cwd, mode) |
| Date (TZ only) | Timezone stable but ... |

These rebuild per turn. OK -- they're small (1-3K) so cost is low.

---

## 5. Time -- subtle handling

`oc/docs/concepts/system-prompt.md:230-235`:

> "To keep the prompt cache-stable, it now only includes the **time zone** (no dynamic clock or time format). Use `session_status` when the agent needs the current time."

If full date in prompt -> changes every day at midnight = cache miss.

Solution: timezone only ("UTC+7") -- stable until user travels. Time via tool `session_status`.

---

## 6. Cost analysis

Anthropic prompt caching:

- Cache write: same price as input (one-time)
- Cache read: ~10% of input price

Session 50 turns, 10K stable + 3K volatile:

### Without caching:
- 50 * 13K = 650K input tokens = $1.95 (Sonnet @ $3/M)

### With caching:
- 1st turn: 13K full = $0.039
- 49 turns: 10K cached + 3K volatile = $0.0093 each = $0.46 total
- Total: $0.50

**Save ~75%**.

---

## 7. Building boundary in code

```typescript
function buildPrompt(input): string {
    const stable = [
        renderIdentity(input.agent),
        renderTooling(input.tools),
        renderExecutionBias(),
        renderSafety(),
        renderSkillsList(input.skills),
        renderWorkspaceBootstrap(input.bootstrap),
        renderMemory(input.memory),
    ].join("\n\n");

    const volatile = [
        renderChannelGuidance(input.channel),
        renderMessaging(input.messaging),
        renderRuntime(input.runtime),
        renderTimezone(input.timezone),
    ].join("\n\n");

    return `${stable}\n\n<!-- CACHE_BOUNDARY -->\n\n${volatile}`;
}
```

Marker comment, then runtime split when sending to API.

---

## 8. Skills list vs content

CRUCIAL: skills are **listed** in stable section but **content** is on-demand.

```
[stable]
## Skills
- write-pr-description -- generates PR descriptions
- debug-stack-trace -- analyzes stack traces
...

[Not in prompt]
The actual workflow markdown lives in skill files; agent reads via tool.
```

Inject content per turn = bust cache + bloat. List only.

---

## 9. Trade-off

| Approach | Cache hit | Cost |
|----------|-----------|------|
| No boundary | 0% | Full price every turn |
| Boundary, stable curated | 90% | ~25% original |
| Boundary, but stable changes often | 50% | ~60% original |

Discipline matter. Keep stable truly stable.

---

## 10. Anti-pattern

> WARNING -- Edit stable section mid-session:
>
> "Just append this to system prompt." Cache busted.

> WARNING -- Include user-specific data in stable:
>
> Per-user prompt = per-user cache key = no sharing.

> WARNING -- Time in stable:
>
> Bust every day. Move to volatile or via tool.

---

## 11. So sanh OH

OH **khong** explicit boundary. Prompt smaller (~3-5K) -> less to cache anyway.

When OH grow features -> need boundary.

---

## 12. Pattern phai theo

### PATTERN -- Stable section ban-curate

Edit only with PR review. Document changes.

### PATTERN -- Time + dynamic via tool

Out of prompt. Tool fetch on demand.

### PATTERN -- Measure cache hit

API response has `cache_read_input_tokens`. Track.

---

## 13. Related

- [concept-system-prompt](./concept-system-prompt.md)
- [openclaw-three-layer-assembly](./openclaw-three-layer-assembly.md)
- [prompt-cache-design](./prompt-cache-design.md)
- [chapter 4 prompt-cache-impact](../04-tool-management/prompt-cache-impact.md)

---

## Source pins

- `oc/docs/concepts/system-prompt.md:71-79` -- boundary description
- `oc/docs/concepts/system-prompt.md:230-235` -- time handling
- Anthropic prompt caching docs
