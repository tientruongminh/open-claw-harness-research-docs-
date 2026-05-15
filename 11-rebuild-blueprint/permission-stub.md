# Permission Manager Stub

> **TL;DR**
>
> Stub `PermissionManager` with 3 modes (DEFAULT, PLAN, FULL_AUTO) + path guard list. Per-tool check before exec. Returns `AllowResult(allow, reason)`. Sensitive path patterns deny regardless of mode. ~40 LOC. Minimal but functional. Real production needs more (covered chapter 10).

---

## 1. The class

```python
# miniharness/permission.py
import re
from dataclasses import dataclass
from enum import Enum
from pathlib import Path

from miniharness.tools.base import BaseTool


class PermissionMode(Enum):
    DEFAULT = "default"
    PLAN = "plan"
    FULL_AUTO = "full-auto"


SENSITIVE_PATH_PATTERNS = [
    r"~/.ssh/.*",
    r"~/.aws/.*",
    r"~/.gnupg/.*",
    r"/etc/.*",
    r".*/\.env(\..*|$)",
    r".*/credentials.*",
    r".*/secrets?.*",
    r".*/[Pp]rivate[Kk]ey.*",
]


@dataclass
class AllowResult:
    allow: bool
    reason: str = ""


class PermissionManager:
    def __init__(self, mode: PermissionMode = PermissionMode.DEFAULT):
        self.mode = mode

    def allows(self, tool: BaseTool, raw_args: dict) -> AllowResult:
        # 1. path guard (always on, regardless of mode)
        if self._touches_sensitive_path(tool, raw_args):
            return AllowResult(False, "sensitive path access denied")

        # 2. read-only: always OK
        if tool.is_read_only:
            return AllowResult(True)

        # 3. mode check for write/exec
        if self.mode == PermissionMode.FULL_AUTO:
            return AllowResult(True)

        if self.mode == PermissionMode.PLAN:
            return AllowResult(False, "PLAN mode active: tool blocked")

        # DEFAULT mode: ask user (terminal prompt)
        return self._prompt_user(tool, raw_args)

    def _touches_sensitive_path(self, tool: BaseTool, raw_args: dict) -> bool:
        path = raw_args.get("path") or raw_args.get("file") or raw_args.get("filename")
        if not path:
            return False
        abs_path = str(Path(path).expanduser().resolve())
        for pat in SENSITIVE_PATH_PATTERNS:
            if re.match(pat, abs_path):
                return True
        return False

    def _prompt_user(self, tool: BaseTool, raw_args: dict) -> AllowResult:
        print(f"\n[Permission] Tool wants to run:")
        print(f"  Tool: {tool.name}")
        print(f"  Args: {raw_args}")
        response = input("Approve? (y/n): ").strip().lower()
        if response == "y":
            return AllowResult(True)
        return AllowResult(False, "user denied")
```

~55 LOC. Path guard, mode check, prompt for DEFAULT.

---

## 2. Behavior matrix

| Mode | read_file | write_file | bash | write to ~/.ssh |
|------|-----------|-----------|------|----------------|
| DEFAULT | Allow | Ask | Ask | Deny |
| PLAN | Allow | Deny | Deny | Deny |
| FULL_AUTO | Allow | Allow | Allow | Deny |

Path guard wins.

---

## 3. Usage in loop

```python
# in engine.py
for tool_use_block in response.tool_uses:
    decision = self.permission.allows(
        self.tool_registry.get(tool_use_block.name),
        tool_use_block.input,
    )
    if not decision.allow:
        result = ToolResultBlock(
            tool_use_id=tool_use_block.id,
            content=f"Permission denied: {decision.reason}",
            is_error=True,
        )
    else:
        result = await self._dispatch_tool(tool_use_block, ctx)
    # append result
```

---

## 4. Session-scoped overrides

```python
class PermissionManager:
    def __init__(self, mode):
        self.mode = mode
        self.session_always = set()
        self.session_never = set()

    def _prompt_user(self, tool, raw_args):
        if tool.name in self.session_never:
            return AllowResult(False, "session-blacklisted")
        if tool.name in self.session_always:
            return AllowResult(True)

        print(f"...prompt as before...")
        response = input("Approve? (y/n/always/never): ").strip().lower()
        if response == "always":
            self.session_always.add(tool.name)
            return AllowResult(True)
        if response == "never":
            self.session_never.add(tool.name)
            return AllowResult(False, "user said never")
        if response == "y":
            return AllowResult(True)
        return AllowResult(False, "user denied")
```

Reduce friction. Reset on session start.

---

## 5. Programmatic pre-approve

```python
class PermissionManager:
    def __init__(self, mode, auto_approve=None, auto_deny=None):
        self.mode = mode
        self.session_always = set(auto_approve or [])
        self.session_never = set(auto_deny or [])
```

Constructor pre-load. Useful for batch / CI:

```python
manager = PermissionManager(
    mode=PermissionMode.FULL_AUTO,
    auto_deny=["bash"],   # disable bash entirely
)
```

---

## 6. Test

```python
def test_read_always_allow():
    pm = PermissionManager(PermissionMode.DEFAULT)
    tool = ReadFileTool()
    assert pm.allows(tool, {"path": "/tmp/x"}).allow


def test_plan_blocks_write():
    pm = PermissionManager(PermissionMode.PLAN)
    tool = WriteFileTool()
    result = pm.allows(tool, {"path": "/tmp/x", "content": "y"})
    assert not result.allow
    assert "PLAN" in result.reason


def test_sensitive_path_blocked():
    pm = PermissionManager(PermissionMode.FULL_AUTO)
    tool = ReadFileTool()
    result = pm.allows(tool, {"path": "~/.ssh/id_rsa"})
    assert not result.allow
    assert "sensitive" in result.reason.lower()


def test_full_auto_allows_write():
    pm = PermissionManager(PermissionMode.FULL_AUTO)
    tool = WriteFileTool()
    assert pm.allows(tool, {"path": "/tmp/x", "content": "y"}).allow
```

4 critical paths covered.

---

## 7. Pattern phai theo

### PATTERN -- Path guard always on

Even FULL_AUTO. Defense.

### PATTERN -- Read-only auto-allow

90% of calls. Reduce friction.

### PATTERN -- Mode = global per session

Don't randomize mid-session.

### PATTERN -- Verbose denial reasons

Help user / model understand.

---

## 8. Anti-pattern

> WARNING -- Trust path arg blindly:
>
> User passes `../../../etc/passwd`. Resolve first.

> WARNING -- Hardcoded approval secret:
>
> `if env == "test": always_allow`. Backdoor.

> WARNING -- Slow permission check:
>
> Sub-second OK. DB query per call = too slow.

---

## 9. Production extension

For real prod:

- Add policy function (chapter 10)
- Add per-user / per-tenant
- Audit denies
- Multi-channel approval (not just terminal)
- Async approval (futures)

This blueprint = minimal demonstration.

---

## 10. LOC tally

```
permission.py: ~55 LOC
```

---

## 11. Related

- [chapter 10 openharness-permission-modes](../10-governance-hooks/openharness-permission-modes.md)
- [chapter 10 permission-model](../10-governance-hooks/permission-model.md)
- [tool-base-class](./tool-base-class.md) -- supplies `is_read_only`
- [minimal-loop-300-loc](./minimal-loop-300-loc.md)
