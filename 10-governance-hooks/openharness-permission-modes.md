# OpenHarness Permission Modes

> **TL;DR**
>
> OH has 3 permission modes: **DEFAULT** (interactive, asks user for write/exec), **PLAN** (read-only, refuses all writes), **FULL_AUTO** (yolo, no asks). Mode set at engine init. Tool checks `permission_manager.allows(tool)` before exec. Sensitive path patterns auto-denied regardless of mode. Simple but effective for CLI / dev use.

---

## 1. Mode enum

```python
from enum import Enum

class PermissionMode(Enum):
    DEFAULT = "default"
    PLAN = "plan"
    FULL_AUTO = "full-auto"
```

---

## 2. DEFAULT mode (interactive)

```
Tool: bash {command: "rm -rf /tmp/test"}
Permission Manager:
    [OH] Asking user...
    [User in terminal] Approve? (y/n/always): y
    -> Allow
```

Each write / exec tool call prompts user (in terminal CLI).

Best for: dev typing commands interactively.

---

## 3. PLAN mode (read-only)

```
Tool: write_file {path: "foo.txt", content: "..."}
Permission Manager:
    [OH] PLAN mode: write tool denied
    -> Deny: "PLAN mode active. Switch to DEFAULT to execute."
```

Tool returns `ToolResult(is_error=True, output="...PLAN mode...")`. Model sees, plans differently.

Best for: dry run, plan-then-execute, code review by agent.

---

## 4. FULL_AUTO mode

```
Tool: bash {command: "rm -rf /tmp/test"}
Permission Manager:
    [OH] FULL_AUTO: no prompt
    -> Allow
```

Anything goes. Trust the model.

Best for: CI, batch jobs, trusted environments.

---

## 5. PermissionManager class

```python
class PermissionManager:
    def __init__(self, mode: PermissionMode):
        self.mode = mode

    def allows(self, tool: BaseTool, args: BaseModel) -> AllowResult:
        # path guard first
        if self._touches_sensitive_path(tool, args):
            return AllowResult(allow=False, reason="sensitive path")

        if tool.is_read_only:
            return AllowResult(allow=True)

        # write / exec tool
        if self.mode == PermissionMode.FULL_AUTO:
            return AllowResult(allow=True)

        if self.mode == PermissionMode.PLAN:
            return AllowResult(allow=False, reason="PLAN mode")

        # DEFAULT: ask user
        return self._prompt_user(tool, args)
```

---

## 6. Sensitive path guard

Patterns (regex):

```python
SENSITIVE_PATH_PATTERNS = [
    r"~/.ssh/.*",
    r"~/.aws/.*",
    r"/etc/.*",
    r".*/\.env(\.|$)",
    r".*/credentials.*",
    r".*/secret.*",
]
```

Applied across all modes. Even FULL_AUTO won't write SSH keys.

---

## 7. Interactive prompt

CLI behavior:

```
[OpenHarness] Tool wants to run:
    Tool: bash
    Command: "rm -rf /tmp/test"

Approve? (y/n/always/never): _
```

`always` = approve this tool name for rest of session.
`never` = deny this tool name for rest of session.

---

## 8. Session-scoped overrides

```python
class PermissionManager:
    session_always: set[str]   # tools always approved
    session_never: set[str]    # tools always denied

    def _prompt_user(self, tool, args):
        if tool.name in self.session_never:
            return AllowResult(allow=False)
        if tool.name in self.session_always:
            return AllowResult(allow=True)
        # ... interactive prompt
```

Reduce user friction.

---

## 9. Programmatic override

```python
engine = QueryEngine(
    ...,
    permission_mode=PermissionMode.DEFAULT,
    auto_approve_tools=["read_file", "search_files"],
    auto_deny_tools=["delete_file"],
)
```

Pre-configure. Avoid prompts for safe ops.

---

## 10. Mode switching mid-session

```python
engine.set_permission_mode(PermissionMode.PLAN)
# ... agent plans ...
engine.set_permission_mode(PermissionMode.DEFAULT)
# ... agent executes ...
```

Useful for plan-execute workflows.

---

## 11. Limitations

| Limit | Reason |
|-------|--------|
| No per-user mode | OH single-user typically |
| No per-tenant | OH single-tenant |
| Interactive only in terminal | If embed in app, must override prompt |
| 3 modes coarse | OC has policy granularity |
| No deny reason in audit | DIY audit log |

---

## 12. Compared to OC

OC has policy function. OH has 3 modes.

OC = decide every call. OH = decide tool category.

OH simpler but coarser. Fine for CLI.

---

## 13. Pattern phai theo

### PATTERN -- Start in PLAN, escalate

Agent plans first. User approves plan. Switch to DEFAULT or FULL_AUTO for exec.

### PATTERN -- Auto-approve read

`read_file`, `search`, etc. always OK.

### PATTERN -- Sensitive path always guard

Even FULL_AUTO. Defense.

---

## 14. Anti-pattern

> WARNING -- FULL_AUTO in production:
>
> Model can fork bomb. Use DEFAULT or wrap in CI sandbox.

> WARNING -- Sensitive paths disabled:
>
> Trust nothing reads `.env`. Always on.

> WARNING -- DEFAULT in non-interactive:
>
> No TTY, prompt hangs. Use FULL_AUTO or pre-approve.

---

## 15. Related

- [permission-model](./permission-model.md)
- [openclaw-trusted-policy-deep](./openclaw-trusted-policy-deep.md)
- [chapter 4 sandbox-and-isolation](../04-tool-management/sandbox-and-isolation.md)

---

## Source pins

- `oh/src/permission_manager.py`
- `oh/src/tools/sensitive_paths.py`
