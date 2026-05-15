# OpenClaw -- Prompt Snapshot Tests

> **TL;DR**
>
> OC chay **snapshot regression test** cho prompt builder: input fixture (agent config, channel, skills) -> output expected (text). `pnpm prompt:snapshots:gen` (regenerate) va `pnpm prompt:snapshots:check` (compare). Cover multi scenarios: Telegram direct, Discord group, heartbeat, brand-new workspace. Pattern nay = **only way** de bao ve prompt drift trong codebase to. Khong snapshot = silent regression.

---

## 1. Why snapshot?

System prompt build phuc tap:
- Many input source (config, files, runtime)
- Multi section
- Conditional logic (heartbeat on/off, channel-specific)
- Plugin contribute

Manual review every change = miss.

Snapshot = diff catch.

---

## 2. Setup

```
test/fixtures/agents/prompt-snapshots/
  codex-runtime-happy-path/
    input.json
    output.txt
  codex-runtime-telegram-direct/
    input.json
    output.txt
  codex-runtime-discord-group/
    input.json
    output.txt
  codex-runtime-heartbeat/
    input.json
    output.txt
  codex-runtime-brand-new/
    input.json
    output.txt
  ...
```

Each fixture = scenario.

---

## 3. Fixture content

`input.json`:

```json
{
    "agent": {
        "id": "codex-runtime",
        "bootstrap": ["AGENTS.md", "SOUL.md", "MEMORY.md"]
    },
    "channel": {
        "kind": "telegram",
        "peer": {"kind": "direct", "id": "+15551234567"}
    },
    "skills": [
        {"name": "write-pr-description", "description": "..."}
    ],
    "workspace": "/home/user/proj",
    "sandbox": false,
    "tools": [...],
    "memory": "...",
    "ts": "2025-01-15T10:00:00Z"
}
```

Stable, version-controlled, hash-reproducible.

`output.txt`: full rendered prompt text.

---

## 4. Run test

```bash
pnpm prompt:snapshots:check
```

Internally:

```typescript
for fixture in fixtures:
    actual = buildAgentSystemPrompt(fixture.input)
    if actual !== fixture.expected:
        diff(actual, fixture.expected)
        fail
```

Test fail -> CI break -> dev investigate.

---

## 5. Regenerate

When intentional change:

```bash
pnpm prompt:snapshots:gen
```

Re-renders all fixtures, overwrites expected. Dev review diff, commit.

PR review:
- Code change + snapshot change in same PR
- Reviewer audits prompt diff

---

## 6. Coverage matrix

Fixtures should cover:

| Dimension | Variants |
|-----------|----------|
| Channel | telegram, discord, slack, web, CLI |
| Peer kind | direct, group, channel |
| Heartbeat | on, off |
| Sandbox | enabled, disabled, Docker |
| Memory | empty, populated |
| Skills | none, few, many |
| Bootstrap | brand-new, established |
| Mode | full, minimal, none |

Each unique combination = fixture. ~20-50 fixtures typical.

---

## 7. Output format

Snapshot file readable:

```
=== System prompt ===

You are codex-runtime, ...

## Tooling
- read_file: ...
- write_file: ...

## Workspace
- Root: /home/user/proj
- Sandbox: disabled

<!-- CACHE_BOUNDARY -->

## Channel
Telegram direct chat with +15551234567

## Runtime
- Heartbeat: off
- Current TZ: UTC+7
```

Diff-friendly: line-by-line, structured.

---

## 8. When test fail

```
FAIL: codex-runtime-telegram-direct
  Line 42:
    expected: "## Reactions"
    actual:   "## Emoji reactions"

  This indicates renamed section.
  - If intentional: run `pnpm prompt:snapshots:gen`
  - If accidental: revert change
```

Clear error message guides dev.

---

## 9. Anti-pattern

> WARNING -- Skip snapshot:
>
> "Just review code." Misses subtle render shift.

> WARNING -- Auto-regenerate on fail:
>
> Defeat purpose. Snapshot become noop.

> WARNING -- Fixture not version-controlled:
>
> Git ignore -- can't track drift.

> WARNING -- Only happy-path fixture:
>
> Edge case (no memory, no skills, all sandboxed) miss bugs.

---

## 10. So sanh OH

OH **khong** snapshot test for prompt builder. Smaller surface, less complex. Unit test on individual section render OK.

```python
def test_environment_section():
    env = EnvInfo(os="linux", cwd="/tmp", ...)
    section = _format_environment_section(env)
    assert "OS: linux" in section
    assert "Working directory: /tmp" in section
```

OK for OH. OC complex -> need snapshot.

---

## 11. Maintain culture

PR convention:

```
PR: Add memory citation mode

- Updated `resolveAgentSystemPromptConfig` to handle citation_mode
- Regenerated 12 snapshots
- Reviewer: verify snapshot diff shows citation in expected sections
```

Snapshots = first-class artifact, reviewed like code.

---

## 12. Pattern phai theo

### PATTERN -- Snapshot per scenario

Not per function. Cover end-to-end prompt.

### PATTERN -- Easy regen

Single command. Don't make it laborious.

### PATTERN -- Review diff visible

CI comment "Prompt diff in this PR: ..." with link.

---

## 13. Related

- [openclaw-three-layer-assembly](./openclaw-three-layer-assembly.md) -- testable layer
- [openclaw-bootstrap-files](./openclaw-bootstrap-files.md)
- [chapter 12 ADR-prompt-snapshot](../12-design-decisions/adr-12-prompt-snapshot.md)

---

## Source pins

- `oc/docs/concepts/system-prompt.md:137-165` -- snapshot description
- `test/fixtures/agents/prompt-snapshots/` -- directory
