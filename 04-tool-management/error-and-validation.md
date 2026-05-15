# Tool Error & Validation -- Bao Loop Luon Hop Le

> **TL;DR**
>
> Tool fail la **chuyen binh thuong** -- agent moi turn co the call sai args, network drop, file not found. Quan trong la **fail cho dung cach**: (1) Pydantic/TypeBox validate input truoc khi execute; (2) Tool tra `ToolResult(is_error=True)` khong throw; (3) Loop convert error thanh `tool_result` block voi `is_error: true` -- model nhin thay va self-correct; (4) Khong bao gio leave `tool_use` orphan trong history (api se reject). Xu ly dung = loop ben + model hoc cach goi tool.

---

## 1. Cac loai loi tool

| Loai | Vi du | Xu ly |
|------|-------|-------|
| **Validation** | Args sai schema | Pydantic raise -> loop catch -> tool_result is_error |
| **Permission** | Path denied | Checker block -> tool_result is_error voi reason |
| **Runtime** | File not found, network drop | Tool catch exception -> ToolResult is_error |
| **Timeout** | Tool chay qua lau | Loop kill -> tool_result is_error |
| **Crash** | Tool throw uncaught | Loop catch -> tool_result is_error "internal" |

Tat ca **deu phai end up la `tool_result` block** voi `is_error: true`.

---

## 2. Validation layer

### OpenHarness -- Pydantic

```python
class ReadFileInput(BaseModel):
    path: str = Field(description="File path to read")
    encoding: str = "utf-8"

class ReadFileTool(BaseTool):
    name = "read_file"
    input_model = ReadFileInput

    async def execute(self, args: ReadFileInput, ctx):
        # args ALREADY validated -- Pydantic raised if invalid
        ...
```

Loop:

```python
try:
    args_obj = tool.input_model(**tool_call.input)
except ValidationError as e:
    return ToolResultBlock(
        content=f"Invalid args: {e}",
        is_error=True,
    )
result = await tool.execute(args_obj, ctx)
```

Model thay error -> usually re-call tool voi args dung.

### OpenClaw -- TypeBox

```typescript
const inputSchema = Type.Object({
    path: Type.String(),
});

const validator = TypeCompiler.Compile(inputSchema);
const errors = [...validator.Errors(args)];
if (errors.length > 0) {
    return { content: `Invalid: ${errors[0].message}`, isError: true };
}
```

Cung pattern.

---

## 3. Runtime error inside tool

### Tot

```python
async def execute(self, args, ctx):
    try:
        data = await fs.read(args.path)
        return ToolResult(output=data)
    except FileNotFoundError:
        return ToolResult(output=f"File not found: {args.path}", is_error=True)
    except PermissionError as e:
        return ToolResult(output=f"Permission denied: {e}", is_error=True)
    except Exception as e:
        return ToolResult(output=f"Unexpected: {e}", is_error=True)
```

### Khong tot

```python
async def execute(self, args, ctx):
    data = await fs.read(args.path)  # Uncaught -> loop catch
    return ToolResult(output=data)
```

Tool **nen** catch error specific va return ro rang. Loop catch generic Exception la safety net, **khong** primary path.

---

## 4. Loop-level safety net

`run_query._execute_tool_call`:

```python
async def _execute_tool_call(context, tool_call):
    tool = context.tool_registry.get(tool_call.name)
    if tool is None:
        return ToolResultBlock(..., is_error=True)

    try:
        args = tool.input_model(**tool_call.input)
    except ValidationError as e:
        return ToolResultBlock(..., is_error=True, content=str(e))

    try:
        result = await tool.execute(args, ctx)
    except Exception as e:
        logger.exception("Tool crashed")
        return ToolResultBlock(..., is_error=True, content=f"internal: {e}")

    if not isinstance(result, ToolResult):
        return ToolResultBlock(..., is_error=True, content="invalid result type")

    return ToolResultBlock(
        content=result.output,
        is_error=result.is_error,
    )
```

**4 lop catch**: name lookup, validation, execution, type check. Loop **luon** tra ve `ToolResultBlock`.

---

## 5. Invariant -- tool_use va tool_result phai paired

Anthropic API rule: moi `tool_use` block trong history phai co `tool_result` block tuong ung **ngay tiep theo**. Neu khong:

```
API error: tool_use without matching tool_result
```

Compaction can phai giu pair (xem [auto-compaction](../03-agent-loop/concept-the-loop.md)). Error handling cung phai dam bao **luon** emit tool_result.

### Tinh huong nguy hiem

```
1. Model: tool_use (id=abc, name=read_file)
2. Loop: tool.execute throws uncaught error
3. Loop crashes
4. History co tool_use abc, KHONG co tool_result abc
5. Next turn -> API reject "orphan tool_use"
```

Fix: try/except bao toan bo execution, return error tool_result.

---

## 6. Error visibility cho model

`is_error: true` cho model biet co loi. Nhung **content** moi la tin huu ich.

### Bad content

```
"Error"
```

Khong action able. Model khong biet retry kieu gi.

### OK content

```
"File not found: /tmp/foo.txt"
```

Model hieu file khong ton tai. Co the search file khac.

### Excellent content

```
"File not found: /tmp/foo.txt. Did you mean /tmp/foo.md or /home/user/foo.txt?"
```

Suggest fix. Model retry truc tiep voi gop y.

Hoi error message **luon viet cho model doc**, khong phai cho dev debug.

---

## 7. Validation error model self-correct

Test thuong gap:

```
Turn 1: model calls read_file({"file": "x.txt"})  # SAI -- key la "path"
        -> ValidationError: missing 'path'
        -> tool_result is_error=true "Invalid: path is required"
Turn 2: model calls read_file({"path": "x.txt"})  # DUNG
        -> success
```

Loop ben vung khi error message ro -> model hoc trong 1 retry.

---

## 8. Timeout

### OpenHarness

```python
try:
    result = await asyncio.wait_for(
        tool.execute(args, ctx),
        timeout=tool.timeout_seconds or 30,
    )
except asyncio.TimeoutError:
    return ToolResultBlock(
        content=f"Tool {tool.name} timeout after {timeout}s",
        is_error=True,
    )
```

### OpenClaw

4-layer timeout (tool, turn, session, stuck). Tool layer: `oc/docs/concepts/agent-runtimes.md`.

---

## 9. Retry strategy

Tool **co the** retry **noi bo**:

```python
async def execute(self, args, ctx):
    for attempt in range(3):
        try:
            return ToolResult(output=await fetch(args.url))
        except NetworkError as e:
            if attempt == 2:
                return ToolResult(output=f"Network failed: {e}", is_error=True)
            await asyncio.sleep(2 ** attempt)
```

Hoac de **model retry** o turn moi (don gian hon nhung ton turn). Chon dua tren idempotency va cost.

---

## 10. Pattern phai theo

### PATTERN -- Catch specific exceptions

Khong dung `except Exception:` chung chung. Catch tung loai, return message cu the.

### PATTERN -- Error message la model-readable

Viet cho model **hieu va retry**. Khong dung stack trace, jargon.

### PATTERN -- Log local, return clean

```python
except SomeError as e:
    logger.exception("read_file failed for %s", args.path)
    return ToolResult(output=f"Cannot read {args.path}: file not found", is_error=True)
```

Log full chi tiet de dev debug. Output cho model gon, action able.

---

## 11. Anti-pattern

> WARNING -- Throw exception thay vi return ToolResult:
>
> Loop catch duoc nhung mat info -- generic message. Khong giup model retry.

> WARNING -- Error message generic:
>
> ```
> ToolResult(output="error", is_error=True)
> ```
>
> Model khong biet sai gi. Vo dung.

> WARNING -- Khong distinguish recoverable vs not:
>
> Network timeout (retry duoc) khac voi "schema invalid" (must fix args). Message phai phan biet de model behavior khac.

> WARNING -- Leave tool_use orphan:
>
> Loop crash sau khi model emit tool_use, khong co tool_result -> next turn fail. **Always** emit tool_result, ke ca khi crash.

---

## 12. Test error paths

```python
async def test_read_file_not_found():
    tool = ReadFileTool()
    result = await tool.execute(
        ReadFileInput(path="/nonexistent"),
        FakeCtx(),
    )
    assert result.is_error
    assert "not found" in result.output.lower()

async def test_validation_error():
    tool = ReadFileTool()
    with pytest.raises(ValidationError):
        ReadFileInput()  # missing path
```

Test happy va sad path. Sad path quan trong hon vi model thuong sai args.

---

## 13. Related

- [openharness-tool-result](./openharness-tool-result.md) -- ToolResult contract
- [openharness-base-tool](./openharness-base-tool.md) -- input_model validation
- [openclaw-streaming-events](../03-agent-loop/openclaw-streaming-events.md) -- error event
- [concept-the-loop](../03-agent-loop/concept-the-loop.md) -- tool_use/result invariant
- [chapter 5 compaction-rules](../05-context-memory/compaction-pair-rule.md) -- pair invariant

---

## Source pins

- `oh/src/openharness/engine/query.py` -- _execute_tool_call
- `oh/src/openharness/tools/base.py:20-32` -- ToolResult
- `oh/src/openharness/permissions/checker.py` -- block reasons
- `oc/docs/concepts/agent-runtimes.md` -- 4-layer timeout
- `oc/docs/concepts/compaction.md:17-20` -- pair rule
