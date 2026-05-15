# AP-17 -- Cross-Tenant Shared Session

**Severity**: Critical

## What

Two users from different tenants share a session, conversation history, or memory directory.

```python
sessions = {}

def get_session(user_id):   # WRONG: no tenant key
    if user_id not in sessions:
        sessions[user_id] = new_session()
    return sessions[user_id]
```

Alice (tenant Acme, user "alice") and Bob (tenant Globex, user "alice") -- same user_id but different tenants. Share session!

## Why it's tempting

- "user_id is unique enough"
- Single-tenant assumption baked in
- Migrating from single to multi-tenant, missed a spot

## What breaks

- Alice sees Bob's conversation history
- Bob writes to memory dir, Alice's bot reads it
- Cost attributed wrong tenant
- GDPR / SOC2 catastrophic violation
- Reputation damage

## Example failure

SaaS product launched as single-tenant. Added multi-tenancy. Forgot to update session key.

Tenant A: customer types confidential business plan.
Tenant B: customer asks "what was discussed?" -> sees Tenant A's plan.

Front-page news.

## Fix

Session key includes tenant:

```python
def get_session(tenant_id, user_id):
    key = (tenant_id, user_id)
    if key not in sessions:
        sessions[key] = new_session(
            tenant_id=tenant_id,
            user_id=user_id,
        )
    return sessions[key]
```

Memory directory per tenant:

```python
def memory_dir(tenant_id, agent_id):
    return BASE / "tenants" / tenant_id / "agents" / agent_id / "memory"
```

JSONL transcript path per tenant:

```python
session_path = BASE / "tenants" / tenant_id / "sessions" / session_id / "transcript.jsonl"
```

## Validate at every layer

Defense in depth:

```python
async def dispatch_tool(tool, args, ctx):
    if ctx.tenant_id != session.tenant_id:
        raise CrossTenantError(f"ctx tenant={ctx.tenant_id} session tenant={session.tenant_id}")
    return await tool.execute(args, ctx)
```

Mismatch = error, not silent.

## Test

```python
def test_no_cross_tenant_share():
    sess_a = manager.get_or_create("tenant-acme", "alice")
    sess_b = manager.get_or_create("tenant-globex", "alice")
    assert sess_a is not sess_b
    assert sess_a.tenant_id == "tenant-acme"
    assert sess_b.tenant_id == "tenant-globex"


def test_tool_rejects_cross_tenant():
    ctx = ToolExecutionContext(metadata={"tenant_id": "globex"})
    session = make_session(tenant_id="acme")
    with pytest.raises(CrossTenantError):
        await dispatch(some_tool, args, ctx, session)
```

## Audit

Per-tenant audit log. If single log, filter by tenant_id field.

## Related ADR

- [ADR-012 per-tenant auth profile](../12-adr/adr-012-per-tenant-auth-profile.md)
- [ADR-020 agent owns workspace](../12-adr/adr-020-agent-owns-workspace.md)

## Source pins

- See [chapter 9 multi-tenant-routing](../09-gateway-channels/multi-tenant-routing.md)
