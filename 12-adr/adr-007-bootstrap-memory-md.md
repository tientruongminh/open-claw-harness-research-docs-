# ADR-007 -- Bootstrap MEMORY.md Injection

## Status

Accepted (both OC and OH).

## Context

Some facts must always be remembered:

- Project tech stack ("uses pytest, not unittest")
- User preferences ("prefers Vietnamese for documentation")
- Domain rules ("orders >$1000 require manager approval")

Two approaches:

A. Inject into system prompt every turn (high cost, guaranteed visibility)
B. Tool-search on demand (low cost, agent may forget)

Trade-off: token cost vs visibility.

## Decision

**Bootstrap inject `MEMORY.md` content into system prompt every turn. Cap at 5K characters.**

```python
def build_system_prompt(...):
    memory = load_memory(cwd)[:5000]
    return f"{base}\n\n# Project Memory\n{memory}\n\n{env_section}"
```

Tool `add_memory_entry` for agent to append.

For larger knowledge: slug notes + `memory_search` tool (RAG pattern).

## Consequences

### Positive

- Model never "forgets" the entries
- Doesn't waste turns searching
- Survives compaction (in prompt, not message history)

### Negative

- ~1250 tokens per turn (5K chars / 4 chars per token)
- Cost ~$0.004 per turn ($0.004 * 100 turns = $0.40 per session)
- Cache invalidates when MEMORY.md changes
- Risk of bloat (5K cap mitigates)

### Cap rationale

5K chars chosen because:

- 80% of useful facts fit
- ~1250 tokens reasonable cost
- Stays under prompt cache friendly threshold

Adjustable per deployment.

## Alternatives considered

- **No bootstrap, RAG only**: model forgets, calls tools frequently. Rejected.
- **No cap**: prompt bloat. Rejected.
- **Cap at 10K**: too expensive. Rejected.

## When this breaks

- 50+ users with personalized memory: prompt cache misses
- Memory grows past 5K: forces curation

Mitigations:

- Per-user memory in separate slug notes (RAG)
- Auto-archive old entries to DREAMS.md
- Manual curation tool

## Source pins

- `oh/src/prompts/builder.py:_inject_memory`
- `oc/src/prompts/sections/memory-md.ts`
- See [chapter 5 openharness-memory-md](../05-context-memory/openharness-memory-md.md)
- See [chapter 5 bootstrap-injection-pattern](../05-context-memory/bootstrap-injection-pattern.md)
