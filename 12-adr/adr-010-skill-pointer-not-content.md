# ADR-010 -- Skill Pointer Not Content

## Status

Accepted.

## Context

Skills = procedural knowledge ("how to do X"). Could:

A. Inject full skill content into prompt
B. Inject only metadata (name + description + path), load content on demand

10 skills * 5K chars each = 50K chars in prompt = 12.5K tokens per turn. Expensive.

## Decision

**List skills as metadata in prompt. Agent reads full skill via tool when needed.**

```
Available skills:
- /test-runner -- Run tests and analyze failures. Path: skills/test-runner/SKILL.md
- /debug-fly -- Debug Fly.io deployment. Path: skills/debug-fly/SKILL.md
...
```

Agent decides "I need /test-runner" -> calls `read_file("skills/test-runner/SKILL.md")` -> reads.

## Consequences

### Positive

- Cost: 10 skills x 200 chars metadata = 2K chars per turn vs 50K
- ~20x cheaper
- Easier to add skills (no prompt rewrite)
- Skills can be huge (multi-page workflows)

### Negative

- Extra turn for skill load (latency)
- Agent might forget to consult skill
- Skill must be self-contained (no shared context)

### Mitigation

- Strong system prompt: "Before complex tasks, check available skills"
- Index of skills includes when-to-use trigger phrases

## Alternatives considered

- **Full content always**: token cost. Rejected.
- **Pre-select 1-2 skills**: human friction. Rejected.
- **RAG over skill content**: complex. Rejected for now.

## Skill file location

Project: `.cursor/skills/<slug>/SKILL.md`

Or global: `~/.cursor/skills/<slug>/SKILL.md`

Resolved by skill-name -> file-path mapping table built at startup.

## Source pins

- `oc/src/prompts/sections/skills.ts`
- `oh/src/skills/discovery.py`
- See [chapter 6 skill-pattern-pointer-not-content](../06-prompt-skills/skill-pattern-pointer-not-content.md)
