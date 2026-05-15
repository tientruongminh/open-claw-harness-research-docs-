# MEMORY.md Injection

> **TL;DR**
>
> Memory module = read `MEMORY.md` from project (walk up parent dirs) or `~/.miniharness/MEMORY.md` global. Cap at 5K chars. Inject into system prompt. Plus 2 tools: `add_memory_entry` and `remove_memory_entry` for agent to maintain memory. ~80 LOC.

---

## 1. The module

```python
# miniharness/memory.py
import os
import re
from pathlib import Path


MEMORY_FILENAME = "MEMORY.md"
GLOBAL_MEMORY = Path.home() / ".miniharness" / MEMORY_FILENAME
MEMORY_CAP = 5000   # chars


def find_project_memory(cwd: str | None = None) -> Path | None:
    cur = Path(cwd or os.getcwd()).resolve()
    for parent in [cur, *cur.parents]:
        candidate = parent / MEMORY_FILENAME
        if candidate.exists():
            return candidate
    return None


def load_memory(cwd: str | None = None) -> str:
    parts = []

    if GLOBAL_MEMORY.exists():
        parts.append(GLOBAL_MEMORY.read_text())

    project = find_project_memory(cwd)
    if project:
        parts.append(project.read_text())

    full = "\n\n---\n\n".join(parts)
    if len(full) > MEMORY_CAP:
        # truncate, prefer keeping last (more recent)
        full = "... [truncated] ...\n\n" + full[-MEMORY_CAP:]
    return full
```

---

## 2. Walk-up discovery

```python
find_project_memory("/Users/me/projects/myapp/src/utils")
# checks:
#   /Users/me/projects/myapp/src/utils/MEMORY.md
#   /Users/me/projects/myapp/src/MEMORY.md
#   /Users/me/projects/myapp/MEMORY.md  <-- found here
#   /Users/me/projects/MEMORY.md
#   /Users/me/MEMORY.md
#   /Users/MEMORY.md
#   /MEMORY.md
```

Project root usually has MEMORY.md. Discover automatically.

---

## 3. Use in prompt

```python
# in engine init
from miniharness.memory import load_memory
from miniharness.prompt import build_system_prompt

mem = load_memory(cwd="/Users/me/myapp")
prompt = build_system_prompt(cwd="/Users/me/myapp", memory_content=mem)
```

Memory content injected. Prompt grows by ~1250 tokens max.

---

## 4. Tool: add_memory_entry

```python
# miniharness/tools/memory_tools.py
import fcntl
import time
from pathlib import Path
from pydantic import BaseModel, Field
from miniharness.tools.base import BaseTool
from miniharness.types import ToolResult, ToolExecutionContext
from miniharness.memory import find_project_memory, GLOBAL_MEMORY


class AddMemoryEntryInput(BaseModel):
    entry: str = Field(min_length=1, max_length=1000)
    scope: str = Field(default="project", pattern="^(project|global)$")


class AddMemoryEntryTool(BaseTool):
    name = "add_memory_entry"
    description = "Append a bullet to MEMORY.md. Use for facts to remember across sessions."
    input_model = AddMemoryEntryInput
    is_read_only = False

    async def execute(self, args, ctx):
        if args.scope == "global":
            path = GLOBAL_MEMORY
            path.parent.mkdir(parents=True, exist_ok=True)
        else:
            project_path = find_project_memory(ctx.cwd) or Path(ctx.cwd) / "MEMORY.md"
            path = project_path

        timestamp = time.strftime("%Y-%m-%d")
        line = f"- ({timestamp}) {args.entry.strip()}\n"

        # file lock + atomic-ish append
        with open(path, "a+") as f:
            fcntl.flock(f.fileno(), fcntl.LOCK_EX)
            f.write(line)
            f.flush()
            fcntl.flock(f.fileno(), fcntl.LOCK_UN)

        return ToolResult(output=f"Added entry to {path}")
```

---

## 5. Tool: remove_memory_entry

```python
class RemoveMemoryEntryInput(BaseModel):
    contains: str = Field(min_length=1, description="Substring to match line to remove")
    scope: str = Field(default="project", pattern="^(project|global)$")


class RemoveMemoryEntryTool(BaseTool):
    name = "remove_memory_entry"
    description = "Remove a line from MEMORY.md by substring match."
    input_model = RemoveMemoryEntryInput
    is_read_only = False

    async def execute(self, args, ctx):
        path = GLOBAL_MEMORY if args.scope == "global" else (
            find_project_memory(ctx.cwd) or Path(ctx.cwd) / "MEMORY.md"
        )
        if not path.exists():
            return ToolResult(output="MEMORY.md not found")

        with open(path, "r+") as f:
            fcntl.flock(f.fileno(), fcntl.LOCK_EX)
            lines = f.readlines()
            new_lines = [l for l in lines if args.contains not in l]
            removed = len(lines) - len(new_lines)
            f.seek(0)
            f.truncate()
            f.writelines(new_lines)
            f.flush()
            fcntl.flock(f.fileno(), fcntl.LOCK_UN)

        return ToolResult(output=f"Removed {removed} matching line(s) from {path}")
```

---

## 6. Register tools

```python
# in miniharness/tools/__init__.py
def create_default_registry() -> ToolRegistry:
    registry = ToolRegistry()
    registry.register(ReadFileTool())
    registry.register(WriteFileTool())
    registry.register(BashTool())
    registry.register(AddMemoryEntryTool())
    registry.register(RemoveMemoryEntryTool())
    return registry
```

Now agent can add / remove memory facts.

---

## 7. Test

```python
def test_load_memory_project(tmp_path):
    mem = tmp_path / "MEMORY.md"
    mem.write_text("- project uses pytest\n- main branch is `main`\n")

    content = load_memory(cwd=str(tmp_path))
    assert "pytest" in content
    assert "main branch" in content


def test_load_memory_cap(tmp_path):
    mem = tmp_path / "MEMORY.md"
    mem.write_text("a" * 10000)
    content = load_memory(cwd=str(tmp_path))
    assert len(content) <= MEMORY_CAP + 50   # +preamble
    assert "truncated" in content


def test_add_memory_entry(tmp_path, mh_engine):
    ctx = ToolExecutionContext(cwd=str(tmp_path))
    tool = AddMemoryEntryTool()
    await tool.safe_execute({"entry": "important fact"}, ctx)
    content = (tmp_path / "MEMORY.md").read_text()
    assert "important fact" in content


def test_remove_memory_entry(tmp_path):
    mem = tmp_path / "MEMORY.md"
    mem.write_text("- keep this\n- remove this\n")
    ctx = ToolExecutionContext(cwd=str(tmp_path))
    tool = RemoveMemoryEntryTool()
    await tool.safe_execute({"contains": "remove this"}, ctx)
    content = mem.read_text()
    assert "keep this" in content
    assert "remove this" not in content
```

---

## 8. Pattern phai theo

### PATTERN -- Walk-up discovery

Project root auto-found.

### PATTERN -- Global + project layering

Both inject. Project specific overrides global.

### PATTERN -- Hard cap

5K chars. Don't blow context.

### PATTERN -- File lock for write

Multi-process safe.

### PATTERN -- Atomic-ish append

`open(a)` + `flush` + `fsync` (omitted here, add for paranoid).

---

## 9. Anti-pattern

> WARNING -- Unbounded MEMORY.md:
>
> 50K chars -> 12K tokens per turn. Cost explodes. Cap.

> WARNING -- Memory write without lock:
>
> Concurrent harness instances corrupt.

> WARNING -- Memory in JSON:
>
> Hard to read for humans. Markdown stays readable.

---

## 10. Slug notes (future)

For larger knowledge: slug notes `memory/<topic>.md`. Tool `memory_search`, `memory_read_note`. Not injected. On-demand.

Out of scope for blueprint. See [chapter 5 openharness-memory-slug-notes](../05-context-memory/openharness-memory-slug-notes.md).

---

## 11. LOC tally

```
memory.py: ~30
memory_tools.py: ~50
            ----
Total: ~80
```

---

## 12. Related

- [system-prompt-builder](./system-prompt-builder.md) -- injects memory
- [tool-base-class](./tool-base-class.md)
- [chapter 5 openharness-memory-md](../05-context-memory/openharness-memory-md.md)
- [chapter 5 bootstrap-injection-pattern](../05-context-memory/bootstrap-injection-pattern.md)
