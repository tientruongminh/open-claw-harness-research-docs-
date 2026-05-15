# Glossary — Tool Names (OpenHarness 43 built-in + OpenClaw key tools)

> **TL;DR**
>
> OpenHarness ship 43 built-in tools, group theo 11 chủ đề (file, shell, search, web, media, skill, workflow, async/multi-agent, cron, MCP, interactive). OpenClaw không cố định số tool — mỗi plugin có thể đăng ký riêng — nhưng có 1 bộ tool core (gateway, sessions_*, config.patch, memory_*) gắn vào Gateway daemon.
>
> Note này list tên + mô tả 1 dòng. Để hiểu pattern cách tool được implement → đọc [openharness-43-builtin-survey](../04-tool-management/openharness-43-builtin-survey.md). Để hiểu cấu trúc tool → [openharness-base-tool](../04-tool-management/openharness-base-tool.md).

---

## 1. OpenHarness — 43 built-in tools

Path: `oh/src/openharness/tools/*.py`. Đăng ký trong `oh/src/openharness/tools/__init__.py::create_default_tool_registry()`.

### A. File (6)

| Tool | Mục đích | Read-only? | File |
|------|----------|-----------|------|
| `file_read` | Đọc file local, hỗ trợ line range, image, PDF | ✅ | `file_read_tool.py` |
| `file_write` | Tạo / overwrite file | ❌ | `file_write_tool.py` |
| `file_edit` | Replace string trong file (str_replace) | ❌ | `file_edit_tool.py` |
| `notebook_edit` | Edit cell trong Jupyter notebook | ❌ | `notebook_edit_tool.py` |
| `glob` | Glob pattern file matching | ✅ | `glob_tool.py` |
| `grep` | Ripgrep-based search nội dung file | ✅ | `grep_tool.py` |

### B. Shell / system (2)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `bash` | Chạy bash command với timeout, stream output | ❌ |
| `sleep` | Pause loop N giây (dùng cho watcher/cooldown) | ✅ |

### C. Search / LSP (2)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `lsp` | Truy vấn Language Server (definitions, references, hover) | ✅ |
| `tool_search` | Tìm tool nào phù hợp dựa trên câu mô tả (meta-tool) | ✅ |

### D. Web (2)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `web_fetch` | Fetch URL → markdown | ✅ |
| `web_search` | Search web, trả list snippet | ✅ |

### E. Media (2)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `image_generation` | Generate image từ description (DALL-E/Imagen-style) | ❌ |
| `image_to_text` | OCR / describe ảnh | ✅ |

### F. Skill (3)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `skill` | Inject 1 skill file vào working context (dynamic load) | ✅ |
| `brief` | Render brief về codebase / project | ✅ |
| `config` | Đọc/sửa config harness | ❌ |

### G. Workflow (5)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `enter_plan_mode` | Chuyển sang plan mode (no-write) | ❌ |
| `exit_plan_mode` | Quay về default mode | ❌ |
| `enter_worktree` | Tạo git worktree mới để sandbox sub-task | ❌ |
| `exit_worktree` | Đóng worktree, merge hoặc discard | ❌ |
| `todo_write` | Ghi todo list mà agent đang theo dõi | ✅ |

### H. Async / Multi-agent (10)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `agent` | Spawn sub-agent với prompt + tools subset | ❌ |
| `task_create` | Tạo task chạy background | ❌ |
| `task_get` | Xem trạng thái 1 task | ✅ |
| `task_list` | List tất cả task active | ✅ |
| `task_output` | Lấy output stream của task | ✅ |
| `task_stop` | Stop 1 task | ❌ |
| `task_update` | Update prompt/instructions của task | ❌ |
| `send_message` | Gửi message tới task hoặc team member | ❌ |
| `team_create` | Tạo team agents (swarm) | ❌ |
| `team_delete` | Xoá team | ❌ |

### I. Cron / scheduling (4)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `cron_create` | Tạo job định kỳ | ❌ |
| `cron_list` | List jobs | ✅ |
| `cron_delete` | Xoá job | ❌ |
| `cron_toggle` | Bật/tắt job | ❌ |

### J. MCP — Model Context Protocol (4)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `mcp_auth` | OAuth flow cho MCP server cần auth | ❌ |
| `mcp_tool` (adapter) | Wrapper tool generic gọi tool MCP từ server ngoài | ❌ (tuỳ tool) |
| `list_mcp_resources` | List resource MCP server expose | ✅ |
| `read_mcp_resource` | Đọc 1 resource từ MCP | ✅ |

### K. Interactive (2)

| Tool | Mục đích | Read-only? |
|------|----------|-----------|
| `ask_user_question` | Hỏi user multiple-choice / open answer khi gặp ambiguity | ✅ |
| `remote_trigger` | Trigger 1 remote action (deploy, restart) qua API | ❌ |

### Tổng: 6 + 2 + 2 + 2 + 2 + 3 + 5 + 10 + 4 + 4 + 2 = **42** built-in + MCP adapter động ⇒ **~43**.

---

## 2. OpenClaw — tool core

OpenClaw không list cố định, mỗi plugin tự đăng ký. Nhưng có nhóm core ship-built-in:

### A. Gateway / sessions

| Tool | Mục đích |
|------|----------|
| `gateway` | Inspect gateway state (active sessions, queues) |
| `sessions_list` | List session active |
| `sessions_inspect` | Xem chi tiết 1 session (history, agent, channel) |
| `sessions_reset` | Reset 1 session |

### B. Config

| Tool | Mục đích |
|------|----------|
| `config.patch` | Patch 1 key trong config.yaml |
| `config.apply` | Apply config patch, reload agents/plugins |
| `config.get` | Đọc config key |

### C. Memory

| Tool | Mục đích |
|------|----------|
| `memory_search` | Semantic search across MEMORY.md + daily notes + transcripts |
| `memory_get` | Lấy 1 file memory cụ thể |
| `memory_save` | Ghi 1 note (curated MEMORY.md hoặc daily) |
| `memory_dream` | Trigger compaction/consolidation thủ công |

### D. Update / plugin

| Tool | Mục đích |
|------|----------|
| `update.run` | Auto-update plugin từ manifest registry |
| `plugin.list` | List plugin loaded |
| `plugin.enable/disable` | Toggle plugin |

### E. File / shell

| Tool | Mục đích |
|------|----------|
| `file_write` | Write file trong workspace (cần allowlist + approval) |
| `file_read` | Đọc file |
| `apply_patch` | Apply diff patch (mặc định OFF, cần `tools.exec.applyPatch=true`) |
| `shell` | Run shell command (cần allowlist) |

### F. Channel-specific tools

Channel plugin có thể đăng ký tool riêng:

- Telegram channel: `telegram_send_photo`, `telegram_reply_to`
- Slack channel: `slack_post_in_thread`, `slack_react`
- ...

Mỗi tool chỉ kích hoạt khi message inbound từ đúng channel.

---

## 3. Tool naming conventions

### OpenHarness

- snake_case: `file_read`, `web_fetch`.
- Verb + noun: `bash`, `glob`, `grep` (exception cho tên ngắn).
- Sub-namespace: `task_*`, `team_*`, `cron_*`, `mcp_*` (group bằng prefix).

### OpenClaw

- dot.namespace: `config.patch`, `plugin.list`.
- snake_case cho tool tổng (`file_write`, `apply_patch`).
- channel-prefix khi specific: `telegram_send_photo`.

### Quy tắc **immutable** tên

- Một khi tool registered + ship cho user → KHÔNG đổi tên (prompt cache dựa tên).
- Đổi semantics → đổi tên (versioned: `tool_v2`).
- Xem [adr-010-manifest-as-discovery-only](../12-design-decisions/adr-010-manifest-as-discovery-only.md).

---

## 4. Where tools live (code)

| Hệ | Path |
|----|------|
| OH built-in | `oh/src/openharness/tools/*.py` (43 file) |
| OH MCP adapter | `oh/src/openharness/mcp/*` |
| OC core | `oc/packages/core-tools/` (đoán theo monorepo, chưa verify) |
| OC plugin tools | Mỗi plugin: `plugins/<name>/src/index.ts` gọi `api.registerTool(...)` |

---

## 5. Read-only flag cheat sheet

Tool có `is_read_only=True` được phép trong **plan mode** (OH) hoặc **read-only tier** (OC):

OH: `file_read`, `glob`, `grep`, `lsp`, `tool_search`, `web_fetch`, `web_search`, `image_to_text`, `skill`, `brief`, `task_get`, `task_list`, `task_output`, `cron_list`, `list_mcp_resources`, `read_mcp_resource`, `ask_user_question`, `sleep`, `todo_write`.

Mutating: tất cả tools còn lại (file_*, bash, image_generation, config, agent, team_*, cron_create/delete/toggle, ...).

---

## 6. MCP adapter pattern

`mcp_tool` không phải 1 tool cụ thể — là 1 **factory**: khi MCP server attach, OpenHarness liệt kê tool nó expose, sinh 1 instance `McpToolAdapter` cho mỗi tool, đặt tên theo prefix `mcp__{server}__{tool}` (theo Claude Code convention).

Xem [mcp-as-adapter-pattern](../04-tool-management/mcp-as-adapter-pattern.md).

---

## 7. Cách dùng glossary này

- Đọc transcript bot, gặp tool name lạ → tra ở đây để biết group.
- Build harness của mình → check cột "Read-only" trước khi gán permission tier.
- Build skill: tham khảo tool naming convention.

---

## Related

- [glossary-core](./glossary-core.md) — concept term
- [glossary-config-keys](./glossary-config-keys.md) — config keys
- [openharness-43-builtin-survey](../04-tool-management/openharness-43-builtin-survey.md) — mổ xẻ từng tool
- [openharness-base-tool](../04-tool-management/openharness-base-tool.md) — cấu trúc BaseTool
- [mcp-as-adapter-pattern](../04-tool-management/mcp-as-adapter-pattern.md) — MCP adapter

---

**Source pins**

- `oh/src/openharness/tools/__init__.py` — register 43 tools
- `oh/src/openharness/tools/base.py` — BaseTool ABC
- `oh/src/openharness/tools/<tool_name>_tool.py` — implementation từng tool
- `oc/docs/plugins/building-plugins.md` — OpenClaw tool registration
