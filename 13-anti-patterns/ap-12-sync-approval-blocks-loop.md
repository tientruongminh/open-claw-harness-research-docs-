# AP-12 -- Synchronous Approval Blocks Loop

**Severity**: High

## What

Approval flow blocks the asyncio event loop waiting for user response.

```python
async def hook(event):
    if event.tool.name == "delete_file":
        print("Approve? (y/n)")
        response = input(">> ")   # WRONG: blocks event loop
        if response != "y":
            return {"deny": "denied"}
    return "continue"
```

## Why it's tempting

- Simple to code
- Familiar pattern from CLI
- "User responds quickly"

## What breaks

- Single user: only 1 thing happening at once. Acceptable for CLI.
- Multi-user: entire gateway blocks. All other users stuck.
- Slack approval: user goes to lunch -> 1 hour block.
- Async loop dies waiting for sync input.

## Example failure

Gateway with 50 active users. Tool wants to delete a file. Sync approval. User AFK. 30 minutes pass. All 49 other users see frozen bot.

## Fix

Async + future + timeout:

```python
class ApprovalManager:
    pending: dict[str, asyncio.Future]
    
    async def request(self, spec, ctx) -> ApprovalResult:
        req_id = uuid()
        future = asyncio.Future()
        self.pending[req_id] = future
        
        # send approval request via channel (async, non-blocking)
        await send_approval_request(ctx.user_id, ctx.channel, spec, req_id)
        
        try:
            result = await asyncio.wait_for(future, timeout=spec.timeout)
            return result
        except asyncio.TimeoutError:
            return ApprovalResult(approved=False, reason="timeout")
        finally:
            del self.pending[req_id]
    
    async def respond(self, req_id, approved):
        """Channel callback invokes this when user clicks button."""
        future = self.pending.get(req_id)
        if future and not future.done():
            future.set_result(ApprovalResult(approved=approved))
```

User clicks Approve in Slack -> webhook -> `respond(req_id, True)` -> future resolves -> loop continues.

Meanwhile, other users unaffected.

## CLI exception

For OH-style single-user CLI:

```python
async def prompt_user():
    # async non-blocking input
    loop = asyncio.get_event_loop()
    response = await loop.run_in_executor(None, input, "Approve? (y/n): ")
    return response.strip().lower() == "y"
```

`run_in_executor` runs `input()` in thread pool. Main loop continues to handle other things (none, in CLI case). Best practice even for single-user.

## Timeout always

Even async: timeout is mandatory. AFK user shouldn't leak resources forever.

```python
result = await asyncio.wait_for(future, timeout=300)   # 5 min max
```

## Related ADR

- [ADR-017 hook for cross-cutting](../12-adr/adr-017-hook-for-cross-cutting.md)

## Source pins

- See [chapter 10 approval-flow-pattern](../10-governance-hooks/approval-flow-pattern.md)
