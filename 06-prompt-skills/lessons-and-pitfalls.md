# Prompt & Skills -- Lessons & Pitfalls

> **TL;DR**
>
> 10 lesson + 8 pitfall ve thiet ke system prompt va skill cua OC/OH. Mental model: prompt = code (testable, version-controlled, reviewed); stable head vs volatile tail (cache friendly); skill = pointer not content (token saving); pure renderer (deterministic test); time = tool not prompt (cache stable).

---

## 1. 10 Lessons

### Lesson 1 -- Prompt la code

Treat prompt as artifact. Version control, PR review, test.

### Lesson 2 -- Pure renderer

`build_prompt(inputs) -> string`. No I/O inside. Test snapshot.

### Lesson 3 -- Stable head, volatile tail

Cache boundary key to cost. Bigger prompt -> bigger save.

### Lesson 4 -- Time via tool

Insert TZ only. `get_time` tool when needed. Save cache.

### Lesson 5 -- Skill = pointer

Token saving 20x. Workflow on-demand via `read_file`.

### Lesson 6 -- Bootstrap file per concern

Don't merge AGENTS+SOUL+USER+MEMORY into 1 file. Tach.

### Lesson 7 -- Cap aggressively

`bootstrapMaxChars` per file + `bootstrapTotalMaxChars` total. Force discipline.

### Lesson 8 -- Provider contribute via slots

Plugin chen vao named section, khong replace prompt. Bao ton intent core.

### Lesson 9 -- Snapshot test when > 7 sections

Diff catch regression. Mandatory for complex prompt.

### Lesson 10 -- Iterate prompt with benchmark

Change prompt = run behavior test = compare. Don't gut-feeling.

---

## 2. 8 Pitfalls

### Pitfall 1 -- Time in stable section

Cache miss every minute/hour/day. TZ only.

### Pitfall 2 -- Dynamic data in stable

Per-user info, session ID, etc. Cache miss per user.

### Pitfall 3 -- Inject skill content

10K bloat. Pointer only.

### Pitfall 4 -- Single mega prompt file

Hard to edit, review. Tach.

### Pitfall 5 -- I/O in renderer

Test become flaky. Pure.

### Pitfall 6 -- No size cap

Prompt grow over time. Cost spike.

### Pitfall 7 -- Plugin replace entire prompt

Lose intent. Named slot contribute.

### Pitfall 8 -- Forget snapshot

Subtle render shift go silent.

---

## 3. Self-audit checklist

Before merge prompt change:

- [ ] Pure renderer (no I/O)
- [ ] Tested (snapshot or assertion)
- [ ] Stable section actually stable?
- [ ] No time / dynamic in stable
- [ ] Skill content not injected
- [ ] Bootstrap files cap respected
- [ ] Time via tool not prompt
- [ ] Provider contribute via slot
- [ ] Documented sections
- [ ] Cache hit measured

---

## 4. PR review questions

1. What sections affected? Stable or volatile?
2. Cache impact?
3. Snapshot updated?
4. Behavior test run?
5. Token budget impact?
6. User-facing change in tone / output?
7. Skill/tool list affected?
8. Bootstrap file size delta?

---

## 5. Mental model

```
PROMPT = INPUTS x RENDER

INPUTS:
  agent_config       <- per-agent, slow change
  env                <- runtime
  bootstrap_files    <- curated, slow change
  skills (list)      <- registered, slow change
  tools (specs)      <- registered, slow change

RENDER:
  pure function
  ordering: stable -> volatile
  cap: total < 20K char
  output: prompt string

CACHE:
  stable bytes hash -> cache key
  edit -> bust
  measure: cache_read_input_tokens
```

---

## 6. Buildable MVP

For tu build harness:

1. `_BASE_SYSTEM_PROMPT` constant (200 lines)
2. `_format_environment_section()` (50 lines)
3. `build_system_prompt(custom_prompt, env, cwd)` (10 lines)
4. `load_bootstrap_files(cwd)` (walk-up discovery, 30 lines)
5. `render_skill_list(registry)` (20 lines)
6. Wrap all: `build_full_prompt(...)` -> string

~300 lines. Add cache boundary later when needed.

---

## 7. Common debug

| Symptom | Cause | Fix |
|---------|-------|-----|
| Agent generic / not project-aware | Bootstrap not injected | Check walk-up / config |
| Agent ignore project rules | CLAUDE.md / MEMORY.md not loaded | Check inject path |
| Cache hit always 0% | Time in stable section | Move time to tool / TZ only |
| Slow response 1st turn | Cache miss + write penalty | Expected, faster after |
| Prompt grow over time | No cap | Add `bootstrapMaxChars` |
| Skill not invoked | Trigger keywords missing in description | Update description |

---

## 8. Related

- All notes in 06-prompt-skills/
- [chapter 4 prompt-cache-impact](../04-tool-management/prompt-cache-impact.md)
- [chapter 5 bootstrap-injection-pattern](../05-context-memory/bootstrap-injection-pattern.md)
- [chapter 11 minimal-harness](../11-rebuild-blueprint/minimal-harness-300-loc.md)
- [chapter 12 ADR](../12-design-decisions/index.md)
- [chapter 13 anti-patterns](../13-anti-patterns/index.md)

---

## Source pins

- All sub-notes
