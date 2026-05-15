# `before_tool_call` / `after_tool_call` Hooks

> **TL;DR**
>
> Hook la **callback** chay truoc/sau tool execution -- cho phep govern, mutate, log, approve **khong sua code tool**. OpenClaw co 8 hook surface (`before_tool_call`, `after_tool_call`, va 6 hook khac). OpenHarness co `HookEvent` enum (`PRE_TOOL_USE`, `POST_TOOL_USE`, ...). Hook tra ve action: `continue`, `block`, `modify args`, `require approval`. Day la noi cai san approval flow, audit log, security check, side-effect tracking -- tach **policy** khoi **tool logic**.

---

## 1. Hook la gi?

Function dang ky luc startup, harness goi tai diem cu the trong loop. Vi du:

```python
@hooks.on(HookEvent.PRE_TOOL_USE)
async def audit_log(event):
    logger.info("Tool call: %s args=%s", event.tool.name, event.args)
```

Khi loop sap call `read_file`, harness goi audit_log truoc. Sau khi tool done, goi `POST_TOOL_USE`.

---

## 2. `before_tool_call` semantics

### Input

Hook nhan:

```python
class BeforeToolCallEvent:
    tool: BaseTool
    args: BaseModel       # validated
    context: ToolExecutionContext
    tool_call_id: str
```

### Output -- action

Hook tra ve mot trong:

| Action | Semantic |
|--------|----------|
| `Continue()` | Cho tool chay binh thuong |
| `Block(reason)` | Skip tool, return error tool_result voi reason |
| `Modify(new_args)` | Doi args truoc khi tool chay |
| `RequireApproval(question)` | Pause loop, gui question xuong channel, cho user reply |

OpenClaw:

```typescript
return {
    block: true,
    reason: "User not authorized",
};
// or
return {
    requireApproval: { question: "Delete file?", options: [...] },
};
```

OpenHarness:

```python
return PreToolUseDecision.block(reason="...")
# or
return PreToolUseDecision.modify(new_args={...})
```

---

## 3. `after_tool_call` semantics

### Input

```python
class AfterToolCallEvent:
    tool: BaseTool
    args: BaseModel
    result: ToolResult       # what tool returned
    context: ToolExecutionContext
    duration_ms: int
```

### Output

| Action | Semantic |
|--------|----------|
| `Continue()` | Result giu nguyen |
| `Modify(new_result)` | Replace result before adding to history |
| `Cancel(reason)` | Treat as error |

Common use case: redact sensitive output, summarize long output.

---

## 4. OpenClaw -- 8 hook surface

`oc/docs/plugins/hooks.md`:

| Hook | When |
|------|------|
| `on_message_received` | User message arrives |
| `before_context_assembly` | Truoc khi build prompt |
| `before_model_call` | Truoc khi goi LLM |
| `after_model_call` | Sau khi LLM tra response |
| `before_tool_call` | Truoc tool execute |
| `after_tool_call` | Sau tool execute |
| `before_message_send` | Truoc khi gui assistant message |
| `after_session_end` | Session end |

Hook plugin dang ky qua:

```typescript
api.registerHook("before_tool_call", async (event) => { ... });
```

Plugin co the dang ky nhieu hook. Gateway chay theo thu tu dang ky.

---

## 5. OpenHarness -- HookEvent enum

`oh/src/openharness/hooks/events.py`:

```python
class HookEvent(Enum):
    USER_PROMPT_SUBMIT = "user_prompt_submit"
    PRE_TOOL_USE = "pre_tool_use"
    POST_TOOL_USE = "post_tool_use"
    PRE_MODEL_CALL = "pre_model_call"
    POST_MODEL_CALL = "post_model_call"
    SESSION_END = "session_end"
    # ... ~ 10 events
```

Register:

```python
hook_executor.register(HookEvent.PRE_TOOL_USE, my_handler)
```

Loop call:

```python
decisions = await hook_executor.run(HookEvent.PRE_TOOL_USE, event)
for d in decisions:
    if d.action == "block":
        return ToolResultBlock(content=d.reason, is_error=True)
```

---

## 6. Use case 1: Audit log

```python
@hook(PRE_TOOL_USE)
async def audit(event):
    await audit_db.insert({
        "ts": now(),
        "user": event.context.metadata.get("user_id"),
        "tool": event.tool.name,
        "args": event.args.model_dump(),
    })
    return Continue()
```

Tach concern: tool logic khong biet ve audit.

---

## 7. Use case 2: Approval flow

```typescript
api.registerHook("before_tool_call", async (event) => {
    if (event.tool.name === "send_email" && event.args.to.endsWith("@external.com")) {
        return {
            requireApproval: {
                question: `Send email to ${event.args.to}?`,
                options: [
                    { id: "yes", label: "Send" },
                    { id: "no", label: "Cancel" },
                ],
            },
        };
    }
});
```

Loop pause, gui question xuong channel, cho reply. Tool only chay khi user click yes.

---

## 8. Use case 3: Modify args

```python
@hook(PRE_TOOL_USE)
async def expand_relative_path(event):
    if event.tool.name == "read_file":
        path = event.args.path
        if not os.path.isabs(path):
            event.args.path = os.path.join(event.context.cwd, path)
    return Continue()
```

Hook normalize args truoc khi tool chay. Tool khong can tu lo phan nay.

---

## 9. Use case 4: Redact output

```python
@hook(POST_TOOL_USE)
async def redact_secrets(event):
    output = event.result.output
    redacted = re.sub(r"sk-[a-zA-Z0-9]{32}", "sk-***REDACTED***", output)
    if redacted != output:
        return Modify(new_result=ToolResult(output=redacted, ...))
    return Continue()
```

Bao ve secret leak vao history.

---

## 10. Hook chain order

Khi co nhieu hook cho cung event, harness chay theo thu tu dang ky. Output 1 hook = input hook tiep theo? Hay each independent?

| Harness | Chain mode |
|---------|------------|
| OpenClaw | Sequential, output 1 feed input 2 (Modify cumulative) |
| OpenHarness | Parallel collect, merge decisions (Block wins) |

Cau hinh khac, plugin author can biet.

---

## 11. Hook performance

Hook chay synchronous trong loop -> slow hook = slow loop. Quy tac:

- Hook **fast** (<100ms)
- Hook **async** (await IO, khong block)
- Heavy work -> fire-and-forget background task

```python
@hook(POST_TOOL_USE)
async def background_index(event):
    asyncio.create_task(indexer.update(event.result.output))
    return Continue()  # return ngay
```

---

## 12. Pattern phai theo

### PATTERN -- Hook stateless

Khong giu state trong hook function. Persist out (DB, file).

### PATTERN -- Hook idempotent

Hook co the duoc goi 2 lan (retry). Ket qua phai giong nhau.

### PATTERN -- Hook chua specific tool

```python
@hook(PRE_TOOL_USE)
async def check_email(event):
    if event.tool.name != "send_email":
        return Continue()
    # logic only for send_email
```

Filter early, return Continue ngay neu khong lien quan.

---

## 13. Anti-pattern

> WARNING -- Hook lam business logic:
>
> Hook la **policy / observe**. Khong nen viet feature logic trong hook (vi du: "khi user goi read_file, send notification". Day la tool logic, khong phai hook).

> WARNING -- Hook block infinite loop:
>
> Hook always block tool -> tool always error -> model re-call -> hook block -> infinite. Phai co fallback hoac terminate logic.

> WARNING -- Hook su dung internal harness API:
>
> Vi du goi `engine._messages.append(...)` -- pha invariant. Hook chi nen modify args/result theo contract.

---

## 14. Related

- [openclaw-trusted-policy](./openclaw-trusted-policy.md) -- gating layer
- [openharness-tool-context](./openharness-tool-context.md) -- hook_executor field
- [chapter 10 hook-surfaces](../10-governance-hooks/hook-surfaces.md) -- danh sach surface
- [chapter 10 approval-flow](../10-governance-hooks/approval-flow.md) -- chi tiet approval
- [error-and-validation](./error-and-validation.md) -- block vs error

---

## Source pins

- `oc/docs/plugins/hooks.md` -- 8 hook surface
- `oh/src/openharness/hooks/events.py` -- HookEvent enum
- `oh/src/openharness/hooks/executor.py` -- HookExecutor
