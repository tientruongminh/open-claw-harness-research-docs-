# ADR-002 -- ToolResult vs Exception

## Status

Accepted.

## Context

When a tool fails, options:

A. Raise exception. Loop catches.

B. Return `ToolResult(is_error=True, output="...")`. Loop reads.

Loop sees model expects `tool_result` block. If tool throws to loop, loop must:
- Catch
- Wrap as `tool_result(is_error=True)`
- Continue

Same flow either way. Difference: control flow + error visibility.

## Decision

**Tools return `ToolResult` always, never raise to loop.**

Tool author wraps internal errors in try/except, returns `ToolResult(is_error=True, output=...)`.

```python
async def execute(self, args, ctx):
    try:
        content = path.read_text()
    except FileNotFoundError:
        return ToolResult(output=f"Not found: {args.path}", is_error=True)
    return ToolResult(output=content)
```

Loop wraps in `safe_execute` to catch programmer error (uncaught exception).

## Consequences

### Positive

- Loop never gets uncaught exception in normal path
- Model sees error message in `tool_result`, can self-correct
- Easier to test: `assert result.is_error`
- No exception type taxonomy needed

### Negative

- Boilerplate in every tool (try/except)
- Easy to forget, leak exception
- Some Python idioms (raise) discouraged

### Mitigation

`safe_execute` wrapper catches uncaught exceptions:

```python
async def safe_execute(self, raw_args, ctx):
    try:
        result = await self.execute(args, ctx)
    except Exception as e:
        return ToolResult(output=str(e), is_error=True)
```

Defense in depth.

## Alternatives considered

- **Raise exception, loop wraps**: Simpler tool code. Loop more complex. Risk of leak.
- **Mixed**: Recoverable -> ToolResult. Unrecoverable -> raise. Confusing.

## Source pins

- `oh/src/tools/base.py:execute`
- `oc/src/tool-runner.ts`
