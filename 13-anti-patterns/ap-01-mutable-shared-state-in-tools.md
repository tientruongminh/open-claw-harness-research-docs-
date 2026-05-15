# AP-01 -- Mutable Shared State in Tools

**Severity**: High

## What

Tool instance carries mutable state shared across calls or sessions.

```python
class CounterTool(BaseTool):
    name = "increment"
    counter = 0   # CLASS attribute, shared
    
    async def execute(self, args, ctx):
        self.counter += 1
        return ToolResult(output=f"Count: {self.counter}")
```

## Why it's tempting

- Easy: store value on `self`
- Tempting for caches: "I'll just cache the DB connection"
- Convenient for stateful tools (rate limit, throttle)

## What breaks

- Concurrent calls race on counter
- Cross-session contamination (Session A increments, Session B sees the count)
- Cross-tenant data leak (tenant A's cache leaks to tenant B)
- Tests interfere with each other (counter never resets)

## Example failure

Two users call the tool simultaneously:

```
User A: increment -> counter goes 0 -> 1, returns "Count: 1"
User B: increment -> counter goes 1 -> 2, returns "Count: 2"
```

But User A and User B are in separate sessions and should each see "Count: 1".

## Fix

Make tools stateless. Pass state via `ctx.metadata` or external store.

```python
class CounterTool(BaseTool):
    name = "increment"
    
    async def execute(self, args, ctx):
        # state in context (per-session) or external store (per-user)
        counter = await get_counter(ctx.metadata["user_id"])
        counter += 1
        await save_counter(ctx.metadata["user_id"], counter)
        return ToolResult(output=f"Count: {counter}")
```

State scoped explicitly. Tool itself = pure dispatch.

## Related ADR

- [ADR-002 ToolResult vs exception](../12-adr/adr-002-toolresult-vs-exception.md)
- [ADR-003 _messages source of truth](../12-adr/adr-003-messages-source-of-truth.md)

## Source pins

- See [chapter 4 concept-tool-as-contract](../04-tool-management/concept-tool-as-contract.md)
