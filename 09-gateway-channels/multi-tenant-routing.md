# Multi-Tenant Routing (OC)

> **TL;DR**
>
> Multi-tenant = multiple orgs / users share single gateway, but data, agents, costs isolated. OC route by **tenant ID** in request header. Per-tenant: agents (filtered), auth profiles, memory dirs, sessions, audit logs. Cross-tenant leak prevented via filter at every layer (binding, agent, tool, memory). Pattern critical cho SaaS deployment.

---

## 1. Tenant model

```yaml
tenants:
    - id: tenant-acme
      displayName: Acme Corp
      authProfiles: [acme-anthropic]
      memoryRoot: /data/tenants/acme

    - id: tenant-globex
      displayName: Globex Inc
      authProfiles: [globex-anthropic]
      memoryRoot: /data/tenants/globex

agents:
    - id: customer-bot
      tenantId: tenant-acme

    - id: customer-bot     # same agent ID, different tenant
      tenantId: tenant-globex
```

Same agent ID acceptable across tenants (different config).

---

## 2. Tenant identification

Inbound:

```
HTTP: header X-Tenant-ID: tenant-acme
WebSocket: connect with auth token containing tenant
Custom channel: encode tenant in peer
```

Gateway extract first.

---

## 3. Authorization

After identify:

```python
def authorize_request(req):
    tenant_id = extract_tenant_id(req)
    api_key = extract_api_key(req)

    expected_key = lookup_tenant_api_key(tenant_id)
    if not constant_time_compare(api_key, expected_key):
        raise Forbidden()

    return tenant_id
```

Authenticate before route. No "open" gateway.

---

## 4. Per-tenant resource

| Resource | Scoping |
|----------|---------|
| Agents | `agent.tenantId == tenantId` |
| Auth profiles | `authProfile.tenantId == tenantId` |
| Memory dirs | `~/.openclaw/tenants/<tid>/agents/<aid>/` |
| Sessions | Same dir structure |
| Audit logs | Per-tenant log file or table |
| Plugins | Globally shared or per-tenant |

Plugins typically shared (code stable across tenants). Per-tenant config tunes plugin.

---

## 5. Filter at every layer

### Routing

```python
def route_message(msg, tenant_id):
    candidate_agents = filter_by_tenant(agents, tenant_id)
    binding = find_binding(candidate_agents, msg)
    if not binding:
        raise NoAgentFound()
    return binding.agent
```

### Memory access

```python
def get_memory_dir(tenant_id, agent_id):
    return MEMORY_ROOT / "tenants" / tenant_id / "agents" / agent_id
```

Tool can only write to tenant's dir.

### Tool dispatch

```python
def dispatch_tool(tool, args, ctx):
    if ctx.tenant_id != self.tenant_id:
        raise CrossTenant()
    return tool.handler(args, ctx)
```

Ctx carries tenant. Tool / hook verify.

---

## 6. Cost tracking per tenant

```yaml
audit:
    aggregations:
        - tenant_id
```

Cost roll-up by tenant for billing.

```sql
SELECT tenant_id, SUM(cost_usd) AS month_cost
FROM audit_log
WHERE ts >= '2025-01-01'
GROUP BY tenant_id;
```

Per-tenant monthly bill.

---

## 7. Rate limiting per tenant

```yaml
rateLimits:
    tenant-acme:
        rpm: 1000
        tpm: 100000
    tenant-free-tier:
        rpm: 60
        tpm: 5000
```

Fair use. Free tier limited. Paid tier higher.

---

## 8. Session isolation

```python
def session_key(tenant_id, agent_id, peer, user_id):
    return (tenant_id, agent_id, peer, user_id)
```

Tenant in key. Cross-tenant impossible.

---

## 9. Audit log per tenant

```jsonl
{"ts": "...", "tenant": "acme", "agent": "customer-bot", "user": "alice", "turn": "...", "cost": 0.05}
```

Filterable. Per-tenant compliance.

GDPR-style: delete tenant data = delete tenant dir + filter logs.

---

## 10. Tenant lifecycle

| State | Action |
|-------|--------|
| Created | New dir, agents stub |
| Active | Normal use |
| Suspended | Reject inbound, keep data |
| Deleted | Drop data after grace period |

Admin command:

```bash
openclaw tenant suspend tenant-acme
openclaw tenant delete tenant-acme --grace-days=30
```

---

## 11. Single-tenant fallback

For solo / open-source use:

```yaml
gateway:
    tenancy:
        mode: single
        defaultTenant: default
```

All requests = "default" tenant. Backwards compat.

---

## 12. Pattern phai theo

### PATTERN -- Tenant first thing

Identify before any other work.

### PATTERN -- Filter every layer

Don't trust 1 filter. Defense in depth.

### PATTERN -- Per-tenant dir

File system isolation.

### PATTERN -- Audit per tenant

Compliance.

---

## 13. Anti-pattern

> WARNING -- Tenant ID untrusted:
>
> User sets `X-Tenant-ID: tenant-globex` -> read Globex data. Authenticate.

> WARNING -- Cross-tenant shared session:
>
> User1 (tenant A) and User2 (tenant B) share session. Catastrophic.

> WARNING -- Cost across tenants:
>
> Aggregate billing per tenant. Don't mix.

> WARNING -- Plugin caches tenant data:
>
> Cache without tenant key -> serve tenant B's data to A. Always cache key by tenant.

---

## 14. Related

- [concept-gateway](./concept-gateway.md)
- [gateway-architecture](./gateway-architecture.md)
- [chapter 7 openclaw-auth-profiles](../07-models-providers/openclaw-auth-profiles.md)
- [chapter 10 audit-and-observability](../10-governance-hooks/audit-and-observability.md)

---

## Source pins

- `oc/docs/concepts/multi-tenant.md`
- `oc/docs/architecture/gateway.md`
