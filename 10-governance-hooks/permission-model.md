# Permission Model

> **TL;DR**
>
> Permission model decide: **who can call which tool with what args under what context**. Two main models: (1) **Static** -- allow/deny list in config; (2) **Dynamic** -- function evaluated per-call. OC uses both stacked. OH uses static path guard + permission mode. Permission separated from tool code: tool author write 1 implementation, ops team write 5 policies.

---

## 1. Static permissions

```yaml
agents:
    customer-bot:
        contracts:
            tools:
                required: [search_customer, send_email]
                optional: [refund_order]
                denied: [delete_database, exec_bash]
```

Resolved at agent load. No per-call cost.

Limits: cannot inspect args, context.

---

## 2. Dynamic permissions

```python
def policy(tool, args, ctx):
    if tool.name == "send_email":
        if args.to.endswith("@external.com") and ctx.role != "admin":
            return Deny("only admin can send external email")
    return Allow()
```

Per-call function. Inspect everything. Higher cost but more granular.

---

## 3. Permission attributes

What can policy inspect?

| Attribute | Static? | Dynamic? |
|-----------|---------|----------|
| Tool name | Yes | Yes |
| Args | No | Yes |
| User ID | No | Yes |
| Tenant ID | No | Yes |
| User role / scope | No | Yes |
| Time of day | No | Yes |
| Tool history (last N calls) | No | Yes |

Dynamic vastly more powerful.

---

## 4. Permission decision

```
{
    allow: bool,
    reason?: string,
    redact?: object,        # mutate args before tool run
    requireApproval?: bool, # human-in-loop
}
```

Beyond binary. Allow with modifications. Allow but need approval.

---

## 5. Stacking layers (OC)

Tool call passes through:

```
1. Plugin manifest -- tool exists in available list?
2. Agent contracts -- tool in allow list?
3. Runtime policy -- ctx + args check?
4. Approval flow -- user confirm if requireApproval?
5. Hook (before_tool_call) -- final veto?
```

ALL 5 must pass.

ANY 1 denies = tool blocked.

---

## 6. OH simpler

OH stacks:

```
1. Permission mode (DEFAULT / PLAN / FULL_AUTO)
   - DEFAULT: ask before write/exec
   - PLAN: read-only
   - FULL_AUTO: yolo
2. Sensitive path guard (regex against ~/.ssh etc.)
```

2 layers. Cover 80% of dev use case.

---

## 7. Per-tool permission attributes

Tool declare:

```python
class DeleteFileTool(BaseTool):
    name = "delete_file"
    description = "..."
    input_model = DeleteFileInput
    is_read_only = False       # OH attribute
    side_effects = ["fs:write", "fs:delete"]   # OC attribute
    requires_approval = True   # both
```

Harness reads attribute, apply default policy.

User can override per-call.

---

## 8. Per-user permission

```yaml
users:
    alice:
        role: admin
        scopes: [tool:*, agent:*]

    bob:
        role: viewer
        scopes: [tool:read_*, agent:list]
```

Tools tagged by scope. User scope must include tool scope.

---

## 9. Per-tenant permission

```yaml
tenants:
    acme:
        tier: premium
        allow:
            tools: [*]
            llm: [claude-3-5-sonnet, gpt-4]
    free:
        tier: free
        allow:
            tools: [search_*, read_*]
            llm: [claude-3-5-haiku]
        deny:
            tools: [send_email, exec_*]
```

Tenant tier -> permission set.

---

## 10. Permission inheritance

Sub-agent inherit from parent:

```python
def get_sub_agent_perms(parent_perms, requested):
    # subset only
    return parent_perms & requested
```

Sub-agent cannot escalate.

---

## 11. Time-bound permission

```yaml
permissions:
    business_hours:
        active: "09:00 - 17:00 PST weekdays"
        allow:
            tools: [send_email_to_customer]

    after_hours:
        allow:
            tools: []
            note: "no customer-facing actions after hours"
```

Auto on/off by clock.

---

## 12. Pattern phai theo

### PATTERN -- Static for common, dynamic for nuanced

90% covered by static. 10% (cross-tenant, scope check) by dynamic.

### PATTERN -- Default deny

Tool not allowed by anyone = blocked.

### PATTERN -- Log denies

Audit log for denied call. Helps debug + detect abuse.

### PATTERN -- Permission != tool code

Tool author write 1 tool. Policy author write 5 policies.

---

## 13. Anti-pattern

> WARNING -- Permission scattered in tool code:
>
> Tool checks role inside handler. Tool author + ops author = same person? No.

> WARNING -- Allow all default:
>
> New tool added -> all agents can use. Risk if sensitive.

> WARNING -- No audit on deny:
>
> Can't tell if attack or bug.

> WARNING -- Single mode for all users:
>
> Admin needs more than viewer. Tier permissions.

---

## 14. Related

- [openharness-permission-modes](./openharness-permission-modes.md)
- [openclaw-trusted-policy-deep](./openclaw-trusted-policy-deep.md)
- [approval-flow-pattern](./approval-flow-pattern.md)
- [chapter 4 openclaw-trusted-policy](../04-tool-management/openclaw-trusted-policy.md)

---

## Source pins

- `oc/docs/security/permissions.md`
- `oh/src/permission_manager.py`
