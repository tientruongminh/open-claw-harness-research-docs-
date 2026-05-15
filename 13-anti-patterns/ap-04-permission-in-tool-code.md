# AP-04 -- Permission Check Inside Tool Code

**Severity**: Medium

## What

Tool's `execute` method does permission check directly:

```python
class SendEmailTool(BaseTool):
    async def execute(self, args, ctx):
        if ctx.metadata.get("user_role") != "admin":
            return ToolResult(output="Forbidden", is_error=True)
        # ... actually send
```

## Why it's tempting

- Permission close to the action
- No external dependency on permission manager
- Easy to add

## What breaks

- Permission policy mixed with business logic
- Changes to policy require touching tool code
- Hard to test policy independent
- Same policy duplicated in N tools (drift)
- Audit doesn't capture deny reason cleanly

## Example failure

Need to add: "non-admin can send max 10 emails / day."

Adds rate-limit code inside SendEmailTool. Then need same in SmsTool, SlackTool. Duplication.

Drift: someone updates email tool's limit, forgets SmsTool.

## Fix

Externalize permission to dedicated layer:

```python
# Tool stays simple
class SendEmailTool(BaseTool):
    async def execute(self, args, ctx):
        # just send, no permission logic
        await send_email(args.to, args.subject, args.body)
        return ToolResult(output=f"Sent to {args.to}")
```

```python
# Permission policy externalized
api.registerTrustedToolPolicy(async ({tool, args, ctx}) => {
    if (tool.sideEffects?.includes("email:send")) {
        if (ctx.userRole !== "admin") {
            count = await rate_limit.get(ctx.userId, "email_send");
            if (count >= 10) {
                return { allow: false, reason: "daily limit reached" };
            }
        }
    }
    return { allow: true };
});
```

Tool author + policy author can be different people. Test independently.

## When OK to keep in tool

- Internal validation (e.g., `if amount < 0: error`) -- that's business logic, not permission
- Cheap pre-check before expensive policy lookup

Rule of thumb: "Can a non-admin call this with valid args?" = permission. "Is the amount valid?" = validation.

## Related ADR

- [ADR-016 default deny permission](../12-adr/adr-016-default-deny-permission.md)

## Source pins

- See [chapter 10 permission-model](../10-governance-hooks/permission-model.md)
- See [chapter 4 openclaw-trusted-policy](../04-tool-management/openclaw-trusted-policy.md)
