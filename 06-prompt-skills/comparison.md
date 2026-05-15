# Prompt & Skills -- OC vs OH Comparison

> **TL;DR**
>
> OC va OH cung "pure render + skill list" philosophy nhung muc complexity khac han: OC 14+ section + cache boundary + 3 mode + 8 bootstrap files + snapshot tests; OH 7 base section + env + 2-3 bootstrap files. OC built for multi-channel multi-agent production; OH for CLI single-user dev. Borrow: cache boundary critical for cost; pointer-not-content skill universal; snapshot test when complexity > 7 sections.

---

## 1. Bang so sanh

| Khia canh | OH | OC |
|-----------|-----|-----|
| Function topology | 1 `build_system_prompt` | 3 layer (build / resolve / gather) |
| Section count | 7 base + env | 14+ |
| Cache boundary | Implicit | Explicit (cache_control marker) |
| Mode | 1 (`custom_prompt`) | 3 (`full`/`minimal`/`none`) |
| Bootstrap files | 2-3 (CLAUDE.md, AGENTS.md, MEMORY.md) | 8 (AGENTS, SOUL, TOOLS, IDENTITY, USER, HEARTBEAT, BOOTSTRAP, MEMORY) |
| Discovery | Walk-up tree | Config explicit |
| Per-agent customization | `custom_prompt` override | Config resolution |
| Provider contribute | `custom_prompt` total replace | Named slots + prefix/suffix |
| Time handling | Full date (cache-miss daily) | Timezone only (cache-stable) |
| Snapshot tests | Unit tests | Fixture-based snapshot |
| Skill loading | Pointer | Pointer + eligibility |
| Size cap | Soft | Explicit (`maxSkillsPromptChars`, `bootstrapTotalMaxChars`) |
| Plugin contribute | KHONG (single binary) | YES (named sections) |

---

## 2. Section comparison

### OH base prompt (7 sections)

```
1. Identity
2. IMPORTANT (safety)
3. System (4 principles)
4. Doing tasks (8 SWE rules)
5. Executing actions (reversibility)
6. Using tools (preference)
7. Tone and style
```

Compact, opinionated.

### OC stable prefix (above boundary)

```
- Identity
- Tooling
- Execution Bias
- Safety
- Skills (list)
- OpenClaw Control / Self-Update
- Workspace
- Documentation
- Workspace Files (bootstrap)
- Sandbox (if enabled)
- Memory recall
- Reasoning level
```

### OC volatile suffix (below boundary)

```
- Channel UI guidance
- Messaging
- Voice
- Group Chat Context
- Reactions
- Heartbeats
- Runtime
- Current Date (TZ)
- Assistant Output Directives
```

OC granular: 12+ stable section, 9+ volatile.

---

## 3. Cache awareness

OC: explicit boundary placement.

```typescript
const stable = renderStable(input);
const volatile = renderVolatile(input);
return `${stable}<CACHE_BOUNDARY>${volatile}`;
```

When sending to API, split, attach cache_control to stable part.

OH: implicit. Send entire prompt. Anthropic auto-cache based on prefix hash.

Result: OC cache hit ~90% on session level. OH cache hit ~60-70% (prompt smaller, harder to cache aggressively).

---

## 4. Bootstrap file philosophy

### OH (lean)

3 files max:
- `MEMORY.md` -- facts
- `AGENTS.md` -- identity
- `CLAUDE.md` -- project rules

Discovery walk-up. Each file ~1-3K char.

### OC (structured)

8 files, each specific:
- `AGENTS.md` -- role / capabilities
- `SOUL.md` -- personality / tone
- `TOOLS.md` -- tool overlay
- `IDENTITY.md` -- identity-specific
- `USER.md` -- per-user profile
- `HEARTBEAT.md` -- heartbeat-only
- `BOOTSTRAP.md` -- first-time
- `MEMORY.md` -- facts

Granular concern separation. Easier to edit, review.

---

## 5. Skill pattern -- same!

Both use **pointer not content**:

```
<available_skills>
  <skill>
    <name>...</name>
    <description>...</description>
    <location>...</location>
  </skill>
</available_skills>
```

Model `read_file` skill on demand.

Difference: OC eligibility gate (env, agent, plugin); OH simpler list.

---

## 6. Snapshot test

### OC: structured fixtures

```
test/fixtures/agents/prompt-snapshots/
  scenario-1/
    input.json
    output.txt
  scenario-2/
    ...
```

`pnpm prompt:snapshots:gen`, `pnpm prompt:snapshots:check`.

### OH: unit test

```python
def test_base_prompt_includes_identity():
    prompt = build_system_prompt(env=fake_env)
    assert "autonomous coding agent" in prompt
```

OH compact enough to test by assertion. OC complex enough to need snapshot.

---

## 7. Mode

### OH: 1 mode + override

```python
build_system_prompt(custom_prompt="...")  # override base entirely
```

Equivalent to OC `minimal` if `custom_prompt` short.

### OC: 3 mode

```yaml
agent:
    promptMode: minimal       # or full / none
```

OC mode aware: per-section conditional render.

---

## 8. When to adopt which?

### Adopt OC pattern when:

- Multi-channel (Slack + Discord + Web)
- Multi-agent (router + specialists)
- Production cost matters (cache critical)
- Plugin ecosystem
- Snapshot regression important

### Adopt OH pattern when:

- 1 user, 1 channel
- Local dev
- Simple agent
- Iteration speed > caching

---

## 9. Hybrid (Amoiq)

For Amoiq, server-side multi-tenant:

| Borrow OH | Borrow OC |
|-----------|-----------|
| `build_system_prompt` simple func | Cache boundary explicit |
| Walk-up CLAUDE.md discovery | 3-mode (full/minimal/none) |
| 7-section base | Snapshot tests |
| Pure renderer | Per-agent config resolve |

Build hybrid:
- Function topology: OC 3-layer
- Boundary: OC explicit
- Bootstrap: OH walk-up
- Mode: OC 3-mode
- Skill: same pattern (pointer)

---

## 10. Pattern -- Shared

Both respect:

1. Pure renderer (no I/O in render)
2. Pointer skill, on-demand content
3. Cap bootstrap aggressively
4. Time = tool, not prompt
5. Schema for tool specs

Universal across harness designs.

---

## 11. Pattern -- Different

OC has but OH doesn't:

- Explicit cache boundary
- 3-mode
- 8 bootstrap files
- Plugin contribute slots
- Snapshot regression
- Per-agent config resolution

These accumulate with scale (channels, agents, tenants).

---

## 12. Related

- All notes in 06-prompt-skills/
- [concept-system-prompt](./concept-system-prompt.md)
- [chapter 2 side-by-side](../02-overview/side-by-side.md)

---

## Source pins

- All sub-notes
- `oh/src/openharness/prompts/system_prompt.py`
- `oc/docs/concepts/system-prompt.md`
