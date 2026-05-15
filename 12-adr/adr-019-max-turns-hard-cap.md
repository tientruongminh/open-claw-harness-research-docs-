# ADR-019 -- Max Turns Hard Cap

## Status

Accepted.

## Context

Agent loops until model stops calling tools. Failure modes:

- Bug: tool returns same error, agent retries forever
- Bad prompt: agent oscillates between 2 tools
- Adversarial input: user crafts message causing infinite loop
- Model glitch: emit tool_use repeatedly

Without cap: runaway cost, latency, log noise.

## Decision

**Every loop has a hard max-turns cap. Default 25. Exceeds = halt + return partial.**

```python
async def submit_message_stream(self, text):
    self.store.append(...)
    
    for turn in range(self.max_turns):
        async for event in self._run_turn():
            yield event
        if no_more_tools:
            return
    
    yield EngineEvent(type="turn_end", reason="max_turns_reached")
```

## Consequences

### Positive

- Bounded cost per session call
- Bounded latency
- Easy to detect runaway (look for max_turns reason)
- Predictable behavior

### Negative

- Legitimate long task hits cap
- 25 might be too low for complex code review
- Cap value debatable

### How to choose cap

- 10 = simple chat
- 25 = typical coding (default)
- 50 = complex multi-file refactor
- 100 = research / planning task

User can override per-session.

### Soft warning

```python
if turn >= self.max_turns * 0.8:
    yield EngineEvent(type="warning", text="Approaching max turns. Consider new session.")
```

Helps user know.

## Alternatives considered

- **No cap, trust model**: risky. Rejected.
- **Time-based cap**: total session time. Less predictable. Hybrid OK.
- **Token-based cap**: similar. Token cap also useful for cost.

## Combine with token cap

```python
if turn >= max_turns or total_tokens >= max_tokens:
    halt
```

Two dimensions: turns + tokens. Either trigger halt.

## When user wants more

Compaction + new session:

```
[turn 25] max_turns_reached
[user] continue
[new session inherits MEMORY.md, fresh loop]
```

Session boundary forces context refresh.

## Source pins

- `oh/src/QueryEngine.py:max_turns`
- `oc/src/agents/loop.ts:turnLimit`
- See [chapter 3 openharness-max-turns](../03-agent-loop/openharness-max-turns.md)
