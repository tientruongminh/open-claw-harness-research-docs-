# AP-07 -- Bootstrap Injection Unbounded

**Severity**: High

## What

`MEMORY.md` (or similar bootstrap file) grows to 50K+ chars, all injected into every system prompt.

```
# MEMORY.md
- 100 customer preferences
- 50 product SKUs
- 200 historical decisions
- ...
- 12345 lines
```

System prompt: 50K chars = 12.5K tokens added every turn.

## Why it's tempting

- "Just remember everything"
- Agent forgets less
- "We have the budget"

## What breaks

- Token cost: 12.5K tokens * 100 turns = 1.25M tokens. ~$3.75 / session at sonnet rate
- Latency: longer prompt = slower TTFT (time to first token)
- Cache miss: each MEMORY.md edit busts prompt cache
- Context window crowding: less room for actual conversation
- Forgets less but blasts wallet

## Example failure

Team adds entries weekly. After 6 months, MEMORY.md = 100K chars. Sessions cost $5+ each. Customer complains. Investigation: bootstrap unbounded.

## Fix

Hard cap + split:

```python
MEMORY_CAP = 5000   # chars

def load_memory(cwd):
    content = read_memory_md(cwd)
    if len(content) > MEMORY_CAP:
        content = content[-MEMORY_CAP:]   # keep recent
    return content
```

For overflow: move to slug notes accessible via tool:

```
# MEMORY.md (capped)
- Top 20 most-relevant facts

# memory/customer-preferences.md (large, not injected)
# memory/historical-decisions.md (large, not injected)
```

Agent uses `memory_search` to retrieve when needed (RAG pattern).

## Hierarchy

1. **MEMORY.md**: must-always-know (5K cap)
2. **memory/<slug>.md**: relevant on demand (no cap, RAG)
3. **DREAMS.md**: consolidated long-term insights (read on demand)
4. **External docs**: large reference, fetched by tool

## Anti-pattern variant: include code in MEMORY.md

```
# MEMORY.md
- Project layout:
  app/
    └── ...

# Implementation of function X:
def x():
    ...
```

Code = use `read_file` tool. Don't inject.

## Related ADR

- [ADR-007 bootstrap MEMORY.md](../12-adr/adr-007-bootstrap-memory-md.md)
- [ADR-010 skill pointer not content](../12-adr/adr-010-skill-pointer-not-content.md)

## Source pins

- See [chapter 5 bootstrap-injection-pattern](../05-context-memory/bootstrap-injection-pattern.md)
- See [chapter 5 rag-pattern-vs-injection](../05-context-memory/rag-pattern-vs-injection.md)
