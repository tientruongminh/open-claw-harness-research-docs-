# Tool Registry Implementation

> **TL;DR**
>
> `ToolRegistry` = dict[name -> BaseTool]. 4 methods: `register`, `get`, `list_tools`, `to_api_schema`. O(1) lookup. ~30 LOC. Plus default registry factory: `create_default_registry()` returning all built-in tools. Loop uses registry to dispatch tool calls and to send schema to LLM.

---

## 1. The class

```python
# miniharness/tools/base.py (append)
class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, BaseTool] = {}

    def register(self, tool: BaseTool) -> None:
        if tool.name in self._tools:
            raise ValueError(f"Duplicate tool name: {tool.name}")
        self._tools[tool.name] = tool

    def get(self, name: str) -> BaseTool | None:
        return self._tools.get(name)

    def list_tools(self) -> list[BaseTool]:
        return list(self._tools.values())

    def to_api_schema(self) -> list[dict]:
        return [t.to_api_schema() for t in self._tools.values()]
```

5 lines of state + 4 short methods.

---

## 2. Default registry

```python
# miniharness/tools/__init__.py
from miniharness.tools.base import ToolRegistry
from miniharness.tools.read_file import ReadFileTool
from miniharness.tools.write_file import WriteFileTool
from miniharness.tools.bash import BashTool


def create_default_registry() -> ToolRegistry:
    registry = ToolRegistry()
    registry.register(ReadFileTool())
    registry.register(WriteFileTool())
    registry.register(BashTool())
    return registry
```

Factory pattern. Easy to extend with more tools.

---

## 3. Test

```python
def test_registry_lookup():
    registry = create_default_registry()
    assert registry.get("read_file") is not None
    assert registry.get("nonexistent") is None


def test_registry_no_duplicate():
    registry = ToolRegistry()
    registry.register(ReadFileTool())
    with pytest.raises(ValueError, match="Duplicate"):
        registry.register(ReadFileTool())


def test_to_api_schema():
    registry = create_default_registry()
    schemas = registry.to_api_schema()
    assert len(schemas) == 3
    names = {s["name"] for s in schemas}
    assert "read_file" in names
    assert "input_schema" in schemas[0]
```

---

## 4. API schema example

`to_api_schema()` returns list of dicts ready for Anthropic:

```json
[
    {
        "name": "read_file",
        "description": "Read text contents of a file from disk.",
        "input_schema": {
            "type": "object",
            "properties": {
                "path": {
                    "type": "string",
                    "description": "Absolute path to file",
                    "minLength": 1
                },
                "encoding": {
                    "type": "string",
                    "description": "Text encoding",
                    "default": "utf-8"
                }
            },
            "required": ["path"]
        }
    },
    ...
]
```

Anthropic accepts this directly.

---

## 5. Dispatch loop

```python
# from engine.py
async def _dispatch_tool(self, tool_use_block, ctx):
    tool = self.tool_registry.get(tool_use_block.name)
    if tool is None:
        return ToolResultBlock(
            tool_use_id=tool_use_block.id,
            content=f"Unknown tool: {tool_use_block.name}",
            is_error=True,
        )

    result = await tool.safe_execute(tool_use_block.input, ctx)
    return ToolResultBlock(
        tool_use_id=tool_use_block.id,
        content=result.output,
        is_error=result.is_error,
    )
```

Loop -> get tool by name -> call safe_execute -> wrap in `ToolResultBlock`.

---

## 6. Why no thread safety?

Single async loop. No threads. `dict.__setitem__` is atomic in CPython.

If multi-thread harness (not blueprint), use `asyncio.Lock` or `threading.Lock` around register.

---

## 7. Pattern phai theo

### PATTERN -- Eager register at startup

All tools registered before `engine.start()`. No mid-session add.

### PATTERN -- Unique names

Prevents collision. Helpful errors.

### PATTERN -- Factory function

`create_default_registry()`. Easy customization for tests.

---

## 8. Extension

Adding tool later:

```python
class FetchUrlTool(BaseTool):
    name = "fetch_url"
    ...

# in __init__.py
def create_default_registry() -> ToolRegistry:
    registry = ToolRegistry()
    registry.register(ReadFileTool())
    registry.register(WriteFileTool())
    registry.register(BashTool())
    registry.register(FetchUrlTool())   # add here
    return registry
```

Reads in `to_api_schema` automatically.

---

## 9. Tool filtering for sub-agents

```python
def filter_registry(registry, allowed_names):
    sub = ToolRegistry()
    for name in allowed_names:
        tool = registry.get(name)
        if tool:
            sub.register(tool)
    return sub
```

Sub-agent gets filtered registry. Doesn't see full tool set.

---

## 10. Anti-pattern

> WARNING -- Mid-loop register:
>
> Cache invalidation. Prompt rebuild. Don't.

> WARNING -- Tool instance shared mutable state:
>
> Tool stateful -> concurrency issues. Make stateless or per-call.

---

## 11. LOC tally

```
ToolRegistry class: ~20
create_default_registry: ~10
            -----
Total: ~30 LOC
```

---

## 12. Related

- [tool-base-class](./tool-base-class.md)
- [chapter 4 openharness-tool-registry](../04-tool-management/openharness-tool-registry.md)
- [minimal-loop-300-loc](./minimal-loop-300-loc.md) -- uses registry
