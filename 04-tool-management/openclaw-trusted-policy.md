# OpenClaw -- Trusted Tool Policy

> **TL;DR**
>
> OpenClaw co **3-tier allow/deny** cho tool: (1) **Plugin-level** -- manifest `tools.allow / deny`; (2) **Agent-level** -- `contracts.tools.required / optional / denied`; (3) **Runtime-level** -- `api.registerTrustedToolPolicy(...)` evaluate per call. Tool muon chay phai pass **ca 3 lop**. Day la **defense-in-depth** chong escalation (plugin malicious co the dang ky tool, nhung agent va policy block). Co bonus: `before_tool_call` hook co the require user approval truoc khi chay.

---

## 1. So do 3 tier

```
+-----------------------------+
| Tier 1: Plugin manifest     |  plugin declares which tools it provides
| tools.allow / deny          |  (static, build-time)
+-----------------------------+
              |
              v
+-----------------------------+
| Tier 2: Agent manifest      |  agent declares which of plugin's tools to USE
| contracts.tools.required    |  (static, deploy-time)
| contracts.tools.optional    |
| contracts.tools.denied      |
+-----------------------------+
              |
              v
+-----------------------------+
| Tier 3: Trusted policy hook |  runtime per-call eval
| api.registerTrustedTool     |  (dynamic, runtime)
|         Policy(fn)          |
+-----------------------------+
              |
              v
+-----------------------------+
| (Optional) before_tool_call |  per-call approval
| hook -> requireApproval     |
+-----------------------------+
              |
              v
          Tool runs
```

---

## 2. Tier 1: Plugin manifest

`oc/docs/plugins/sdk-overview.md`:

```json
{
    "name": "fs-plugin",
    "tools": {
        "allow": ["read_file", "write_file"],
        "deny": ["delete_file"]
    }
}
```

Plugin chinh no decide: "I provide A, B; I refuse to provide C." Manifest la **static config** -- doi qua reload plugin.

---

## 3. Tier 2: Agent manifest

`oc/docs/concepts/agent.md`:

```yaml
agent:
    id: customer-bot
    contracts:
        tools:
            required:
                - read_file
                - search_kb
            optional:
                - send_email
            denied:
                - bash
                - delete_file
```

Agent declare: "I need A, B; I might want C; I refuse D, E."

Resolution rule:

| Plugin offer | Agent require | Agent denied | Tool binh? |
|--------------|---------------|--------------|------------|
| Yes | Yes | - | YES |
| Yes | Optional | - | YES (binh khi agent opt-in) |
| Yes | - | Yes | NO |
| No | Yes | - | ERROR (missing required tool) |
| No | - | - | - |

---

## 4. Tier 3: Runtime trusted policy

`oc/docs/plugins/hooks.md`:

```typescript
api.registerTrustedToolPolicy(async ({ tool, args, ctx }) => {
    if (tool.name === "bash") {
        if (args.command.startsWith("rm")) {
            return { allow: false, reason: "rm command blocked" };
        }
    }
    if (tool.name === "send_email") {
        if (ctx.userId !== "admin") {
            return { allow: false, reason: "non-admin cannot send email" };
        }
    }
    return { allow: true };
});
```

Policy chay **truoc moi tool call**. Tra ve `{ allow: bool, reason?: string }`.

Khac Tier 1, 2: nay la **dynamic** -- co the eval `ctx.userId`, `ctx.workspace`, `args` cu the.

### Stack policies

Co the dang ky nhieu policy:

```typescript
api.registerTrustedToolPolicy(checkUserRole);
api.registerTrustedToolPolicy(checkRateLimit);
api.registerTrustedToolPolicy(checkCommandSafety);
```

Gateway chay **all**, block neu **bat ki** policy return `allow: false`.

---

## 5. `before_tool_call` -- approval flow

Khac `trustedToolPolicy` (gate-keep): `before_tool_call` co the **block + require approval**:

```typescript
api.registerHook("before_tool_call", async ({ tool, args, ctx }) => {
    if (tool.name === "delete_file") {
        return {
            requireApproval: {
                question: `Delete ${args.path}?`,
                options: [
                    { id: "yes", label: "Yes, delete" },
                    { id: "no", label: "Cancel" },
                ],
            },
        };
    }
});
```

Gateway pause loop, gui question xuong channel, cho user reply. User reply yes -> tool runs. No -> tool result = error "User cancelled".

---

## 6. So sanh OpenHarness

| | OpenHarness | OpenClaw |
|-|-------------|----------|
| Allow list | `allowed_tools` (config) | Tier 1 plugin + Tier 2 agent + Tier 3 policy |
| Deny list | `denied_tools` (config) | Idem |
| Runtime eval | `PermissionChecker` 3 modes | `trustedToolPolicy` callback |
| Approval flow | Interactive (`ask_user`) | `requireApproval` event qua channel |
| Path filter | `SENSITIVE_PATH_PATTERNS` | Khong builtin -- policy do |
| Layered | 1 layer (`PermissionChecker`) | 4 layer (manifest x2, policy, hook) |

OpenClaw co **defense-in-depth** chong plugin malicious. OpenHarness simple hon vi 1 process.

---

## 7. Mental model

> **Plugin declares**, **agent chooses**, **policy gates**, **user approves**.

Tier 1-2 la **static contract**: ai duoc lam gi.
Tier 3 la **dynamic check**: lam dung context khong.
Hook approval la **user-in-the-loop**: lam dung intent khong.

---

## 8. Pattern phai theo

### PATTERN -- Default deny

Agent manifest default deny tat ca, opt-in tung tool. An toan hon default allow.

```yaml
contracts:
    tools:
        required: [read_file, grep]
        optional: []
        # khong list = deny implicit
```

### PATTERN -- Reason chi tiet

Policy return `reason` ro rang:

```typescript
return { allow: false, reason: "User role 'guest' cannot delete files" };
```

Reason vao log + tool result -> model hieu vi sao bi block -> co the giai thich cho user.

### PATTERN -- Audit trail

Log moi block decision:

```typescript
api.registerTrustedToolPolicy(async (call) => {
    const result = await evaluate(call);
    audit.log({ tool: call.tool.name, allow: result.allow, reason: result.reason });
    return result;
});
```

---

## 9. Anti-pattern

> WARNING -- Tier 3 chi check `tool.name`:
>
> ```typescript
> if (tool.name === "bash") return { allow: false };  // CHUA DU
> ```
>
> Phai check **args**. Vi du `bash` voi `ls` an toan, `bash` voi `rm -rf /` la disaster. Args matter hon name.

> WARNING -- Approval flow loop:
>
> Neu `before_tool_call` luon require approval cho `read_file`, user phai click 100 lan trong session lon. Tinh chi pham vi nguy hiem (write, delete, shell).

> WARNING -- Static deny list outdated:
>
> Agent denied `bash`. 6 thang sau, plugin add tool `shell_exec` -- ko trong deny list -> agent goi duoc. Maintenance phai song hanh.

---

## 10. Related

- [openclaw-tool-registration](./openclaw-tool-registration.md) -- ai dang ky tool
- [chapter 10 permission-modes](../10-governance-hooks/permission-modes.md) -- mode OH
- [approval-flow](../10-governance-hooks/approval-flow.md) -- chi tiet hook
- [hook-surfaces](../10-governance-hooks/hook-surfaces.md) -- moi hook
- [side-by-side](../02-overview/side-by-side.md) -- compare overview

---

## Source pins

- `oc/docs/plugins/sdk-overview.md` -- plugin manifest
- `oc/docs/concepts/agent.md` -- agent manifest
- `oc/docs/plugins/hooks.md` -- trustedToolPolicy + before_tool_call
- `oc/docs/plugins/agent-tools.md:60-90` -- optional tool flow
