# Approval Flow Pattern

> **TL;DR**
>
> Approval flow = human-in-loop confirmation before high-risk action. Triggered by tool tag (`requires_approval=True`), policy decision (`requireApproval`), or hook. Approval delivered via channel: CLI prompt, Slack message, web popup. Block tool execution until user respond or timeout. Pattern adds safety net cho destructive / costly actions without disabling them.

---

## 1. When approval needed

| Risk | Approval level |
|------|---------------|
| Delete file / DB | Required |
| Send email / SMS | Often required |
| External API write | Sometimes |
| Spend > $X | Always |
| Read sensitive data | Sometimes |
| Read-only | Never |

---

## 2. Approval levels

```yaml
approval_levels:
    self:
        # any user can approve their own action
    peer:
        # another user with same role
    admin:
        # admin role required
    out_of_band:
        # email / SMS / second auth factor
```

Level = trust required.

---

## 3. Approval request flow

```
1. Tool call about to execute
2. Policy / hook: requireApproval(spec)
3. Harness sends approval request via channel
4. User receives:
     "Approve [tool: send_email] with args [to: alice]?"
     Buttons: [Approve] [Deny]
5. User clicks Approve
6. Harness: tool executes
   OR User clicks Deny
7. Harness: tool result = "user denied"
   OR Timeout (60s)
8. Harness: tool result = "approval timeout"
```

---

## 4. Channel delivery

Different channels = different UX:

### CLI (OH-style)

```
[OH] Tool wants to run:
    Tool: send_email
    Args: {to: alice@x.com, subject: ...}

Approve? (y/n): _
```

Sync, blocking, terminal.

### Slack

```
@user Bot wants to send email
[Approve] [Deny]
```

Slack buttons. User click. Webhook to gateway.

### Telegram

```
@user Bot wants to send email
Approve? /yes /no
```

Slash command reply.

### Web

```
[Modal popup in chat UI]
"Approve send_email?"  [Approve] [Deny]
```

JS event back to backend.

---

## 5. Implementation -- ApprovalManager

```python
class ApprovalManager:
    pending: dict[str, ApprovalRequest]   # by request_id

    async def request(self, spec, ctx) -> ApprovalResult:
        req_id = uuid()
        request = ApprovalRequest(req_id, spec, ctx, future=asyncio.Future())
        self.pending[req_id] = request

        # send via channel
        await self._send_approval_request(ctx.channel, ctx.user_id, spec, req_id)

        # wait with timeout
        try:
            result = await asyncio.wait_for(request.future, timeout=spec.timeout)
            return result
        except asyncio.TimeoutError:
            return ApprovalResult(approved=False, reason="timeout")
        finally:
            del self.pending[req_id]

    async def respond(self, req_id, approved, by_user):
        request = self.pending.get(req_id)
        if request and not request.future.done():
            request.future.set_result(ApprovalResult(approved=approved, by=by_user))
```

Channel callback invokes `respond`.

---

## 6. Approval spec

```typescript
interface ApprovalSpec {
    level: "self" | "peer" | "admin" | "out_of_band";
    message: string;
    timeout: number;
    actions?: {                // optional structured input
        approveText?: string;
        denyText?: string;
        requireReason?: boolean;
    };
}
```

---

## 7. Audit approval

Every approval logged:

```jsonl
{"ts": ..., "kind": "approval_request", "tool": "send_email", "user": "alice", "by": null, "decision": null}
{"ts": ..., "kind": "approval_response", "tool": "send_email", "user": "alice", "by": "alice", "decision": "approved"}
```

Even rejections logged.

---

## 8. Approval batching

Multiple tool calls in 1 LLM turn?

Option A: Approve each individually (verbose).

Option B: Batch approval at start.

```
Bot wants to:
- send_email to alice
- send_email to bob
- delete_file /tmp/x

[Approve All] [Deny All] [Approve Selectively]
```

UX trade-off.

---

## 9. Auto-approve patterns

```yaml
auto_approve:
    - tool: send_email
      condition: "args.to.endswith('@trusted.com')"
    - tool: delete_file
      condition: "args.path.startswith('/tmp/')"
```

Reduces user friction. Safe-by-construction.

---

## 10. Approval delegate

Admin away? Delegate:

```yaml
delegates:
    admin:
        alternate: [seniorEng1, seniorEng2]
        when_away_minutes: 30
```

Approval routes to alternate after timeout.

---

## 11. Standing approval

User can grant for session:

```
Bot wants to send_email to alice
[Approve once] [Approve for session] [Deny]
```

`session` = pre-approve all subsequent `send_email` calls.

OH `always` button maps here.

---

## 12. Approval cost UX

Approval = latency. Heavy:

- User notice approval message
- Switch context
- Approve
- Continue

For interactive: ok 5-10s. For batch: pre-approve or auto.

---

## 13. Out-of-band

Critical actions:

```yaml
out_of_band:
    delete_database:
        method: sms
        target: oncall_phone
        require_code: true
```

SMS challenge + code. Defends against compromised CLI.

---

## 14. Pattern phai theo

### PATTERN -- Approval async

Don't block harness thread. Future-based.

### PATTERN -- Timeout always

User AFK -> tool not stuck forever.

### PATTERN -- Audit both ways

Log request, response.

### PATTERN -- Batch when sensible

Reduce friction for series of similar.

---

## 15. Anti-pattern

> WARNING -- Sync block approval:
>
> Process blocks. Other agents stuck. Async only.

> WARNING -- No timeout:
>
> Tool waits forever. Stuck session.

> WARNING -- Approval bypass for "test":
>
> Backdoor flag. Forgotten -> security hole.

> WARNING -- Auto-approve everything:
>
> Defeats purpose. Tier carefully.

---

## 16. Related

- [permission-model](./permission-model.md)
- [hook-surfaces](./hook-surfaces.md)
- [audit-and-observability](./audit-and-observability.md)
- [chapter 9 channel-plugins](../09-gateway-channels/channel-plugins.md)

---

## Source pins

- `oc/docs/security/approval-flow.md`
