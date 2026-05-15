# Skill Pattern -- Pointer Not Content

> **TL;DR**
>
> Skills = workflow markdown files. **List vao prompt** (pointer with name + description + path), khong inject **content**. Model `read_file(skill.md)` khi can. Pattern nay save token (~2K per skill saved per turn). Skill discovery o prompt = "co san khi can". Skill content loaded on-demand. OC va OH cung pattern, OC co thierdorghien hon (eligibility check, sizing budget per-agent).

---

## 1. Skill la gi?

Skill = procedural knowledge: "How to do X". Vidu:

- `write-pr-description` -- how to write good PR description
- `debug-stack-trace` -- step-by-step debugging
- `release-process` -- release checklist
- `customer-support-flow` -- handle customer ticket

Skill **khong** la tool (tool = action). Skill = guide ma model follow.

---

## 2. SKILL.md structure

```markdown
---
name: write-pr-description
description: Generate Conventional Commits PR descriptions for code changes
triggers: ["pr description", "commit message", "release notes"]
---

# Write PR Description Skill

## When to use

User asks for PR description, release notes, or commit message.

## Steps

1. Read changed files via `git diff`
2. Categorize: feat / fix / refactor / etc.
3. Write title `<type>: <short>`
4. Write body with:
   - What changed
   - Why
   - Breaking changes (if any)
5. Output as markdown ready to paste

## Examples

(provide sample input -> output)
```

Frontmatter (YAML) for metadata. Body for workflow.

---

## 3. Inject in prompt -- pointer only

```
## Available skills

<available_skills>
  <skill>
    <name>write-pr-description</name>
    <description>Generate Conventional Commits PR descriptions for code changes</description>
    <location>~/.openclaw/skills/write-pr-description/SKILL.md</location>
  </skill>
  <skill>
    <name>debug-stack-trace</name>
    <description>Step-by-step analyze and fix Python/Node stack traces</description>
    <location>~/.openclaw/skills/debug-stack-trace/SKILL.md</location>
  </skill>
</available_skills>
```

~100 char per skill in prompt.

Vs inject content: ~2K char per skill in prompt.

10 skills:
- Pointer: 1K char
- Content: 20K char

20x saving.

---

## 4. On-demand load

```
User: "Help me write a PR description"
Model: think -> matches trigger 'pr description'
Model: read_file("~/.openclaw/skills/write-pr-description/SKILL.md")
Tool: returns SKILL.md content (2K char)
Model: follow workflow steps -> output PR description
```

Model emit `read_file` tool call. Content goes into tool_result -> assistant context.

---

## 5. Discovery

```
~/.openclaw/skills/
  write-pr-description/
    SKILL.md
    examples/
  debug-stack-trace/
    SKILL.md
  customer-support-flow/
    SKILL.md
```

OC config:

```yaml
skills:
    sources:
        - ~/.openclaw/skills/   # global
        - ./skills/             # project
    limits:
        maxSkillsPromptChars: 4000
```

OH walk-up similar.

---

## 6. Eligibility gates (OC)

Not all skills available all the time:

```yaml
skills:
    - name: deploy-production
      eligibility:
          envs: ["production"]
          agents: ["devops-bot"]
          plugins: ["aws-deploy"]    # only if plugin enabled
```

Skill **filtered** before prompt list -> agent only sees applicable skills.

---

## 7. Size budget

Even pointer adds up:

| Skill count | Pointer total |
|-------------|---------------|
| 10 | ~1K char |
| 50 | ~5K char |
| 200 | ~20K char |

`maxSkillsPromptChars: 4000` -> ~40 skill maximum visible.

Beyond? Need search-like meta-tool (analog to `tool_search`).

---

## 8. Skill load tool

OC convention:

```python
read_file("~/.openclaw/skills/<name>/SKILL.md")
```

Or dedicated tool:

```python
load_skill(name="write-pr-description")
```

Same effect. Dedicated tool can:
- Validate name exists
- Track usage stats
- Apply size cap

---

## 9. Skill triggers vs description

Description = for model to decide if relevant.

Triggers = keywords for matching (less reliable for model, more for analytics).

Model primarily reads description.

```yaml
description: |
    Use this skill when:
    - User asks "write a PR description"
    - User asks "help me commit message"
    - Outputting release notes
```

Explicit "when to use" in description. Model can decide.

---

## 10. Skill content stability

Like tool description, skill description should be **stable**. Edit = prompt cache bust.

Practice: edit during release cycle, snapshot test prompt.

---

## 11. So sanh OC vs OH

| | OH | OC |
|-|----|----|
| Skill discovery | `oh/src/openharness/skills/loader.py` | Config + sources |
| Frontmatter | YAML (name, description, triggers) | YAML (same + eligibility) |
| Pointer inject | YES | YES |
| Content inject | NO | NO |
| Eligibility | Simple | Multi-axis (env, agent, plugin) |
| Size budget | Implicit | Explicit `maxSkillsPromptChars` |
| Load tool | `read_file` | `read_file` or dedicated |

Same pattern, OC more sophisticated.

---

## 12. Pattern phai theo

### PATTERN -- Pointer pattern strict

Never inject content.

### PATTERN -- Trigger keywords in description

Help model match.

### PATTERN -- Eligibility gate

Filter at build time. Don't dump everything.

### PATTERN -- Skill = workflow, tool = action

Don't mix. Skill describes; tool does.

---

## 13. Anti-pattern

> WARNING -- Inject skill content:
>
> 10 skill = 20K bloat. Pointer.

> WARNING -- Skill chua tool implementation:
>
> Skill is markdown for model to follow, not code. Tools are code.

> WARNING -- Single skill for everything:
>
> "Mega skill" with 50 workflows -> 10K char to read = wasted on small task. Decompose.

> WARNING -- Skill name with spaces / weird chars:
>
> Path issues. Stick to `[a-z0-9-]+`.

---

## 14. Related

- [concept-system-prompt](./concept-system-prompt.md)
- [openclaw-stable-volatile-boundary](./openclaw-stable-volatile-boundary.md)
- [chapter 4 tool-search-meta-tool](../04-tool-management/tool-search-meta-tool.md) -- similar pattern
- [chapter 5 bootstrap-injection-pattern](../05-context-memory/bootstrap-injection-pattern.md)

---

## Source pins

- `oc/docs/concepts/system-prompt.md:246-271` -- skill section
- `oh/src/openharness/skills/loader.py` -- loader
- `oh/src/openharness/skills/registry.py` -- registry
