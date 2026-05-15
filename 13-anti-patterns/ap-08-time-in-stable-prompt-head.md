# AP-08 -- Time / Date in Stable Prompt Head

**Severity**: Medium

## What

Current date / time embedded in the stable section of the system prompt.

```python
def build_system_prompt():
    return f"""\
You are an assistant. Current time: {datetime.now()}.

You may use tools to help the user.
"""
```

## Why it's tempting

- Tells the model "what date it is"
- Useful for time-sensitive tasks
- Looks like helpful context

## What breaks

- **Cache miss every nanosecond**. Anthropic prompt cache requires identical prefix.
- Cost increase: every turn pays full input rate (no 10% discount)
- Latency: longer TTFT without cache
- For 100-turn session: ~$0.50 extra cost vs cached

## Example failure

Without time in prompt:

```
Turn 1: 5K input tokens, $0.015
Turn 2: 5K input tokens, ALL cached @ 10% = $0.0015
...
Turn 100: $0.0015
Total: 0.015 + 99 * 0.0015 = $0.16
```

With time in prompt:

```
Turn 1: 5K input tokens, $0.015
Turn 2: 5K input tokens, cache MISS = $0.015
...
Total: 100 * 0.015 = $1.50
```

10x cost increase from one careless line.

## Fix

Option A: put time in volatile tail:

```python
def build_system_prompt():
    stable = "...stable content..."
    volatile = f"Current time: {datetime.now()}"
    return f"{stable}\n\n# Runtime\n{volatile}"
```

OC: `<<CACHE_BREAK>>` marker between stable + volatile.

Option B: don't include time, provide tool:

```python
class GetCurrentTimeTool(BaseTool):
    name = "get_current_time"
    description = "Get the current UTC date and time."
    is_read_only = True
    
    async def execute(self, args, ctx):
        return ToolResult(output=datetime.now(timezone.utc).isoformat())
```

Agent calls tool when needed. Cache preserved.

Option C: include date only (not full timestamp), accept daily cache bust:

```python
date_str = datetime.now().strftime("%Y-%m-%d")
stable = f"Date: {date_str}\n\n...other stable content..."
```

Cache valid for 24 hours.

## Other dynamic in stable

Same trap:
- User name: `f"User: {user.name}"` -> personalized cache bust
- Conversation ID: never put in stable
- Random session ID: same

Stable section: only truly constant strings.

## Related ADR

- [ADR-008 pure prompt builder](../12-adr/adr-008-pure-prompt-builder.md)
- [ADR-009 stable vs volatile prompt](../12-adr/adr-009-stable-vs-volatile-prompt.md)

## Source pins

- See [chapter 6 openclaw-stable-volatile-boundary](../06-prompt-skills/openclaw-stable-volatile-boundary.md)
- See [chapter 6 prompt-cache-design](../06-prompt-skills/prompt-cache-design.md)
