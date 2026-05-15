# Tool Base Class

> **TL;DR**
>
> `BaseTool` = Abstract Base Class with 4 class attributes (name, description, input_model, is_read_only) + 1 method (`execute`). Subclasses concrete tools. Method validates args via Pydantic, returns `ToolResult`. `to_api_schema()` exports the schema for Anthropic API. ~40 LOC.

---

## 1. The class

```python
# miniharness/tools/base.py
from abc import ABC, abstractmethod
from typing import ClassVar, Type
from pydantic import BaseModel, ValidationError

from miniharness.types import ToolResult, ToolExecutionContext


class BaseTool(ABC):
    name: ClassVar[str]
    description: ClassVar[str]
    input_model: ClassVar[Type[BaseModel]]
    is_read_only: ClassVar[bool] = False

    @abstractmethod
    async def execute(
        self,
        args: BaseModel,
        context: ToolExecutionContext,
    ) -> ToolResult:
        ...

    def to_api_schema(self) -> dict:
        return {
            "name": self.name,
            "description": self.description,
            "input_schema": self.input_model.model_json_schema(),
        }

    async def safe_execute(
        self,
        raw_args: dict,
        context: ToolExecutionContext,
    ) -> ToolResult:
        try:
            args = self.input_model(**raw_args)
        except ValidationError as e:
            return ToolResult(
                output=f"Invalid arguments: {e}",
                is_error=True,
            )

        try:
            result = await self.execute(args, context)
        except Exception as e:
            return ToolResult(
                output=f"Internal error: {e}",
                is_error=True,
            )

        if not isinstance(result, ToolResult):
            return ToolResult(
                output="Tool returned non-ToolResult value",
                is_error=True,
            )

        return result
```

---

## 2. Why `safe_execute`?

Loop calls `safe_execute`. It:

1. Validates args (Pydantic).
2. Catches all exceptions.
3. Validates return type.

Tool author writes `execute`. Subclass doesn't deal with validation / safety.

Returns `ToolResult(is_error=True)` for any error -- loop never sees uncaught exception.

---

## 3. Example concrete tool -- read_file

```python
# miniharness/tools/read_file.py
from pathlib import Path
from pydantic import BaseModel, Field

from miniharness.tools.base import BaseTool
from miniharness.types import ToolResult, ToolExecutionContext


class ReadFileInput(BaseModel):
    path: str = Field(min_length=1, description="Absolute path to file")
    encoding: str = Field(default="utf-8", description="Text encoding")


class ReadFileTool(BaseTool):
    name = "read_file"
    description = "Read text contents of a file from disk."
    input_model = ReadFileInput
    is_read_only = True

    async def execute(
        self,
        args: ReadFileInput,
        context: ToolExecutionContext,
    ) -> ToolResult:
        path = Path(args.path).expanduser()
        if not path.is_absolute():
            path = Path(context.cwd) / path

        if not path.exists():
            return ToolResult(
                output=f"File not found: {path}",
                is_error=True,
            )

        try:
            content = path.read_text(encoding=args.encoding)
        except UnicodeDecodeError as e:
            return ToolResult(
                output=f"Decode error: {e}. Try encoding='binary' or 'latin-1'.",
                is_error=True,
            )

        return ToolResult(output=content)
```

~30 LOC. Clear input model, clear execute, all errors handled.

---

## 4. Example -- write_file

```python
# miniharness/tools/write_file.py
from pathlib import Path
from pydantic import BaseModel, Field

from miniharness.tools.base import BaseTool
from miniharness.types import ToolResult, ToolExecutionContext


class WriteFileInput(BaseModel):
    path: str = Field(min_length=1)
    content: str = Field(default="")
    create_parents: bool = False


class WriteFileTool(BaseTool):
    name = "write_file"
    description = "Write text content to a file. Overwrites if exists."
    input_model = WriteFileInput
    is_read_only = False

    async def execute(
        self,
        args: WriteFileInput,
        context: ToolExecutionContext,
    ) -> ToolResult:
        path = Path(args.path).expanduser()
        if not path.is_absolute():
            path = Path(context.cwd) / path

        if args.create_parents:
            path.parent.mkdir(parents=True, exist_ok=True)

        if not path.parent.exists():
            return ToolResult(
                output=f"Parent dir does not exist: {path.parent}",
                is_error=True,
            )

        path.write_text(args.content)
        return ToolResult(
            output=f"Wrote {len(args.content)} chars to {path}",
            metadata={"path": str(path), "bytes": len(args.content)},
        )
```

---

## 5. Example -- bash

```python
# miniharness/tools/bash.py
import asyncio
from pydantic import BaseModel, Field

from miniharness.tools.base import BaseTool
from miniharness.types import ToolResult, ToolExecutionContext


class BashInput(BaseModel):
    command: str = Field(min_length=1, max_length=8192)
    timeout: int = Field(default=30, ge=1, le=600)


class BashTool(BaseTool):
    name = "bash"
    description = "Run a shell command. Returns stdout + stderr."
    input_model = BashInput
    is_read_only = False

    async def execute(
        self,
        args: BashInput,
        context: ToolExecutionContext,
    ) -> ToolResult:
        proc = await asyncio.create_subprocess_shell(
            args.command,
            cwd=context.cwd,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE,
        )

        try:
            stdout, stderr = await asyncio.wait_for(
                proc.communicate(),
                timeout=args.timeout,
            )
        except asyncio.TimeoutError:
            proc.kill()
            return ToolResult(
                output=f"Command timed out after {args.timeout}s",
                is_error=True,
            )

        output = stdout.decode() + stderr.decode()
        if proc.returncode != 0:
            return ToolResult(
                output=f"Exit {proc.returncode}:\n{output}",
                is_error=True,
            )

        return ToolResult(
            output=output,
            metadata={"returncode": proc.returncode},
        )
```

3 production tools. ~100 LOC total.

---

## 6. Tool design rules

Each tool:

- One responsibility (read OR write OR exec, not multi)
- Clear name (verb_noun pattern: `read_file`, `write_file`, `bash`)
- Pydantic input with descriptions
- Returns `ToolResult` always (even errors)
- Mark `is_read_only` honestly

---

## 7. Cross-reference

This matches what we wrote about in earlier chapters:

- [chapter 4 concept-tool-as-contract](../04-tool-management/concept-tool-as-contract.md)
- [chapter 4 openharness-base-tool](../04-tool-management/openharness-base-tool.md)
- [chapter 4 openharness-tool-result](../04-tool-management/openharness-tool-result.md)

---

## 8. Test

```python
import pytest
from miniharness.tools.read_file import ReadFileTool
from miniharness.types import ToolExecutionContext


@pytest.mark.asyncio
async def test_read_file_success(tmp_path):
    f = tmp_path / "test.txt"
    f.write_text("hello")

    tool = ReadFileTool()
    result = await tool.safe_execute(
        {"path": str(f)},
        ToolExecutionContext(cwd=str(tmp_path)),
    )
    assert not result.is_error
    assert result.output == "hello"


@pytest.mark.asyncio
async def test_read_file_not_found():
    tool = ReadFileTool()
    result = await tool.safe_execute(
        {"path": "/nonexistent"},
        ToolExecutionContext(cwd="/tmp"),
    )
    assert result.is_error
    assert "not found" in result.output.lower()


@pytest.mark.asyncio
async def test_read_file_invalid_args():
    tool = ReadFileTool()
    result = await tool.safe_execute(
        {"path": ""},
        ToolExecutionContext(cwd="/tmp"),
    )
    assert result.is_error
    assert "Invalid" in result.output
```

Each tool gets these 3 tests minimum: success, error, validation.

---

## 9. Pattern phai theo

### PATTERN -- ToolResult only

Never raise to loop. Always wrap.

### PATTERN -- Validate before execute

Pydantic at boundary.

### PATTERN -- Honest is_read_only

Drives permission decisions.

### PATTERN -- Descriptive name + description

LLM relies on these to pick tools.

---

## 10. Anti-pattern

> WARNING -- Tool calls another tool:
>
> Internal complexity. Keep tools flat.

> WARNING -- Tool returns non-string output:
>
> Anthropic API content must be string. Stringify in tool.

> WARNING -- Tool runs > 30s by default:
>
> User waits. Add timeout, return partial.

---

## 11. Related

- [tool-registry-impl](./tool-registry-impl.md) -- registers these
- [permission-stub](./permission-stub.md) -- checks `is_read_only`
- [chapter 4 schema-as-contract](../04-tool-management/schema-as-contract.md)

---

## 12. LOC tally

```
base.py:      ~45
read_file.py: ~30
write_file.py:~30
bash.py:      ~40
              ----
Total:        ~145 LOC
```

Add more tools later: search_files, list_directory, fetch_url. Each ~30 LOC.
