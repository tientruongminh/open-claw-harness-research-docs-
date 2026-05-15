# OpenHarness -- `ToolExecutionContext`

> **TL;DR**
>
> `ToolExecutionContext` (`oh/src/openharness/tools/base.py:17-23`) là dataclass pass vào mỗi `tool.execute(args, ctx)`. Có 3 field: `cwd: Path` (working dir), `metadata: dict` (carry-over state shared across tools), `hook_executor: HookExecutor | None` (optional for tool firing nested hooks). Context **không** expose `api_client`, `permission_checker`, `_messages` -- tool không nên truy cập trực tiếp.

---

## 1. Source nguyên văn

```python
@dataclass
class ToolExecutionContext:
    """Shared execution context for tool invocations."""

    cwd: Path
    metadata: dict[str, Any] = field(default_factory=dict)
    hook_executor: HookExecutor | None = None
```

3 field. Cố ý gọn -- chỉ có cái tool cần.

---

## 2. `cwd: Path`

Working directory của harness. Tool dùng để resolve relative path:

```python
async def execute(self, args: FileReadArgs, ctx: ToolExecutionContext) -> ToolResult:
    target = (
        Path(args.path) if Path(args.path).is_absolute() 
        else ctx.cwd / args.path
    )
    content = target.read_text()
    return ToolResult(output=content)
```

`cwd` set bởi `QueryEngine.__init__(cwd=...)` -> propagate qua `QueryContext` -> `ToolExecutionContext`.

Không thay đổi runtime per turn (cwd cố định trong session).

---

## 3. `metadata: dict[str, Any]`

**Mutable dict** chia sẻ giữa các tool call trong cùng query. Đây là cách:

- Tool A ghi state -> Tool B đọc state.
- Harness propagate `task_focus_state`.
- Tool nhớ cache cross-call.

```python
# Tool A
async def execute(self, args, ctx):
    ctx.metadata["last_search_results"] = matches
    return ToolResult(output=...)

# Tool B (chạy sau)
async def execute(self, args, ctx):
    cached = ctx.metadata.get("last_search_results", [])
    ...
```

### Key conventions

| Key | Sử dụng |
|-----|---------|
| `task_focus_state` | Dict 5-field state (goal, artifacts, ...) -- xem [openharness-task-focus-state](../03-agent-loop/openharness-task-focus-state.md) |
| `session_id` | UUID session hiện tại |
| `autodream_context` | Config cho auto-dream scheduler |
| `_suppress_next_user_goal` | Flag tạm |
| `last_*` | Tool-specific cache |

### Lifecycle

- Init: empty dict trong `QueryEngine.__init__(tool_metadata=None)` -> empty.
- Per call: pass vào ctx, tool mutate.
- Cuối query: state persist trong `QueryEngine._tool_metadata`.
- Restart: caller save/load dict riêng.

---

## 4. `hook_executor: HookExecutor | None`

Optional. Nếu set, tool có thể trigger hook nested:

```python
async def execute(self, args, ctx):
    if ctx.hook_executor:
        await ctx.hook_executor.execute(
            HookEvent.CUSTOM_TOOL_EVENT,
            {"tool": self.name, "data": ...}
        )
    ...
```

**Advanced use case**. Hầu hết tool không cần.

Khi nào dùng:

- Tool composite gọi sub-tool, muốn fire hook giữa.
- Tool emit progress events.
- Tool log custom analytics.

Phổ thông tool nên để hook system gọi `PRE_TOOL_USE` / `POST_TOOL_USE` -- không tự fire.

---

## 5. Tại sao **không** expose `api_client`, `permission_checker`, `_messages`

Context object cố tình **giới hạn**:

| Không có | Lý do |
|----------|-------|
| `api_client` | Tool không gọi model lại (nested loop bad) |
| `permission_checker` | Tool không gác chính mình (permission outside tool) |
| `_messages` (history) | Tool không edit history (immutable trong turn) |
| `tool_registry` | Tool không gọi tool khác (use sub-agent pattern) |
| `system_prompt` | Tool không thay đổi prompt (volatile) |

⚠️ Nếu cần truy cập, **suspect** anti-pattern. Refactor.

Exception:

- Sub-agent spawn (qua `agent` tool) -- tool internal có thể tạo sub-engine. Sub-engine có ctx riêng, không share parent's.

Xem [ap-01-manager-of-managers](../13-anti-patterns/ap-01-manager-of-managers.md).

---

## 6. Constructing ctx (loop side)

Trong `_execute_tool_call`:

```python
tool_ctx = ToolExecutionContext(
    cwd=context.cwd,
    metadata=context.tool_metadata or {},
    hook_executor=context.hook_executor,
)
result = await tool.execute(args, tool_ctx)
```

Pass shared `tool_metadata` -> mutation visible cho turn sau (same dict reference).

---

## 7. Test với fake ctx

```python
import asyncio
from pathlib import Path
from openharness.tools.base import ToolExecutionContext

async def test_my_tool():
    tool = MyTool()
    ctx = ToolExecutionContext(
        cwd=Path("/tmp/test"),
        metadata={"task_focus_state": {"goal": "test"}},
    )
    result = await tool.execute(
        MyArgs(x=42),
        ctx,
    )
    assert result.output == "expected"
    assert "verified_state" in ctx.metadata.get("task_focus_state", {})
```

Test hoàn toàn isolated -- không cần real harness.

---

## 8. Thread-safety

`metadata` **không** thread-safe. Tool chạy sequential trong loop -> không có vấn đề.

Nếu tool spawn parallel sub-tasks ghi vào metadata -> race condition. Cần lock hoặc separate metadata bucket.

---

## 9. Extension pattern

Cần thêm field vào ctx (e.g. inject user_id):

### Cách 1: subclass

```python
@dataclass
class MyToolExecutionContext(ToolExecutionContext):
    user_id: str = ""
    org_id: str = ""

# Pass vào tool
ctx = MyToolExecutionContext(cwd=..., user_id="user-123")
tool.execute(args, ctx)  # type: ignore
```

⚠️ Tool subclass cần biết type này -- coupling.

### Cách 2: dùng metadata

```python
ctx = ToolExecutionContext(cwd=..., metadata={"user_id": "user-123"})
# Tool đọc:
user_id = ctx.metadata.get("user_id", "")
```

✅ Pattern này preferred -- loose coupling.

---

## 10. Anti-pattern

⚠️ **Tool mutate `cwd`**:

```python
async def execute(self, args, ctx):
    os.chdir("/other/dir")  # BAD
    ctx.cwd = Path("/other/dir")  # BAD
```

Lý do: ảnh hưởng tool sau, race condition multi-tool.

✅ **Tool dùng path absolute hoặc relative cwd, không mutate**:

```python
target = ctx.cwd / args.relative_path
```

---

⚠️ **Tool ghi vào `metadata` keys của harness** (`task_focus_state`, `autodream_context`, ...):

Lý do: harness expect specific shape, tool ghi sai -> bug khó debug.

✅ **Tool dùng key namespace riêng**:

```python
ctx.metadata["my_tool:cache"] = ...
```

---

## 11. Mental model

```
+-------------------------+
| ToolExecutionContext    |
|                         |
|  cwd: Path              | <-- where to resolve paths
|  metadata: dict         | <-- shared mutable state
|  hook_executor          | <-- optional, advanced
+----------+--------------+
           |
           v
+-------------------------+
| tool.execute(args, ctx) |
|                         |
|  - resolve paths via cwd|
|  - read/write metadata  |
|  - optionally fire hook |
|  - return ToolResult    |
+-------------------------+
```

Context = "minimum needed". Mọi thứ khác tool **không có quyền**.

---

## Related

- [concept-tool-as-contract](./concept-tool-as-contract.md) -- concept
- [openharness-base-tool](./openharness-base-tool.md) -- BaseTool
- [openharness-task-focus-state](../03-agent-loop/openharness-task-focus-state.md) -- metadata key prominent
- [openclaw-tool-factory-ctx](./openclaw-tool-factory-ctx.md) -- OC version

---

## Source pins

- `oh/src/openharness/tools/base.py:17-23` -- ToolExecutionContext
- `oh/src/openharness/hooks/executor.py` -- HookExecutor type
