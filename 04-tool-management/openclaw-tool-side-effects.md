# OpenClaw -- Tool Side Effects: Tracking & Reconciliation

> **TL;DR**
>
> Tool side effects (file change, db write, network call) la **gia tri thuc su** cua agent -- nhung cung la **rui ro** lon. OpenClaw track side effect qua `after_tool_call` hook + manifest declare `tool.sideEffects`. Vi du `delete_file` declare `["fs:write", "fs:delete"]`. Gateway log audit per call. Reconciliation: sau session, ban co the show diff "agent da lam gi" (file changed, db rows touched). Pattern nay critical cho **trust** va **debugging**.

---

## 1. Side effect la gi?

Hanh dong cua tool **survive** sau khi tool ket thuc:

| Side effect | Vi du |
|-------------|-------|
| File system | Create, modify, delete file |
| Database | Insert, update, delete row |
| Network | API call thay doi state external |
| Process | Spawn process, kill process |
| Cache | Invalidate cache |
| Notification | Send email, push notification |

Read-only operation (read_file, grep) **khong** la side effect.

---

## 2. Vi sao track?

| Reason | Detail |
|--------|--------|
| Audit | Compliance, security review |
| Debug | "Tai sao file nay bi sua?" |
| Rollback | Co the undo session? |
| Trust | User can biet agent da lam gi |
| Cost | Side effect ngoai (API call) ton tien |
| Approval | Approve cao cho side effect lon |

---

## 3. Manifest declare

`oc/docs/plugins/agent-tools.md:100-130`:

```typescript
api.registerTool({
    name: "delete_file",
    description: "Delete a file.",
    inputSchema: ...,
    handler: ...,
    sideEffects: ["fs:write", "fs:delete"],  // declare
});
```

### Side effect taxonomy

| Tag | Meaning |
|-----|---------|
| `fs:read` | Read file system (not side effect tuy) |
| `fs:write` | Modify file |
| `fs:delete` | Delete file |
| `db:read` | Read database |
| `db:write` | Modify database |
| `db:delete` | Delete row |
| `net:read` | HTTP GET |
| `net:write` | HTTP POST/PUT/DELETE |
| `process:spawn` | Spawn subprocess |
| `notify:send` | Send notification |
| `cache:invalidate` | Bust cache |

---

## 4. Gateway dung tag de gi?

### Logging

```typescript
api.registerHook("after_tool_call", async (event) => {
    audit.log({
        ts: now(),
        agentId: event.ctx.agentId,
        tool: event.tool.name,
        sideEffects: event.tool.sideEffects,
        args: event.args,
        success: !event.result.isError,
    });
});
```

Search audit theo tag:

```sql
SELECT * FROM audit
WHERE sideEffects @> '["fs:delete"]'
ORDER BY ts DESC
LIMIT 100;
```

### Approval gating

```typescript
api.registerHook("before_tool_call", async (event) => {
    const dangerous = ["fs:delete", "db:delete", "net:write"];
    if (event.tool.sideEffects.some(t => dangerous.includes(t))) {
        return {
            requireApproval: { question: `Tool ${event.tool.name} will modify state. Continue?`, options: [...] },
        };
    }
});
```

Tat ca tool co side effect "delete" or "write" require approval mac dinh.

### Metric

Dashboard:

```
Last 24h tool calls:
  fs:write       1,234   (45%)
  fs:read        500     (18%)
  net:read       400     (15%)
  db:write       100     (4%)
  ...
```

Alert khi `fs:delete` spike.

---

## 5. Session reconciliation

Sau session, OpenClaw co the produce **diff report**:

```
Session sid-abc completed (12 turns, 45 tool calls)

Files modified:
  + src/new_feature.py    (created)
  ~ src/existing.py       (3 edits)
  - tmp/scratch.txt       (deleted)

Database operations:
  postgres.users          UPDATE 3 rows
  postgres.events         INSERT 5 rows

Network calls (POST/PUT/DELETE):
  POST https://api.github.com/repos/.../issues  (2)
```

User scan = biet agent lam gi. Co the rollback (`git restore`) hoac approve.

---

## 6. OpenHarness -- approach don gian

OpenHarness khong co taxonomy chinh thuc. Tool tu declare qua `is_read_only`:

```python
class DeleteFileTool(BaseTool):
    def is_read_only(self, args) -> bool:
        return False
```

PermissionChecker dung is_read_only de decide approval. Khong co fine-grain tag.

**Tradeoff**:

| | OH | OC |
|-|----|----|
| Granularity | Binary (read/write) | Multi-tag |
| Onboarding | Easy | Phai biet tag |
| Audit | Tool name only | Tag-based searchable |
| Approval policy | Read vs write | Tag-specific |

OH choose simple. OC choose audit-ready.

---

## 7. Reconciliation pattern voi OH

Co the bo tay tu lam tang external:

```python
@hook(POST_TOOL_USE)
async def track_fs(event):
    if event.tool.name in ("write_file", "edit_file", "delete_file"):
        await fs_journal.append({
            "ts": now(),
            "tool": event.tool.name,
            "path": event.args.path,
            "success": not event.result.is_error,
        })
```

Journal -> diff report sau session.

---

## 8. Idempotency va retry

Side effect tool **nen** idempotent neu co the.

```typescript
// IDEMPOTENT
async create_user({ email }) {
    const existing = await db.findUser({ email });
    if (existing) return { id: existing.id, created: false };
    const user = await db.createUser({ email });
    return { id: user.id, created: true };
}

// NON-IDEMPOTENT (dangerous)
async create_user({ email }) {
    return await db.createUser({ email });  // dup on retry
}
```

Retry safety = idempotency.

---

## 9. Pattern phai theo

### PATTERN -- Tag rich

Declare cang chi tiet cang tot. `fs:write` < `fs:write,fs:delete`.

### PATTERN -- Read-only path

Read-only tool = no approval, no audit overhead. Optimize cho 80% case.

### PATTERN -- Side effect summary cuoi session

User dien thay -> trust + safety net.

### PATTERN -- Reversible o tang harness

Voi `delete_file`, save to trash thay vi `rm`:

```python
async def delete_file_safe(path):
    trash = f"/tmp/trash/{uuid4()}/{basename(path)}"
    os.makedirs(dirname(trash), exist_ok=True)
    shutil.move(path, trash)
    return trash  # can restore
```

Agent lam sai -> co the recover.

---

## 10. Anti-pattern

> WARNING -- Khong declare side effect:
>
> Tool `update_config` neu khong tag `fs:write` -> approval bypass -> agent doi config silently. Audit lost.

> WARNING -- Side effect ngoai harness control:
>
> Tool goi API external lam side effect. Harness chi audit goi API, khong audit hau qua. Dien tre theo external service.

> WARNING -- Non-idempotent tool retry:
>
> Tool fail, model retry, tao 2 rows. Tu nguyen idempotent hoac flag retry trong tool.

> WARNING -- Audit log keep all forever:
>
> Audit log nang dan. Co rotation/archive policy.

---

## 11. Related

- [openclaw-trusted-policy](./openclaw-trusted-policy.md) -- gating
- [before-after-tool-hook](./before-after-tool-hook.md) -- hook surface
- [openclaw-tool-registration](./openclaw-tool-registration.md) -- manifest declare
- [chapter 10 audit-log](../10-governance-hooks/audit-and-observability.md) -- observability

---

## Source pins

- `oc/docs/plugins/agent-tools.md:100-130` -- sideEffects field
- `oc/docs/plugins/hooks.md` -- after_tool_call
- `oh/src/openharness/tools/base.py` -- is_read_only
