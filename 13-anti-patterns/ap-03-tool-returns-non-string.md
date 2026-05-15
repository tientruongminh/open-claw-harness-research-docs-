# AP-03 -- Tool Returns Non-String Output

**Severity**: Medium

## What

Tool returns dict, list, custom object as `ToolResult.output`. LLM API expects string.

```python
class ListFilesTool(BaseTool):
    async def execute(self, args, ctx):
        files = list(Path(args.dir).iterdir())
        return ToolResult(output=files)   # WRONG: list, not string
```

## Why it's tempting

- Natural in code: return data, let serializer worry
- Consumers (other tools) might prefer structured
- "I'll JSON.dumps later"

## What breaks

- LLM API rejects: `content must be string`
- 400 error on next API call
- Loop fails, session unusable

## Example failure

```python
return ToolResult(output={"files": ["a.txt", "b.txt"]})
```

API call:

```json
{"role": "user", "content": [{"type": "tool_result", "content": {"files": [...]}}]}
```

Anthropic responds: `error.type=invalid_request_error; content must be a string or list of content blocks`.

## Fix

Stringify in tool. Use JSON or pretty format.

```python
class ListFilesTool(BaseTool):
    async def execute(self, args, ctx):
        files = list(Path(args.dir).iterdir())
        names = [f.name for f in files]
        output = "\n".join(names)
        return ToolResult(
            output=output,
            metadata={"file_count": len(names)},   # structured here
        )
```

Or JSON:

```python
return ToolResult(output=json.dumps({"files": names}, indent=2))
```

Model sees text. Good for vision, parse, generate.

`metadata` field on `ToolResult` for structured (passed through but not sent to LLM).

## Variant: huge output

```python
return ToolResult(output=read_500mb_log_file())   # blows context
```

Truncate explicitly:

```python
content = read_log_file()
if len(content) > 50_000:
    content = content[-50_000:] + "\n...[truncated, last 50K chars shown]"
return ToolResult(output=content)
```

## Related ADR

- [ADR-002 ToolResult vs exception](../12-adr/adr-002-toolresult-vs-exception.md)

## Source pins

- See [chapter 4 openharness-tool-result](../04-tool-management/openharness-tool-result.md)
