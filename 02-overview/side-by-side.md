# Side-by-Side: OpenClaw vs OpenHarness

> **TL;DR**
>
> Hai hệ giải cùng vấn đề "agent harness" nhưng ưu tiên khác nhau. Note này có **một bảng tổng**, **hai ASCII diagram**, và **một bảng "khi nào dùng"**. Bookmark note này khi review code -- mỗi quyết định có thể tra ngay xem "OC làm gì, OH làm gì".

---

## 1. Bảng so sánh 30 trục

| Trục | OpenClaw | OpenHarness |
|------|----------|-------------|
| **Định vị** | Personal AI Assistant đa kênh | Reference harness Python |
| **Stack** | TypeScript + Node | Python + Pydantic + asyncio |
| **Form factor** | Gateway daemon + companion apps + channel plugins | 1 process CLI/TUI |
| **Quy mô codebase** | Monorepo nhiều plugin (50+ packages) | Compact (~6k LOC core) |
| **Audience** | End user + plugin developer | Developer + researcher |
| **Multi-channel** | Có (Telegram, Slack, Discord, mac/iOS/Android, CLI, WebChat) | Không (chỉ CLI/TUI) |
| **Multi-agent** | Có (bindings + isolation) | Có nhưng nhẹ (coordinator/swarm) |
| **Agent isolation** | Mặc định (workspace + sandbox per agent) | Tuỳ chọn (subprocess agent tool) |
| **Channels là gì** | Plugin có thể đăng ký N channel | Không có khái niệm |
| **Gateway daemon** | Có (1 Node process, WS server) | Không |
| **Pairing / remote** | Có (device token + Tailscale) | Không |
| **Plugin SDK** | Toàn diện (`api.registerChannel/Tool/Hook/...`) | Hook + tool nhẹ (function registration) |
| **Tool model** | `api.registerTool(...)` + manifest `contracts.tools` | `BaseTool` ABC + `ToolRegistry.register(...)` |
| **Tool spec** | TypeBox (TypeScript) | Pydantic (Python) |
| **Tool số lượng** | Tuỳ plugin (mở) | 43 built-in + MCP adapters |
| **Permission tiers** | 3 (agent / session / turn) | 3 mode (`default`/`plan`/`full_auto`) + path rules |
| **Approval flow** | `requireApproval` hook with timeout + callback | Interactive `ask_user_question` (default mode) |
| **Hooks số lượng** | 8+ lifecycle events | 6+ HookEvent enum |
| **Memory backend** | 5 pluggable (memory-core, QMD, Honcho, LanceDB, Wiki) | File-based (MEMORY.md + slug notes) |
| **Bootstrap files** | AGENTS.md + SOUL.md + TOOLS.md + MEMORY.md | CLAUDE.md / AGENTS.md discovery + MEMORY.md |
| **Compaction** | Pluggable model, identifier preservation, successor transcript, byte guard | Auto-trigger by token + 14 error pattern |
| **Dreaming / consolidation** | Có (background job) | Có (`_schedule_auto_dream`) |
| **Memory search** | Tool semantic search across backends | Tool search MEMORY + slug notes |
| **Model providers** | Provider/Model/Runtime/AuthProfile tách lớp | Single provider tại 1 thời điểm |
| **Auth profile rotation** | Có (cooldown + fallback chain) | Không (single key) |
| **Model fallback** | Có (chain) | Không built-in |
| **Streaming** | Event level (text_delta, tool_use_start, usage) qua WS | Event level qua AsyncIterator |
| **Sandbox** | Per-agent (none / process / firejail / docker) | Không built-in |
| **Worktree** | Không built-in (plugin có thể) | Có (`enter_worktree` tool) |
| **MCP support** | Plugin-based | Built-in (`McpToolAdapter`) |
| **Plan mode** | Tool subset allowlist | Permission mode `plan` |
| **Output style** | Channel-specific | `output_style` setting |
| **Themes** | Theo companion app | Built-in (themes/) |
| **Persistence** | JSONL transcripts per session + memory files | JSONL transcripts + memory files |
| **CLI** | Có (qua plugin) | Có (entry point chính) |
| **TUI** | Không (companion app GUI thay) | Có (textual-based) |

---

## 2. Hai bức ASCII

### OpenClaw

```
                  +-------------------+
   Channel  +---> | Channel plugin   | (Telegram, Slack, Discord, ...)
   inbound        +--------+----------+
                           |
                           v
                  +--------+----------+
                  |   Gateway daemon  | (1 process, WS server)
                  |                   |
                  |  Router (bindings)|
                  |       |           |
                  |  +----+---+ +----+|
                  |  |Agent A | |Ag B|| (each agent: workspace + prompt)
                  |  |  loop  | |loop||
                  |  +----+---+ +----+|
                  |       |     |    |
                  |       v     v    |
                  |   Plugin registry|
                  |   (tools, hooks, |
                  |    memory backend|
                  +--------+----------+
                           |
              +------------+----------+
              |                       |
       +------+-------+        +------+--------+
       | Model        |        | Sandbox       |
       | (failover    |        | (docker/      |
       |  chain)      |        |  firejail)    |
       +--------------+        +---------------+

   <-- Companion apps (mac/iOS/Android/CLI) attach via WS, NO loop -->
```

### OpenHarness

```
                user input (stdin / TUI)
                          |
                          v
            +----------------------------+
            |     QueryEngine             |
            |  +------------------+      |
            |  | _messages (hist) |      |
            |  +------------------+      |
            |  | submit_message() |      |
            |  |   -> run_query() |      |
            |  +------------------+      |
            +-+--------+-------+---------+
              |        |       |
              v        v       v
       +------+-+  +---+----+  +-+--------+
       | Tools  |  | Memory |  | Permssn  |
       | Registry  | Manager|  | Checker  |
       +--+-----+  +--+-----+  +-+--------+
          |           |          |
          |           v          |
          |    workspace/        |
          |    ├── MEMORY.md     |
          |    ├── memory/       |
          |    └── CLAUDE.md     |
          v                      v
   ApiClient (Anthropic/OpenAI)  HookManager
                                 (6+ event)
```

---

## 3. Khi nào dùng cái nào

| Mục tiêu | Chọn OC | Chọn OH | Chọn cả 2 |
|----------|---------|---------|-----------|
| Personal AI Assistant đa kênh | ✅ | | |
| CLI dev assistant (codegen, refactor) | | ✅ | |
| Multi-tenant production (10+ user) | ✅ | | |
| Học pattern + fork | | ✅ | |
| Cần Telegram / Slack bot | ✅ | | |
| Cần MCP server integration | ✅ (plugin) | ✅ (built-in) | |
| Cần sandbox docker | ✅ | (DIY) | |
| Cần plan mode (preview-only) | ✅ (tool subset) | ✅ (mode) | |
| Need failover provider | ✅ | (DIY) | |
| Cần background tasks | (plugin) | ✅ (cron + swarm) | |
| Học **đầy đủ** | | | ✅ |

---

## 4. Bảng "OC làm X, OH làm Y" theo concept

### 4.1 Loop

| Khía cạnh | OpenClaw | OpenHarness |
|-----------|----------|-------------|
| Entry function | `agent RPC` -> `runEmbeddedPiAgent` | `QueryEngine.submit_message` |
| Core function | (per agent runtime) | `run_query` (`query.py`) |
| Async model | Per-session queue, fan-out events | Async generator `StreamEvent` |
| Max turn | `agents.defaults.maxTurns` | `max_turns` parameter |
| Timeout | 4-layer (request/turn/session/agent) | Per-tool + overall timeout config |
| Streaming protocol | WS events to channel + companion | AsyncIterator yields |

### 4.2 Tool

| Khía cạnh | OpenClaw | OpenHarness |
|-----------|----------|-------------|
| Definition | `api.registerTool({...})` | `class MyTool(BaseTool)` |
| Schema | TypeBox | Pydantic `input_model` |
| Validation | TypeBox runtime + JSON schema | Pydantic validate + JSON schema |
| Lookup | Plugin registry | `ToolRegistry` dict |
| Approval | `requireApproval` flag + hook | Interactive in default mode |
| Read-only flag | Allowlist tier | `is_read_only` field |
| Context object | Tool ctx with `session`, `agent`, `channel` | `ToolExecutionContext` with `engine`, `permissions` |
| Result shape | Object with output + meta | `ToolResult(output, is_error, metadata)` |

### 4.3 Memory

| Khía cạnh | OpenClaw | OpenHarness |
|-----------|----------|-------------|
| Curated | `MEMORY.md` (auto-inject) | `MEMORY.md` (auto-inject) |
| Daily / slug | `memory/YYYY-MM-DD.md` (search) | `memory/<slug>.md` (search) |
| Bootstrap files | AGENTS.md + SOUL.md + TOOLS.md | CLAUDE.md + AGENTS.md (discovery) |
| Concurrency | Plugin backend handles | `exclusive_file_lock` + `atomic_write_text` |
| Compaction | `compaction.model`, identifier preservation, successor transcript | Auto-trigger by token or error pattern |
| Dreaming | Background job | `_schedule_auto_dream` |
| Search | Tool `memory_search` across backends | Tool search slug + MEMORY |
| Backends | 5 pluggable | 1 file-based |

### 4.4 Context & prompt

| Khía cạnh | OpenClaw | OpenHarness |
|-----------|----------|-------------|
| Assembly | 3-layer (base / project / dynamic) | base + env + bootstrap + memory |
| Cache boundary | Explicit (stable head documented) | Implicit (system prompt first) |
| Sanitize | `_sanitize_tool_pairs` | `sanitize_conversation_messages` |
| Budget | `bootstrapMaxChars`, `bootstrapTotalMaxChars` | per-file limit + total cap |
| Time injection | Configurable | `environment.py` includes date |

### 4.5 Model & providers

| Khía cạnh | OpenClaw | OpenHarness |
|-----------|----------|-------------|
| Provider abstraction | `Provider`/`Model`/`Runtime`/`AuthProfile` | `ApiClient` per provider |
| Multi-key per provider | Yes (auth profiles + rotation) | No (1 key) |
| Cooldown | `cooldowns.default`, by error code | No |
| Fallback chain | Yes (configurable order) | No (fail = throw) |
| Streaming | WS events | AsyncIterator |

### 4.6 Governance

| Khía cạnh | OpenClaw | OpenHarness |
|-----------|----------|-------------|
| Permission storage | `tools.allow/deny` 3 tier | `denied_tools`, `allowed_tools`, `path_rules`, `denied_commands` |
| Permission mode | implicit via allow/deny | explicit (`default`/`plan`/`full_auto`) |
| Approval | hook `requireApproval` + timeout | interactive prompt in default mode |
| Sensitive paths | Plugin opt-in | Built-in `SENSITIVE_PATH_PATTERNS` |
| Hook scope | Lifecycle + tool + message + session | 6+ HookEvent enum |
| Plugin isolation | Per-plugin allowlist | None (hooks are functions) |

### 4.7 Multi-agent

| Khía cạnh | OpenClaw | OpenHarness |
|-----------|----------|-------------|
| Mechanism | Bindings + agent isolation | Coordinator + swarm + agent tool |
| Identity | Per-agent (workspace + prompt) | Sub-process via `agent` tool |
| Routing | Bindings (channel/account/peer) | Manual delegation via tool call |
| Lifecycle | Session per agent | Task per sub-agent |
| Cross-talk | Limited (channel handoff) | `send_message` tool between members |

### 4.8 I/O & channels

| Khía cạnh | OpenClaw | OpenHarness |
|-----------|----------|-------------|
| Inbound | Channel plugin -> IntakeEvent | stdin / TUI |
| Outbound | Channel plugin send | stdout / TUI render |
| Multi-format | Per channel (Telegram MarkdownV2, Slack Block Kit) | Plain text + ANSI |
| Companion apps | Yes (mac/iOS/Android) | No |

---

## 5. Codebase footprint (rough)

| Module | OC | OH |
|--------|-----|------|
| Loop | ~2000 LOC | ~500 LOC |
| Tool registry + spec | ~1000 LOC | ~300 LOC |
| Built-in tools | varies per plugin | ~3000 LOC (43 file) |
| Memory | ~1500 LOC + backends | ~400 LOC |
| Permissions / hooks | ~1000 LOC | ~300 LOC |
| Channels | varies per plugin | n/a |
| Gateway daemon | ~1000 LOC | n/a |
| Prompts | ~500 LOC | ~200 LOC |
| Provider / model | ~1500 LOC | ~300 LOC |

OH **rất gọn** -- đọc trong 1 ngày là khả thi. OC **rộng** vì nhiều plugin và channel handler.

---

## 6. Một câu mỗi hệ

- **OpenClaw**: *"Claude Code mở rộng ra multi-channel cho production."*
- **OpenHarness**: *"Claude Code thu nhỏ và rõ ràng cho Python."*

---

## Related

- [openclaw-tour](./openclaw-tour.md) -- tour OC
- [openharness-tour](./openharness-tour.md) -- tour OH
- [shared-principles](./shared-principles.md) -- nguyên tắc cả 2 giữ
- [philosophical-differences](./philosophical-differences.md) -- lý do divergence
- [mental-model-the-seven-walls](../01-foundations/mental-model-the-seven-walls.md) -- mental model

---

## Source pins

- `oc/docs/concepts/architecture.md` -- OC gateway architecture
- `oc/docs/concepts/agent.md` -- OC agent contract
- `oc/docs/plugins/sdk-overview.md` -- OC plugin SDK
- `oh/src/openharness/engine/query_engine.py` -- OH QueryEngine
- `oh/src/openharness/tools/base.py` -- OH BaseTool
- `oh/src/openharness/permissions/checker.py` -- OH permission
