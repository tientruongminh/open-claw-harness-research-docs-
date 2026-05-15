# AP-02 -- Tool Throws Exception to Loop

**Severity**: High

## What

Tool raises Python exception instead of returning `ToolResult(is_error=True)`.

```python
class ReadFileTool(BaseTool):
    async def execute(self, args, ctx):
        path = Path(args.path)
        if not path.exists():
            raise FileNotFoundError(f"Not found: {path}")   # WRONG
        return ToolResult(output=path.read_text())
```

## Why it's tempting

- Pythonic: "raise, don't return None / False"
- Less boilerplate
- Stack trace useful for debug

## What breaks

- Loop must catch generic Exception (Pokemon catch)
- Model doesn't see the error message in `tool_result` properly
- Model can't self-correct (response field empty or generic)
- Loop control flow disrupted
- LLM API requires `tool_result` block; missing it = 400

If loop wraps with `safe_execute` (catches all), works. But:
- Loss of specific error info
- All errors look the same

## Example failure

Without safe_execute wrapper:

```
Tool raises FileNotFoundError
Loop: unhandled, propagates up
HTTP 500 to user
Session abandoned, no recovery
```

With wrapper but caller forgot:

```
Tool raises ValueError
Loop catches: "Error: Internal error"
Model sees generic message
Can't infer original issue
```

## Fix

Always wrap exceptions in `ToolResult`:

```python
class ReadFileTool(BaseTool):
    async def execute(self, args, ctx):
        path = Path(args.path)
        try:
            content = path.read_text()
        except FileNotFoundError:
            return ToolResult(output=f"File not found: {path}", is_error=True)
        except PermissionError:
            return ToolResult(output=f"Permission denied: {path}", is_error=True)
        except UnicodeDecodeError as e:
            return ToolResult(output=f"Decode error: {e}", is_error=True)
        return ToolResult(output=content)
```

Specific errors, helpful messages, no exceptions.

Loop still uses `safe_execute` as defense for programmer bugs.

## Related ADR

- [ADR-002 ToolResult vs exception](../12-adr/adr-002-toolresult-vs-exception.md)

## Source pins

- See [chapter 4 openharness-base-tool](../04-tool-management/openharness-base-tool.md)
