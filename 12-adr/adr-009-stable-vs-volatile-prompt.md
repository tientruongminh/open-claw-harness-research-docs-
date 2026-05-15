# ADR-009 -- Stable Head / Volatile Tail Prompt Layout

## Status

Accepted (OC explicit, OH implicit).

## Context

Anthropic / OpenAI offer prompt caching: identical prefix tokens billed at 10% input rate.

To leverage:

- Stable content first (cacheable)
- Volatile content last (must rebuild)

Same for tools: tool schemas in stable section.

## Decision

**Structure system prompt as: [stable head] + [volatile tail]. Place `cache_control` marker at boundary.**

```python
def build_system_prompt(...):
    stable = base_prompt + tool_descriptions + memory_md
    volatile = environment_section + dynamic_facts
    return stable + "\n\n" + volatile
```

OC: explicit `<<CACHE_BREAK>>` marker. Anthropic SDK splits and sends with `cache_control`.

OH: implicit (no marker, but pattern same).

## Consequences

### Positive

- 50-90% input cost reduction on repeated turns
- Same model behavior

### Negative

- Discipline required: nothing dynamic in head
- Time / date sneak into head -> cache bust daily
- Tool registration changes -> bust
- Memory.md edit -> bust (but rare, OK)

### Cache hit math

- Without cache: 100 turns x 4K stable + 1K volatile = 500K input tokens
- With cache: 100 turns x (400 cached head tokens + 600 fresh) = 100K tokens
- Savings: 80%

## Anti-patterns this prevents

- `f"Today is {date_now()}"` in stable head: invalidates every nanosecond
- Time-sensitive memory injection: same issue
- Random ID in tool description: cache busted every turn

## Source pins

- `oc/src/prompts/cache-marker.ts`
- See [chapter 6 openclaw-stable-volatile-boundary](../06-prompt-skills/openclaw-stable-volatile-boundary.md)
- See [chapter 6 prompt-cache-design](../06-prompt-skills/prompt-cache-design.md)
