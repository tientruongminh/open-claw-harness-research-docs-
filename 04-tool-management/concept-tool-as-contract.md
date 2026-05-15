# Concept: Tool as Contract

> **TL;DR**
>
> **Tool** trong agent harness là **code + schema + name immutable** -- không phải data, không phải JSON record. Một tool có 4 phần: (1) name -- unique, immutable; (2) description -- model-readable; (3) input_model/schema -- typed validation; (4) execute -- async function trả ToolResult. Harness register tools vào registry, schema được generate ra Anthropic/OpenAI API format. Permission, hook, sandbox đều **bao quanh** tool, không nằm bên trong. Đây là invariant để build tool maintainable, secure, debuggable.

---

## 1. Định nghĩa tool

Một tool là gì? Theo OpenHarness (`oh/src/openharness/tools/base.py:35-57`):

```python
class BaseTool(ABC):
    """Base class for all OpenHarness tools."""

    name: str
    description: str
    input_model: type[BaseModel]

    @abstractmethod
    async def execute(self, arguments: BaseModel, context: ToolExecutionContext) -> ToolResult:
        """Execute the tool."""

    def is_read_only(self, arguments: BaseModel) -> bool:
        """Return whether the invocation is read-only."""
        return False

    def to_api_schema(self) -> dict[str, Any]:
        """Return the tool schema expected by the Anthropic Messages API."""
        return {
            "name": self.name,
            "description": self.description,
            "input_schema": self.input_model.model_json_schema(),
        }
```

5 thuộc tính + 1 method:

| Thuộc tính | Mục đích |
|------------|----------|
| `name` | Định danh unique, immutable. Model dùng tên này để gọi. |
| `description` | NL description, model đọc để hiểu tool dùng khi nào. |
| `input_model` | Pydantic schema validate args. |
| `execute(args, ctx)` | Implementation actual. Async. |
| `is_read_only(args)` | Có thay đổi state không? Gate permission tier. |
| `to_api_schema()` | Convert sang JSON schema cho LLM provider. |

---

## 2. Tool = code, không phải data

Vai trò trung tâm của tool là **code-being-callable**, không phải **data-being-stored**. Điều này dẫn đến 4 hệ quả:

### Hệ quả 1: Schema typed compile-time

Pydantic (Python) / TypeBox (TypeScript) validate args **trước khi** execute -> tool nhận object đã typed, không phải dict.

```python
class FileReadArgs(BaseModel):
    path: str
    line_offset: int | None = None
    line_limit: int | None = None

class FileReadTool(BaseTool):
    name = "file_read"
    description = "..."
    input_model = FileReadArgs

    async def execute(self, args: FileReadArgs, ctx) -> ToolResult:
        # args.path is `str`, args.line_offset is `int | None`
        ...
```

vs anti-pattern data-tool:

```python
# BAD
async def call_tool(name, raw_args_dict):
    if name == "file_read":
        path = raw_args_dict.get("path")  # str? None?
        ...
```

### Hệ quả 2: Name immutable

Khi tool registered + ship -> model đã thấy name trong prompt cache. Đổi tên = bust cache + model gọi tên cũ không tồn tại.

Rule: **Name = part of API**. Đổi name = breaking change, phải version (`tool_v2`).

### Hệ quả 3: Refactor by grep

Refactor tool = `grep -r "tool_name"` -> đổi tất cả call sites. Không phải SQL migration.

### Hệ quả 4: Test isolated

```python
async def test_file_read():
    tool = FileReadTool()
    result = await tool.execute(
        args=FileReadArgs(path="/tmp/test.txt"),
        ctx=ToolExecutionContext(cwd=Path("/tmp"))
    )
    assert "expected content" in result.output
```

Không cần spin up harness, không cần model. Test thuần Python.

---

## 3. Permission outside tool

Tool **không tự xin phép**. PermissionChecker / hook chạy **trước** `execute(...)`.

```
            +----------------------+
            |   Permission check   |
            +----------+-----------+
                       |
                  allow/deny/approval
                       |
            +----------v-----------+
            |   before_tool_call   |
            |   hooks chain        |
            +----------+-----------+
                       |
                       v
            +----------------------+
            |   tool.execute(args) |    <-- chỉ chạy nếu cho phép
            +----------+-----------+
                       |
            +----------v-----------+
            |   after_tool_call    |
            +----------------------+
```

Vì sao:

- Tool không biết user là ai, agent là ai, mode permission là gì.
- Centralized policy: 1 chỗ check, không scatter.
- Audit log unified.

Xem [adr-003-permission-outside-tool](../12-design-decisions/adr-003-permission-outside-tool.md).

---

## 4. ToolResult shape

```python
@dataclass(frozen=True)
class ToolResult:
    output: str
    is_error: bool = False
    metadata: dict[str, Any] = field(default_factory=dict)
```

3 field:

- `output` -- text trả lại cho model (sẽ vào tool_result block).
- `is_error` -- flag để model biết tool fail.
- `metadata` -- info phụ (latency, tokens, custom).

**Frozen dataclass** -- immutable sau khi tạo. Không sửa được giữa flow.

Tool error -> **không throw**, return ToolResult(is_error=True). Loop append vào history bình thường.

Xem [openharness-tool-result](./openharness-tool-result.md).

---

## 5. ToolExecutionContext

```python
@dataclass
class ToolExecutionContext:
    cwd: Path
    metadata: dict[str, Any] = field(default_factory=dict)
    hook_executor: HookExecutor | None = None
```

Context object pass vào `execute(...)`. Có:

- `cwd` -- working dir của harness.
- `metadata` -- shared dict (carry-over state across tools).
- `hook_executor` -- optional, để tool có thể fire hook con (advanced).

Tool **không** có direct access vào `_messages`, `api_client`, `permission_checker`. Tool **chỉ làm 1 việc xác định**, không gọi loop nested.

Xem [openharness-tool-context](./openharness-tool-context.md).

---

## 6. ToolRegistry

```python
class ToolRegistry:
    def __init__(self) -> None:
        self._tools: dict[str, BaseTool] = {}

    def register(self, tool: BaseTool) -> None:
        self._tools[tool.name] = tool

    def get(self, name: str) -> BaseTool | None:
        return self._tools.get(name)

    def list_tools(self) -> list[BaseTool]:
        return list(self._tools.values())

    def to_api_schema(self) -> list[dict[str, Any]]:
        return [tool.to_api_schema() for tool in self._tools.values()]
```

Dict in-memory. Đăng ký 1 lần lúc init. Lookup O(1) khi model gọi.

`to_api_schema()` aggregate -> truyền vào API call.

Xem [openharness-tool-registry](./openharness-tool-registry.md).

---

## 7. Lifecycle 1 tool call

```
1. Model emit tool_use {name="file_read", input={path: "/tmp/x"}}
2. Loop: registry.get("file_read") -> FileReadTool instance
3. Validate: FileReadArgs(**input) -> FileReadArgs(path="/tmp/x")
   - Pydantic validate, raise nếu invalid
4. Permission check: permission_checker.check(tool, args)
   - If denied -> ToolResultBlock(is_error=True, output="denied")
5. Hook PRE_TOOL_USE
6. Execute: await tool.execute(args, ctx) -> ToolResult
7. Hook POST_TOOL_USE
8. Append ToolResultBlock vào history với output từ ToolResult
9. _record_tool_carryover -> update task_focus_state
10. Loop continue next turn
```

---

## 8. So sánh OC vs OH

| | OpenClaw | OpenHarness |
|--|----------|-------------|
| **Definition** | `api.registerTool({name, description, input, handler})` | `class MyTool(BaseTool)` subclass |
| **Schema** | TypeBox | Pydantic |
| **Registry** | Plugin registry trong Gateway | `ToolRegistry` dict |
| **Result** | Object with output + meta | `ToolResult(output, is_error, metadata)` |
| **Context** | Tool ctx with session, agent, channel | `ToolExecutionContext(cwd, metadata, hook)` |
| **API spec convert** | Per-provider adapter | `to_api_schema()` (Anthropic format) |

OC dùng functional registration (API call), OH dùng class subclass. Hai cách đều OK -- chọn theo idiomatic của stack.

---

## 9. Pattern then chốt

✅ **Tool có 1 trách nhiệm**. Không multi-action.

```python
# GOOD
class FileReadTool: ...
class FileWriteTool: ...

# BAD
class FileTool:
    async def execute(self, args):
        if args.action == "read": ...
        elif args.action == "write": ...
```

Lý do: schema typed cho mỗi tool riêng. Model thấy 2 tool rõ ràng hơn 1 tool union action.

✅ **Tool error -> ToolResult, không throw**.

```python
async def execute(self, args, ctx):
    try:
        content = Path(args.path).read_text()
        return ToolResult(output=content)
    except FileNotFoundError as e:
        return ToolResult(output=f"File not found: {args.path}", is_error=True)
```

Loop expect ToolResult always. Throw -> loop crash (no tool_result append -> orphan next turn).

✅ **Tool description model-readable**.

Description là **prompt cho model**. Viết như instruction:

```python
description = """
Read content from a local file path.

Use this tool when you need to inspect existing file content before making changes.

For large files (>10000 lines), provide line_offset and line_limit to read in chunks.

Returns the file content as a string. If file doesn't exist, returns an error message.
"""
```

Đừng viết "Tool to read files". Viết như tell model when/how to use.

✅ **is_read_only(args) granular**.

Tool có thể vừa read vừa write tuỳ args:

```python
class GitTool(BaseTool):
    def is_read_only(self, args):
        return args.command in ("status", "log", "diff")
```

`is_read_only` là method (không phải field) để dynamic per-call.

---

## 10. Anti-pattern

⚠️ **Tool tự gọi model lại** (nested loop). Xem [Pitfall 1](../03-agent-loop/lessons-and-pitfalls.md#pitfall-1-loop-nh%C3%BAng-v%C3%A0o-tool).

⚠️ **Tool data trong DB**. Schema drift, không test compile-time.

⚠️ **Đổi tool name silent**. Bust cache + model confused.

⚠️ **Tool throw thay vì ToolResult**. Loop crash.

⚠️ **Tool có hidden side effect** (e.g. file_read mà ghi log vào DB không document). User không audit được.

---

## 11. Mental model

```
+---------------------+
|  Tool (code)        |
|                     |
|  name: str          |
|  description: str   |
|  input_model        |
|     (schema typed)  |
|                     |
|  execute(args, ctx) |
|     -> ToolResult   |
|                     |
|  is_read_only(args) |
|  to_api_schema()    |
+----------+----------+
           |
           v
+---------------------+
|  ToolRegistry       |
|  dict[name] = tool  |
+----------+----------+
           |
           v
+---------------------+
|  Harness Loop       |
|  (permission, hook, |
|   execute, append)  |
+---------------------+
```

Tool = atom. Registry = atomicity controller. Loop = workflow.

---

## Related

- [openharness-base-tool](./openharness-base-tool.md) -- BaseTool ABC chi tiết
- [openharness-tool-context](./openharness-tool-context.md) -- ToolExecutionContext
- [openharness-tool-result](./openharness-tool-result.md) -- ToolResult
- [openharness-tool-registry](./openharness-tool-registry.md) -- ToolRegistry
- [openclaw-plugin-tool](./openclaw-plugin-tool.md) -- OC version
- [comparison](./comparison.md) -- OC vs OH
- [lessons-and-pitfalls](./lessons-and-pitfalls.md) -- bài học

---

## Source pins

- `oh/src/openharness/tools/base.py:17-57` -- ToolExecutionContext, ToolResult, BaseTool
- `oh/src/openharness/tools/base.py:60-80` -- ToolRegistry
- `oc/docs/plugins/building-plugins.md` -- OC tool registration
- `oh/src/openharness/tools/__init__.py` -- register 43 built-in
