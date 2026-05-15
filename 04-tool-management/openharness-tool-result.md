# OpenHarness -- `ToolResult`

> **TL;DR**
>
> `ToolResult` (`oh/src/openharness/tools/base.py:26-32`) là **frozen dataclass** 3 field: `output: str`, `is_error: bool = False`, `metadata: dict = {}`. Tool **luôn return** ToolResult, **không throw**. Loop convert thành `ToolResultBlock` đưa vào history. `is_error=True` cho model biết tool fail. `metadata` cho phép passthrough info (latency, tokens, file path) không nằm trong output text.

---

## 1. Source

```python
@dataclass(frozen=True)
class ToolResult:
    """Normalized tool execution result."""

    output: str
    is_error: bool = False
    metadata: dict[str, Any] = field(default_factory=dict)
```

**Frozen** -- không mutate sau khi tạo. Pure value object.

---

## 2. Tại sao `frozen`

Mutating `ToolResult` giữa flow rủi ro:

- Hook `POST_TOOL_USE` mutate -> downstream confused.
- Logging side-effects.

Frozen -> immutable -> safe pass around.

Cần thay đổi -> tạo instance mới (`replace(result, output=...)` qua `dataclasses.replace`).

---

## 3. `output: str`

**Text** model sẽ thấy trong `tool_result_block`. Định dạng:

- Plain text với newline.
- Có thể là JSON serialized (model parse được).
- Không phải binary (image không bỏ vào output -- save file rồi reference path).

Convention OH:

- Success: output là kết quả thực (file content, command output, list...).
- Error: output là thông báo lỗi NL ("File not found: /tmp/x"), kèm hint.

```python
# Success
return ToolResult(output="line1\nline2\nline3")

# Error
return ToolResult(
    output="File not found: /tmp/missing. Use `glob` to find similar files.",
    is_error=True
)
```

---

## 4. `is_error: bool = False`

Flag cho model biết tool fail.

- `False` -> success, model dùng output.
- `True` -> fail, model **vẫn nhận output** nhưng biết retry / abandon.

Tại sao **không throw**:

- Loop expect tool_result always (pair với tool_use).
- Throw -> loop crash -> orphan tool_use.

Anthropic API có field `is_error` trong tool_result_block. OH map qua đó.

---

## 5. `metadata: dict[str, Any]`

Info phụ không phải text:

- Latency.
- Token usage (nếu tool gọi LLM internal -- e.g. summarizer).
- File path (nếu offload output ra file).
- Custom flag.

**Không** vào prompt model -- chỉ harness/analytics consume.

```python
return ToolResult(
    output=summary_text,
    metadata={
        "latency_ms": 234,
        "input_tokens": 1500,
        "output_tokens": 200,
        "offloaded_to": "/tmp/large-output.txt",
    }
)
```

---

## 6. Sample patterns

### Success simple

```python
return ToolResult(output=content)
```

### Error với hint

```python
return ToolResult(
    output=f"File not found: {args.path}. Use `glob` or `file_read` with absolute path.",
    is_error=True,
)
```

### Output offloaded (large)

```python
if len(content) > OFFLOAD_THRESHOLD:
    path = artifact_dir / f"{tool_name}-{uuid4()}.txt"
    path.write_text(content)
    return ToolResult(
        output=f"[Output offloaded to {path}; size {len(content)} bytes. Use file_read to inspect.]",
        metadata={"offload_path": str(path), "size": len(content)},
    )
return ToolResult(output=content)
```

### Structured output (JSON-like)

```python
import json

return ToolResult(
    output=json.dumps({
        "matches": [{"file": p, "line": l} for p, l in results],
        "total": len(results),
    }, indent=2),
)
```

---

## 7. Convert sang `ToolResultBlock`

```python
# Trong loop (_execute_tool_call):
result = await tool.execute(args, ctx)

tool_result_block = ToolResultBlock(
    tool_use_id=tool_call.id,
    content=result.output,
    is_error=result.is_error,
)
# metadata không vào history
```

`tool_use_id` match với `tool_use_block.id` -- pair invariant.

---

## 8. Edge cases

### Empty output

```python
return ToolResult(output="")
```

Hợp lệ nhưng model có thể confused. Tốt hơn:

```python
return ToolResult(output="(no matches)")
```

### Output rất dài

Risk: nhồi history -> tốn token. Loop có `_offload_tool_output_if_needed` (xem [openharness-run-query-internals](../03-agent-loop/openharness-run-query-internals.md)) tự offload.

Tool cũng có thể offload trong execute để control format pointer.

### Exception trong execute

```python
async def execute(self, args, ctx):
    try:
        ...
    except Exception as e:
        return ToolResult(output=f"Internal error: {e}", is_error=True)
```

Catch all -- không throw. Loop expect ToolResult.

Nếu thực sự throw -> `_execute_tool_call` outer try/catch convert thành ToolResult error.

---

## 9. Tracking với task_focus_state

Loop sau `tool.execute` gọi `_record_tool_carryover(...)`:

```python
def _record_tool_carryover(tool_metadata, tool_name, args, result):
    if result.is_error:
        return  # don't track failed work as verified
    if tool_name == "bash":
        _remember_verified_work(tool_metadata, f"bash: {args.command[:100]}")
    elif tool_name == "file_edit":
        _remember_active_artifact(tool_metadata, args.path)
    ...
```

`is_error` flag dùng để filter: chỉ track verified_state khi success.

---

## 10. So sánh OC

OC tool result là **object có schema lỏng** (TypeBox optional field). 3 field core:

```typescript
{
  output: string,
  isError: boolean,
  metadata?: object,
}
```

Tương đương OH. Khác:

- OC có thể có field `display` (rich render hint cho channel).
- OC metadata thường có `usage` (token tracking inline).

---

## 11. Anti-pattern

⚠️ Tool throw thay vì return error:

```python
async def execute(self, args, ctx):
    if not args.path:
        raise ValueError("path required")  # BAD
```

Loop sẽ catch, nhưng error semantic lost (model thấy generic "tool error" thay vì specific message).

✅ Return ToolResult explicit:

```python
if not args.path:
    return ToolResult(output="path is required", is_error=True)
```

---

⚠️ Mutate ToolResult sau khi tạo:

```python
result = await tool.execute(...)
result.metadata["modified"] = True  # FrozenInstanceError
```

Frozen guard against this.

✅ Tạo instance mới:

```python
from dataclasses import replace
new = replace(result, metadata={**result.metadata, "modified": True})
```

---

⚠️ Output binary trong text:

```python
return ToolResult(output=image_bytes.decode("latin-1"))  # BAD
```

Model không xử lý được. Save file rồi reference.

---

## 12. Mental model

```
+----------------+
|  tool.execute  |
+-------+--------+
        |
        v
+----------------+
|  ToolResult    |
|  (frozen)      |
|  - output: str |
|  - is_error    |
|  - metadata    |
+-------+--------+
        |
        v
+----------------+
| loop converts  |
| to ToolResult- |
| Block, appends |
| to history     |
+----------------+
```

---

## Related

- [concept-tool-as-contract](./concept-tool-as-contract.md) -- concept
- [openharness-base-tool](./openharness-base-tool.md) -- BaseTool
- [openharness-tool-context](./openharness-tool-context.md) -- context
- [openharness-run-query-internals](../03-agent-loop/openharness-run-query-internals.md) -- _offload_tool_output_if_needed

---

## Source pins

- `oh/src/openharness/tools/base.py:26-32` -- ToolResult
- `oh/src/openharness/engine/messages.py` -- ToolResultBlock
- `oh/src/openharness/engine/query.py:518-560` -- _offload_tool_output_if_needed
