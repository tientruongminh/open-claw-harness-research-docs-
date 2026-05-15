# OpenHarness -- `BaseTool` ABC

> **TL;DR**
>
> `BaseTool` (`oh/src/openharness/tools/base.py:35-57`) là Abstract Base Class. Subclass khai báo `name`, `description`, `input_model` (Pydantic BaseModel), implement `execute(args, ctx)` async. Tuỳ chọn override `is_read_only(args)`. Method `to_api_schema()` auto-generate Anthropic format. Toàn bộ 43 built-in tool đều subclass này.

---

## 1. Source nguyên văn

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
        del arguments
        return False

    def to_api_schema(self) -> dict[str, Any]:
        """Return the tool schema expected by the Anthropic Messages API."""
        return {
            "name": self.name,
            "description": self.description,
            "input_schema": self.input_model.model_json_schema(),
        }
```

3 class attrs + 3 method. Bare-bones.

---

## 2. Class attrs

### `name: str`

- Immutable identifier.
- Snake_case convention.
- Unique trong registry.
- Model dùng `tool_use(name=...)` để gọi.

```python
class FileReadTool(BaseTool):
    name = "file_read"
    ...
```

### `description: str`

- NL prompt cho model.
- Có thể nhiều dòng, có thể có example trong description.
- Viết theo "tell model when and how to use".

```python
class GrepTool(BaseTool):
    name = "grep"
    description = """
    Search for a regex pattern across files using ripgrep.

    Use this tool when you need to find code/text matching a pattern,
    rather than reading whole files.

    Arguments:
    - pattern: regex (ripgrep syntax)
    - path: directory to search (default: cwd)
    - glob: file glob filter (e.g. "*.py")

    Returns matching lines with file path and line number.
    """
```

### `input_model: type[BaseModel]`

- Pydantic `BaseModel` subclass.
- Schema sẽ được `to_api_schema()` convert sang JSON schema.
- Pydantic validate args trước khi `execute(...)`.

```python
class FileReadArgs(BaseModel):
    path: str
    line_offset: int | None = None
    line_limit: int | None = None

class FileReadTool(BaseTool):
    input_model = FileReadArgs
```

---

## 3. `execute(args, context)`

```python
@abstractmethod
async def execute(
    self, arguments: BaseModel, context: ToolExecutionContext
) -> ToolResult:
    """Execute the tool."""
```

- **Async**. Tool có thể await file IO, subprocess, network.
- `arguments` typed -- instance của `input_model`. Không phải dict.
- `context: ToolExecutionContext` -- shared state (`cwd`, `metadata`, `hook_executor`).
- Return `ToolResult` -- không throw normally.

Subclass implement:

```python
async def execute(self, args: FileReadArgs, ctx: ToolExecutionContext) -> ToolResult:
    target = ctx.cwd / args.path if not Path(args.path).is_absolute() else Path(args.path)
    try:
        content = target.read_text()
        return ToolResult(output=content)
    except FileNotFoundError:
        return ToolResult(output=f"File not found: {args.path}", is_error=True)
    except UnicodeDecodeError:
        return ToolResult(output=f"Binary file or non-UTF-8: {args.path}", is_error=True)
```

---

## 4. `is_read_only(args)` -- method, không phải field

```python
def is_read_only(self, arguments: BaseModel) -> bool:
    """Return whether the invocation is read-only."""
    del arguments
    return False
```

**Default False**. Subclass override khi cần:

### Static (toàn tool always read-only)

```python
class FileReadTool(BaseTool):
    def is_read_only(self, args):
        return True
```

### Dynamic (per-call)

```python
class GitTool(BaseTool):
    def is_read_only(self, args):
        return args.command in ("status", "log", "diff", "show", "branch")
```

Lý do là method: cho phép decision dựa trên args. Field không express được logic dynamic.

PermissionChecker gọi `is_read_only(args)` để gate plan mode (chỉ read-only được phép).

---

## 5. `to_api_schema()`

```python
def to_api_schema(self) -> dict[str, Any]:
    return {
        "name": self.name,
        "description": self.description,
        "input_schema": self.input_model.model_json_schema(),
    }
```

Format target: **Anthropic Messages API**. Khi dùng provider khác (OpenAI):

- Adapter layer convert Anthropic format -> OpenAI function-calling format.
- Hoặc subclass override `to_api_schema()` per-provider.

Default Anthropic format works for Claude + có thể chuyển tới Bedrock, Vertex.

`Pydantic.model_json_schema()` auto-generate JSON schema từ class definition -- types, defaults, validators, all included.

---

## 6. Sample subclass đầy đủ

```python
from pathlib import Path
from pydantic import BaseModel, Field
from openharness.tools.base import BaseTool, ToolResult, ToolExecutionContext


class GlobArgs(BaseModel):
    pattern: str = Field(description="Glob pattern, e.g. **/*.py")
    target_directory: str | None = Field(
        default=None,
        description="Absolute path to search. Defaults to cwd."
    )


class GlobTool(BaseTool):
    name = "glob"
    description = (
        "Find files matching a glob pattern. "
        "Use when looking for files by name patterns. "
        "Faster than recursive bash find."
    )
    input_model = GlobArgs

    def is_read_only(self, args: GlobArgs) -> bool:
        return True

    async def execute(self, args: GlobArgs, ctx: ToolExecutionContext) -> ToolResult:
        root = Path(args.target_directory) if args.target_directory else ctx.cwd
        if not root.is_absolute():
            root = ctx.cwd / root
        try:
            matches = sorted(root.glob(args.pattern), key=lambda p: p.stat().st_mtime, reverse=True)
            if not matches:
                return ToolResult(output=f"No matches for pattern: {args.pattern}")
            output = "\n".join(str(p) for p in matches[:100])
            return ToolResult(
                output=output,
                metadata={"match_count": len(matches)}
            )
        except Exception as exc:
            return ToolResult(output=f"Glob error: {exc}", is_error=True)
```

---

## 7. Registration

```python
from openharness.tools.base import ToolRegistry

registry = ToolRegistry()
registry.register(GlobTool())
```

Instance level (đăng ký 1 instance per tool). Stateless tool có thể share instance.

Nếu tool cần state (e.g. cache), inject vào constructor:

```python
class CachedTool(BaseTool):
    def __init__(self, cache_dir: Path):
        self.cache_dir = cache_dir

registry.register(CachedTool(cache_dir=Path("/tmp/cache")))
```

---

## 8. Edge case

| Tình huống | Hành vi |
|------------|---------|
| `name` trùng existing | `register(tool)` overwrites, **no warning** |
| `input_model` không validate đúng | Pydantic raise `ValidationError` lúc validate args |
| `execute` raise exception | Loop catch + return `ToolResultBlock(error=str(e))` |
| `execute` return non-ToolResult | TypeError lúc loop xử lý |
| `is_read_only` not override | Default False (treat as mutating) |

---

## 9. Tại sao ABC thay vì Protocol

`BaseTool` dùng `ABC` (abstract base class) thay vì `Protocol` (duck typing):

- ABC giúp `isinstance(t, BaseTool)` check.
- Subclass phải implement `execute` (abstractmethod) -- compile-time check.
- Documentation rõ "tools subclass BaseTool".

Protocol đời mới hơn nhưng OH chọn ABC cho explicit subclassing.

---

## 10. Lifecycle 1 tool

```
1. Define class: class FileReadTool(BaseTool): ...
2. Instantiate: tool = FileReadTool()
3. Register: registry.register(tool)
4. Loop call: 
   - registry.get("file_read") -> tool
   - tool.input_model(**raw_args) -> validated args
   - tool.is_read_only(args) -> bool (permission check)
   - await tool.execute(args, ctx) -> ToolResult
5. Result append vào history
```

Tool instance **stateless** trong design (state qua args + ctx.metadata). Multi-call cùng tool instance OK.

---

## Related

- [concept-tool-as-contract](./concept-tool-as-contract.md) -- concept
- [openharness-tool-context](./openharness-tool-context.md) -- ToolExecutionContext
- [openharness-tool-result](./openharness-tool-result.md) -- ToolResult
- [openharness-tool-registry](./openharness-tool-registry.md) -- ToolRegistry
- [openharness-43-builtin-survey](./openharness-43-builtin-survey.md) -- 43 built-in subclass

---

## Source pins

- `oh/src/openharness/tools/base.py:35-57` -- BaseTool
- `oh/src/openharness/tools/file_read_tool.py` -- sample implementation
- `oh/src/openharness/tools/glob_tool.py` -- sample read-only tool
