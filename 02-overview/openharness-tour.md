# OpenHarness -- One-page Tour

> **TL;DR**
>
> OpenHarness là **reference agent harness Python** tham chiếu, ~6k LOC core, ưu tiên đọc-hiểu trong 1 ngày. Form factor: **1 process** chạy CLI/TUI, không daemon, không multi-channel. `QueryEngine` là class trung tâm sở hữu conversation history + tool-aware model loop. Ship 43 built-in tool (file, shell, search, web, MCP, swarm, ...) và 3 permission mode (`default` / `plan` / `full_auto`). Phù hợp để học pattern, fork làm CLI tool, embed vào script.

---

## 1. Hệ ở đâu

| | |
|---|---|
| **Repo** | `/home/tiencd/code/OpenHarness` |
| **Stack** | Python, Pydantic, asyncio |
| **Form factor** | 1 process Python (CLI/TUI), không daemon |
| **Định vị** | Open-source reference, ưu tiên dạy + fork |
| **Entry** | `oh/src/openharness/__main__.py`, `oh/src/openharness/cli.py` |

---

## 2. Bức tranh kiến trúc

```
                    +---------------------------+
                    |       openharness         |
                    |       (1 Python process)  |
                    +---------------------------+
                                  |
        +---------------------+---+----------------+
        |                     |                    |
+---------------+    +---------------+    +-----------------+
| QueryEngine   |    | ToolRegistry  |    | MemoryManager   |
| (loop owner)  |    | (43 tools)    |    | (MEMORY.md)     |
+---------------+    +---------------+    +-----------------+
        |                     |                    |
        +----------+----------+--------+-----------+
                   |                   |
            +-------------+    +---------------+
            | ApiClient   |    | PermissionChk |
            | (provider)  |    | (3 modes)     |
            +-------------+    +---------------+
                   |
                   v
            Anthropic / OpenAI / vLLM / ...
```

Process duy nhất, không có Gateway daemon, không có channel plugin. Người dùng tương tác qua CLI (stdin/stdout) hoặc TUI (textual).

---

## 3. `QueryEngine` -- class trung tâm

`oh/src/openharness/engine/query_engine.py`. Sở hữu:

```python
class QueryEngine:
    _messages: list[ConversationMessage]    # in-process history
    _tool_registry: ToolRegistry
    _memory_manager: MemoryManager
    _permission_checker: PermissionChecker
    _api_client: ApiClient
    _hooks: HookManager
    ...

    async def submit_message(self, user_input: str) -> AsyncIterator[StreamEvent]:
        ...
```

`submit_message` là entry point cho 1 lượt user, return async generator `StreamEvent` (text_delta, tool_use, error, completed).

Bên trong nó gọi `run_query(...)` trong `oh/src/openharness/engine/query.py` -- core loop.

---

## 4. Dòng chảy 1 lượt trả lời (run_query)

```
1. user_input -> append vào _messages (role=user)
2. Sanitize history (xoá orphan tool_use)
3. Build system prompt (base + environment + CLAUDE.md + AGENTS.md discovery)
4. Detect: prompt cache hit? Maybe trim head if not.
5. Call ApiClient.stream(messages, tools=registry.to_api_schema())
6. As model streams:
   - text_delta -> yield to caller
   - tool_use -> capture + queue
7. After model stops:
   - If has tool_use -> for each tool_call:
     a. PermissionChecker.check(tool, args)
     b. If denied -> append tool_result(error="denied"), continue
     c. If approval needed (default mode + mutating) -> ask user
     d. Execute tool.execute(args, ctx) -> ToolResult
     e. Append tool_result to messages
   - Loop back to step 5 (next turn)
8. If no tool_use OR max_turns reached -> stream done event, exit
9. Auto-compact check (token usage > threshold OR error pattern match)
10. Yield final completion event
```

Chi tiết: [openharness-submit-message](../03-agent-loop/openharness-submit-message.md), [openharness-run-query-internals](../03-agent-loop/openharness-run-query-internals.md).

---

## 5. `BaseTool` -- contract của tool

`oh/src/openharness/tools/base.py:35-90`. Mọi tool subclass:

```python
class BaseTool(ABC):
    name: str                          # immutable
    description: str                   # NL description, model đọc
    input_model: type[BaseModel]       # Pydantic schema
    is_read_only: bool = False         # gate permission tier

    @abstractmethod
    async def execute(
        self, arguments: BaseModel, context: ToolExecutionContext,
    ) -> ToolResult: ...

    def to_api_schema(self) -> dict:    # convert sang OpenAI tool spec
        ...
```

`ToolRegistry` là dict `name -> BaseTool`. Khi model trả `tool_call`, registry lookup, validate args với `input_model`, gọi `execute`.

43 built-in tool grouped theo 11 chủ đề -- xem [glossary-tools](../01-foundations/glossary-tools.md).

---

## 6. Memory -- `MEMORY.md` + slug notes

`oh/src/openharness/memory/manager.py`. Cấu trúc:

```
workspace/
├── MEMORY.md          # curated, auto-inject vào system prompt
├── memory/
│   ├── claude-md-paths.md
│   ├── project-notes.md
│   └── <slug>.md      # slug-based notes, KHÔNG inject, search bằng tool
└── CLAUDE.md          # project-level context, auto-inject (như AGENTS.md)
```

`add_memory_entry` / `remove_memory_entry` dùng:

- `exclusive_file_lock` (per-file flock) để chống race.
- `atomic_write_text` (write tmp + rename) để chống half-written.

`_schedule_auto_dream`: background task consolidate khi idle.

Chi tiết: [openharness-memory-manager](../05-context-memory/openharness-memory-manager.md), [openharness-file-lock-pattern](../05-context-memory/openharness-file-lock-pattern.md).

---

## 7. Permission -- 3 mode

`oh/src/openharness/permissions/modes.py`:

| Mode | Hành vi |
|------|---------|
| `default` | Mutating tool -> hỏi user (interactive). Read-only -> auto-allow. |
| `plan` | Chỉ tool read-only được phép. Mutating bị block. |
| `full_auto` | Allow tất cả không hỏi (CI/headless). |

PermissionChecker (`oh/src/openharness/permissions/checker.py`):

- Kiểm tra `denied_tools` / `allowed_tools` trước.
- Kiểm tra `SENSITIVE_PATH_PATTERNS` (hard-deny dù allowlist): `.env`, `.ssh/`, `~/.aws/`, ...
- Kiểm tra `path_rules` (per-tool path filter).
- Kiểm tra `denied_commands` (regex pattern cho shell).

Chi tiết: [openharness-permission-checker](../10-governance-hooks/openharness-permission-checker.md).

---

## 8. Hook events

`oh/src/openharness/hooks/events.py`. 6+ event:

- `PRE_TOOL_USE` -- trước khi gọi tool
- `POST_TOOL_USE` -- sau khi tool xong
- `PRE_MODEL_CALL` -- trước khi gọi model
- `POST_MODEL_CALL` -- sau khi model trả
- `ON_USER_MESSAGE` -- khi user nhập
- `ON_AGENT_OUTPUT` -- khi agent xuất

Hook là **function callback** đăng ký vào `HookManager`, không phải plugin riêng. Đơn giản hơn OpenClaw nhưng kém isolation.

Chi tiết: [openharness-hook-events](../10-governance-hooks/openharness-hook-events.md).

---

## 9. System prompt assembly

`oh/src/openharness/prompts/system_prompt.py`:

1. Base prompt (`oh/src/openharness/prompts/__init__.py` -- string template).
2. Environment section (cwd, git status, date, OS).
3. Discover `CLAUDE.md` / `AGENTS.md` trong cwd và parents -> inject.
4. Append `MEMORY.md` (nếu có).
5. Tool descriptions từ `to_api_schema()`.

Stable head (base + env + bootstrap files) + volatile tail (current messages). Cache boundary ngầm.

Chi tiết: [openharness-base-prompt](../06-prompt-skills/openharness-base-prompt.md).

---

## 10. Auto-compaction

`oh/src/openharness/engine/query.py`. Kích hoạt khi:

1. Token usage > threshold (cấu hình).
2. Error API match 1 trong 14 pattern (context_length_exceeded, prompt is too long, ...).

Khi trigger:

- Tóm tắt N message cũ thành 1 message.
- Giữ tool_use/tool_result pair (không xé).
- Giữ identifier (UUID, hash).
- Replace history bằng successor.

Chi tiết: [openharness-run-query-internals](../03-agent-loop/openharness-run-query-internals.md).

---

## 11. MCP -- Model Context Protocol

`oh/src/openharness/mcp/`. OpenHarness là **MCP client**: kết nối đến MCP server (LSP-like), liệt kê tool server expose, sinh `McpToolAdapter` cho mỗi tool.

`McpToolAdapter` subclass `BaseTool`. Tool MCP và tool built-in dùng cùng đường (qua `ToolRegistry`). Đây là **pattern then chốt**: MCP không phải lớp đặc biệt, chỉ là 1 adapter.

Chi tiết: [mcp-as-adapter-pattern](../04-tool-management/mcp-as-adapter-pattern.md).

---

## 12. Swarm / Coordinator (multi-agent nhẹ)

`oh/src/openharness/coordinator/`, `oh/src/openharness/swarm/`. Một agent có thể spawn **task** chạy background, hoặc tạo **team** member để delegate. Sub-agent có `agent` tool để gọi nhau, `send_message` để giao tiếp.

Khác OpenClaw: không có bindings, không có channel. Swarm chỉ tồn tại trong 1 process Python. Phù hợp parallel task local.

Chi tiết: [openharness-coordinator-mode](../08-multi-agent-sessions/openharness-coordinator-mode.md), [openharness-swarm](../08-multi-agent-sessions/openharness-swarm.md).

---

## 13. CLI / TUI

`oh/src/openharness/cli.py`, `oh/src/openharness/ui/`. Hai mode:

- **CLI**: stdin/stdout, dùng cho script + headless.
- **TUI**: textual-based, full screen, theme + keybinding + output style.

Khởi động:

```bash
openharness                    # TUI mode mặc định
openharness --headless "task"  # CLI one-shot
```

---

## 14. Settings & config

`oh/src/openharness/config/`. Cấu hình qua:

1. Env vars (`OPENHARNESS_*`).
2. `~/.config/openharness/settings.toml`.
3. CLI flag (override).

Không có config patch tool runtime như OC (do không phải daemon, restart đơn giản).

---

## 15. Khi nào nên đọc kỹ OpenHarness

Đọc kỹ OH khi bạn cần:

- Học **pattern** thiết kế agent harness từ đầu.
- Fork làm tool **CLI** của bạn (developer-assist, codegen, refactor bot).
- Hiểu cơ chế **memory management + compaction** với chỉ ~500 LOC.
- Tham khảo **permission mode** + **MCP adapter** pattern.
- Embed harness logic vào **script Python** (1 import + run).

Nếu cần multi-channel production -> nên đọc OpenClaw thay (hoặc song song).

---

## 16. Mở đầu file để đọc tiếp

| Quan tâm | File start |
|----------|-----------|
| Entry / overall | `oh/README.md`, `oh/src/openharness/__main__.py` |
| Loop | `oh/src/openharness/engine/query.py`, `query_engine.py` |
| Tools | `oh/src/openharness/tools/base.py`, `__init__.py` |
| Memory | `oh/src/openharness/memory/manager.py` |
| Prompt | `oh/src/openharness/prompts/system_prompt.py` |
| Permission | `oh/src/openharness/permissions/checker.py`, `modes.py` |
| Hooks | `oh/src/openharness/hooks/events.py` |
| MCP | `oh/src/openharness/mcp/` |
| Swarm | `oh/src/openharness/coordinator/`, `swarm/` |

---

## Related

- [openclaw-tour](./openclaw-tour.md) -- tour OC
- [side-by-side](./side-by-side.md) -- 2 hệ side-by-side
- [philosophical-differences](./philosophical-differences.md) -- vì sao 2 hệ chọn khác
- [shared-principles](./shared-principles.md) -- nguyên tắc chung

---

## Source pins

- `oh/README.md` -- positioning + harness def
- `oh/src/openharness/engine/query_engine.py` -- QueryEngine class
- `oh/src/openharness/engine/query.py` -- run_query core loop
- `oh/src/openharness/tools/base.py:35-90` -- BaseTool
- `oh/src/openharness/tools/__init__.py` -- register 43 tools
- `oh/src/openharness/memory/manager.py` -- MemoryManager
- `oh/src/openharness/permissions/modes.py` -- 3 mode
- `oh/src/openharness/permissions/checker.py` -- PermissionChecker + sensitive paths
- `oh/src/openharness/hooks/events.py` -- HookEvent enum
- `oh/src/openharness/prompts/system_prompt.py` -- system prompt builder
- `oh/src/openharness/mcp/` -- MCP adapter
- `oh/src/openharness/cli.py` -- CLI entry
