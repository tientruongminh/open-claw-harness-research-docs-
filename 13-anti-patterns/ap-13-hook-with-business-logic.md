# AP-13 -- Hook with Business Logic

**Severity**: Medium

## What

Hook handler performs business logic (e.g., DB writes, complex computation, fetch operations) instead of cross-cutting concerns.

```python
async def my_hook(event):
    if event.tool.name == "create_order":
        # WRONG: business logic in hook
        order_id = generate_id()
        customer = await db.lookup_customer(event.args.customer_id)
        validate(customer, event.args)
        record = compute_total(event.args.items)
        await db.write_order(record)
        await send_confirmation_email(customer)
    return "continue"
```

## Why it's tempting

- Hook fires "before tool" -- can pre-do work
- Avoid duplicating in tool
- Loose typing makes it easy

## What breaks

- Business logic split between tool + hook -> hard to maintain
- Hook author + tool author may collide
- Hook slow (DB writes) -> loop slow
- Cannot test in isolation (mock everything)
- Hooks ordering matters; race conditions appear
- Audit log shows wrong things (hook did the work, not tool)

## Fix

Hooks for: audit, metric, security, permission, telemetry. Tools for: business logic.

```python
async def audit_hook(event):
    """Only audit, no business action."""
    await audit_log.write({
        "ts": now(),
        "tool": event.tool.name,
        "user": event.ctx.user_id,
        "args_redacted": redact(event.args),
    })
    return "continue"


class CreateOrderTool(BaseTool):
    """Business logic here, only here."""
    async def execute(self, args, ctx):
        order_id = generate_id()
        customer = await db.lookup_customer(args.customer_id)
        if not customer:
            return ToolResult(output="Customer not found", is_error=True)
        # ... all business logic
        return ToolResult(output=f"Order {order_id} created")
```

Tool = action. Hook = observation.

## Litmus test

Question: "If this hook fails, should the tool also fail?"

- Yes -> business logic, move to tool
- No -> cross-cutting (audit, metric), OK in hook

## Acceptable hook activities

- Log audit row
- Increment Prometheus counter
- Trace span add attribute
- Check permission (return deny)
- Filter / redact event payload
- Forward to webhook (fire-and-forget)
- Update cache

## Not acceptable in hook

- DB writes that affect business state
- External API calls that produce side effects (send email, charge card)
- Complex computation
- Transformations on tool args

## Related ADR

- [ADR-017 hook for cross-cutting](../12-adr/adr-017-hook-for-cross-cutting.md)

## Source pins

- See [chapter 10 hook-surfaces](../10-governance-hooks/hook-surfaces.md)
