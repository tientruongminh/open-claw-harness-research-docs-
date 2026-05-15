# AP-10 -- No Max-Turns Cap

**Severity**: Critical

## What

Agent loop runs without an upper bound on turns.

```python
async def submit_message_stream(self, text):
    while True:   # WRONG: unbounded
        response = await llm.stream(...)
        if has_tool_use(response):
            execute_tools()
            continue
        return
```

## Why it's tempting

- "Just let the agent finish its task"
- Don't want to artificially limit
- "Complex tasks need many turns"

## What breaks

- Bug in tool returns same error -> agent retries forever
- Model glitch: keeps calling tool_use with same args
- User abuse: craft input causing oscillation
- Adversarial: cause runaway cost

## Example failure

Agent calls `read_file(/nonexistent)`. Tool returns error. Agent thinks "let me try again" -> calls same. Loop never ends.

Cost: 1 turn = $0.05. Loop for 5 minutes = 100 turns = $5 per session.

Worst real case: bug + popular bot = $10K in 24 hours.

## Fix

Hard cap:

```python
MAX_TURNS = 25

async def submit_message_stream(self, text):
    for turn in range(MAX_TURNS):
        response = await llm.stream(...)
        if has_tool_use(response):
            execute_tools()
            continue
        return   # done
    
    yield EngineEvent(type="turn_end", reason="max_turns_reached")
```

User can request continuation in a new session if needed.

## How to choose cap

- 10 = simple chat agent
- 25 = typical coding (default)
- 50 = complex multi-file refactor
- 100 = research / planning agent (rare)

Per-agent config:

```yaml
agents:
    quick-chat:
        maxTurns: 10
    code-review:
        maxTurns: 50
```

## Combine with token cap

```python
total_tokens = 0
for turn in range(MAX_TURNS):
    ...
    total_tokens += usage.input + usage.output
    if total_tokens > MAX_TOKENS:
        yield EngineEvent(type="turn_end", reason="token_cap_reached")
        return
```

Two dimensions = better safety.

## Cost alarm

Even with caps, monitor:

```python
if total_cost_usd > 1.0:
    alert("session cost exceeds $1: {session_id}")
```

Detect drift early.

## Related ADR

- [ADR-019 max turns hard cap](../12-adr/adr-019-max-turns-hard-cap.md)

## Source pins

- See [chapter 3 openharness-max-turns](../03-agent-loop/openharness-max-turns.md)
