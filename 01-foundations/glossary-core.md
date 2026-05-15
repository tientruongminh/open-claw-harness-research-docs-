# Glossary — Core (≈30 thuật ngữ)

> **TL;DR**
>
> 30 thuật ngữ cốt lõi xuyên suốt vault. Mỗi term: định nghĩa 1-2 câu + note đầu tiên đề cập + source pin. Dùng làm checkpoint khi đọc bài: nếu gặp term lạ → quay về đây trước. Có thêm 2 glossary phụ: [config-keys](./glossary-config-keys.md) (config keys OC/OH) và [tools](./glossary-tools.md) (43+ tool name).

---

## Quy ước

| Cột | Ý nghĩa |
|-----|---------|
| **Term** | Tiếng Anh, viết theo cách codebase dùng |
| **Định nghĩa** | 1-2 câu ngắn |
| **Lần đầu** | Note đầu vault đề cập |
| **Nguồn** | path:line để verify |

---

## A. Harness & Loop

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Harness** | Lớp phần mềm bao quanh LLM = Tools + Knowledge + Observation + Action + Permissions | [what-is-a-harness](./what-is-a-harness.md) | `oh/README.md:139-144` |
| **Agent** | Một instance harness có identity riêng (workspace, prompt, tools, channels) | [openclaw-tour](../02-overview/openclaw-tour.md) | `oc/docs/concepts/agent.md` |
| **Agent loop** | Vòng "intake → context → model → tool → persist → stream" lặp tới max_turns hoặc model trả non-tool | [concept-the-loop](../03-agent-loop/concept-the-loop.md) | `oc/docs/concepts/agent-loop.md`, `oh/src/openharness/engine/query.py` |
| **Turn** | Một lần model được gọi (request → response); 1 lượt user có thể nhiều turn nếu loop chạy tools | [concept-the-loop](../03-agent-loop/concept-the-loop.md) | — |
| **`max_turns`** | Cap số turn tối đa trong 1 lượt user, tránh loop vô tận | [openharness-max-turns](../03-agent-loop/openharness-max-turns.md) | `oh/src/openharness/engine/query.py` |

## B. Tool

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Tool** | Code có schema typed, có name immutable, model có thể yêu cầu gọi qua function-calling | [concept-tool-as-contract](../04-tool-management/concept-tool-as-contract.md) | `oh/src/openharness/tools/base.py:35` |
| **Tool call** | Lần model yêu cầu gọi tool — gồm tool name + arguments JSON | [openclaw-five-steps](../03-agent-loop/openclaw-five-steps.md) | — |
| **Tool result** | Output của tool sau khi chạy — gồm output text + metadata (is_error, latency, tokens) | [openharness-tool-result](../04-tool-management/openharness-tool-result.md) | `oh/src/openharness/tools/base.py:20-34` |
| **`ToolRegistry`** | Dict name→Tool, dùng để lookup khi model trả tool_call | [openharness-tool-registry](../04-tool-management/openharness-tool-registry.md) | `oh/src/openharness/tools/base.py:93-130` |
| **`BaseTool`** | Abstract class mọi tool phải kế thừa (name, description, input_model, execute) | [openharness-base-tool](../04-tool-management/openharness-base-tool.md) | `oh/src/openharness/tools/base.py:35` |
| **Manifest** | File `plugin.json` / `manifest.json` khai báo plugin name, contracts.tools, version | [openclaw-manifest-contract](../04-tool-management/openclaw-manifest-contract.md) | `oc/docs/plugins/building-plugins.md` |
| **Read-only flag** | `is_read_only: True` đánh dấu tool không thay đổi state → permission tier dễ hơn | [openharness-base-tool](../04-tool-management/openharness-base-tool.md) | `oh/src/openharness/tools/base.py:40` |
| **MCP** | Model Context Protocol — protocol mở của Anthropic để export tools/resources từ server ngoài | [mcp-as-adapter-pattern](../04-tool-management/mcp-as-adapter-pattern.md) | `oh/src/openharness/tools/__init__.py` |

## C. Channel & I-O

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Channel** | Phương thức I/O với user: Telegram, Slack, Discord, mac app, mobile, CLI, WebChat | [openclaw-tour](../02-overview/openclaw-tour.md) | `oc/docs/concepts/architecture.md` |
| **Channel plugin** | Plugin OpenClaw triển khai 1 channel — `api.registerChannel(...)` | [channel-plugins](../09-gateway-channels/channel-plugins.md) | `oc/docs/plugins/` |
| **Inbound / Outbound** | Message từ kênh → harness (in), harness → kênh (out) | [openclaw-tour](../02-overview/openclaw-tour.md) | — |
| **Channel account** | 1 tài khoản trên 1 channel — user A có Telegram của A, user B có Slack workspace của B | [openclaw-bindings](../08-multi-agent-sessions/openclaw-bindings.md) | `oc/docs/concepts/multi-agent.md` |
| **DM scope / allowlist** | Quy tắc ai được nhắn vào bot trên 1 channel (allow chat ID list, allowFrom rule) | [pairing-and-trust](../09-gateway-channels/pairing-and-trust.md) | `oc/docs/concepts/architecture.md` |

## D. Session

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Session** | Một "cuộc trò chuyện" có lifecycle — bắt đầu khi user message đầu, kết thúc khi idle/reset | [openclaw-session-lifecycle](../08-multi-agent-sessions/openclaw-session-lifecycle.md) | `oc/docs/concepts/session.md` |
| **Session key** | Định danh logic của session (composite của agent + channel + peer) | [openclaw-session-lifecycle](../08-multi-agent-sessions/openclaw-session-lifecycle.md) | `oc/docs/concepts/session.md` |
| **Main key** | Session key đặc biệt đại diện "cuộc chính" của 1 agent (vs sub-session sandbox) | [openclaw-session-lifecycle](../08-multi-agent-sessions/openclaw-session-lifecycle.md) | — |
| **Transcript** | File JSONL ghi toàn bộ message + tool call + tool result của 1 session | [openclaw-session-transcript](../05-context-memory/openclaw-session-transcript.md) | `oc/docs/concepts/memory.md` |

## E. Context & Prompt

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Working context** | Snapshot prompt + history dùng cho 1 turn, ephemeral, không persist | [concept-five-layers](../05-context-memory/concept-five-layers.md) | `oh/src/openharness/engine/query_engine.py` |
| **System prompt** | Phần header bất biến (stable head) cho cache, mô tả role + tool spec + rule | [concept-assembly-pipeline](../06-prompt-skills/concept-assembly-pipeline.md) | `oh/src/openharness/prompts/system_prompt.py` |
| **Bootstrap files** | File markdown (AGENTS.md, SOUL.md, TOOLS.md, MEMORY.md, CLAUDE.md) auto-inject vào prompt | [openclaw-bootstrap-files](../05-context-memory/openclaw-bootstrap-files.md) | `oc/docs/concepts/system-prompt.md`, `oh/src/openharness/memory/` |
| **Prompt cache boundary** | Ranh giới giữa stable head (cached) và volatile tail (mỗi turn mới) | [openclaw-cache-boundary](../06-prompt-skills/openclaw-cache-boundary.md) | `oc/docs/concepts/system-prompt.md` |
| **Sanitize history** | Xoá orphan tool_use không có tool_result kèm (nguyên nhân BadRequestError) | [openharness-sanitize](../05-context-memory/openharness-sanitize.md) | `oh/src/openharness/engine/query_engine.py` |

## F. Memory

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **MEMORY.md** | File markdown curated, auto-inject vào system prompt mỗi turn | [openclaw-bootstrap-files](../05-context-memory/openclaw-bootstrap-files.md) | `oc/docs/concepts/memory.md` |
| **Daily notes** | File `memory/YYYY-MM-DD.md` ghi observation hằng ngày, KHÔNG inject, model search bằng tool | [openclaw-daily-vs-curated](../05-context-memory/openclaw-daily-vs-curated.md) | `oc/docs/concepts/memory.md` |
| **Compaction** | Tóm tắt history cũ thành 1 message ngắn để giảm token, KHÁC pruning | [openclaw-compaction-rules](../05-context-memory/openclaw-compaction-rules.md) | `oc/docs/concepts/compaction.md` |
| **Pruning** | Cắt tool result cũ giữ nguyên message — alternative của compaction | [openclaw-compaction-rules](../05-context-memory/openclaw-compaction-rules.md) | — |
| **Identifier preservation** | Quy tắc compaction phải giữ ID/UUID/hash nguyên, không tóm tắt mất | [openclaw-compaction-rules](../05-context-memory/openclaw-compaction-rules.md) | `oc/docs/concepts/compaction.md` |
| **Successor transcript** | Sau compaction, tạo file JSONL mới chứa summary + history mới, file cũ giữ làm archive | [openclaw-successor-transcripts](../05-context-memory/openclaw-successor-transcripts.md) | `oc/docs/concepts/compaction.md` |
| **Dreaming** | Background job consolidate daily notes → MEMORY.md khi idle | [openclaw-dreaming](../05-context-memory/openclaw-dreaming.md) | `oc/docs/concepts/memory.md` |
| **Memory flush** | Silent step trước compaction: model viết note vào MEMORY.md để không quên info quan trọng | [openclaw-memory-flush](../05-context-memory/openclaw-memory-flush.md) | `oc/docs/concepts/compaction.md` |

## G. Model & Provider

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Provider** | Vendor (Anthropic, OpenAI, Azure, vLLM...) | [concept-taxonomy](../07-models-providers/concept-taxonomy.md) | `oc/docs/concepts/agent-runtimes.md` |
| **Model** | Slug cụ thể (claude-3-5-sonnet, gpt-4o, ...) | [concept-taxonomy](../07-models-providers/concept-taxonomy.md) | — |
| **Runtime / agent runtime** | Flavour của agent (thinking, fast, balanced) — quyết định model + parameter | [openclaw-provider-vs-runtime](../07-models-providers/openclaw-provider-vs-runtime.md) | `oc/docs/concepts/agent-runtimes.md` |
| **Auth profile** | 1 bộ key (api_key, base_url, org) — 1 provider có thể nhiều profile để rotate | [openclaw-auth-profiles](../07-models-providers/openclaw-auth-profiles.md) | `oc/docs/concepts/model-failover.md` |
| **Cooldown** | Thời gian nghỉ cho 1 auth profile sau khi bị rate-limit | [openclaw-cooldowns-billing](../07-models-providers/openclaw-cooldowns-billing.md) | — |
| **Fallback chain** | Trình tự (model A → B → C) khi model A fail | [openclaw-fallback-chain](../07-models-providers/openclaw-fallback-chain.md) | `oc/docs/concepts/model-failover.md` |

## H. Governance

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Hook** | Plugin callback chạy tại lifecycle event (`before_tool_call`, `after_tool_call`, `on_message_received`) | [openclaw-plugin-hooks-catalog](../10-governance-hooks/openclaw-plugin-hooks-catalog.md) | `oc/docs/plugins/hooks.md` |
| **Permission mode** | Chế độ permission tổng: `default` (hỏi user), `plan` (read-only), `full_auto` (không hỏi) | [openharness-permission-modes](../10-governance-hooks/openharness-permission-modes.md) | `oh/src/openharness/permissions/modes.py` |
| **Approval** | Lúc động hỏi user "tool X có chạy không?" — có timeout, có resolution callback | [openclaw-require-approval-flow](../10-governance-hooks/openclaw-require-approval-flow.md) | `oc/docs/plugins/hooks.md` |
| **Sensitive path** | Pattern path bị hard-deny dù allowlist có cho (e.g. `.env`, `.ssh/`) | [openharness-sensitive-paths](../10-governance-hooks/openharness-sensitive-paths.md) | `oh/src/openharness/permissions/checker.py` |
| **Sandbox** | Container/firejail/scope giới hạn tool có thể đụng gì (file path, network) | [sandbox-modes](../09-gateway-channels/sandbox-modes.md) | `oc/docs/concepts/agent.md` |
| **Plugin** | Đơn vị mở rộng (channel, tool, hook, command, runtime) — `api.register*(...)` | [openclaw-tour](../02-overview/openclaw-tour.md) | `oc/docs/plugins/sdk-overview.md` |

## I. Multi-agent

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Sub-agent** | Agent con được agent chính spawn, có workspace riêng, có lifecycle tách | [openclaw-sub-agents](../08-multi-agent-sessions/openclaw-sub-agents.md), [openharness-swarm](../08-multi-agent-sessions/openharness-swarm.md) | `oh/src/openharness/coordinator/`, `oc/docs/concepts/multi-agent.md` |
| **Coordinator mode** | OpenHarness mode để 1 agent spawn task con cho swarm member | [openharness-coordinator-mode](../08-multi-agent-sessions/openharness-coordinator-mode.md) | `oh/src/openharness/coordinator/` |
| **Worktree** | Git worktree mỗi sub-agent dùng làm sandbox file isolation | [openharness-worktree](../08-multi-agent-sessions/openharness-worktree.md) | `oh/src/openharness/tools/worktree.py` |
| **Bindings** | Quy tắc match (channel, account, peer) → agentId; quyết định ai trả lời message nào | [openclaw-bindings](../08-multi-agent-sessions/openclaw-bindings.md) | `oc/docs/concepts/multi-agent.md` |

## J. Stream & Events

| Term | Định nghĩa | Lần đầu | Nguồn |
|------|------------|---------|-------|
| **Streaming event** | Đơn vị stream (text_delta, tool_use_start, usage, error) — không phải raw token | [openclaw-streaming-events](../03-agent-loop/openclaw-streaming-events.md) | `oc/docs/concepts/agent-loop.md`, `oh/src/openharness/streaming/` |
| **Lifecycle event** | Event session/turn (`agent_started`, `turn_complete`, `compaction_started`) — dành cho hook | [openclaw-streaming-events](../03-agent-loop/openclaw-streaming-events.md) | `oh/src/openharness/hooks/events.py` |
| **NO_REPLY token** | Token đặc biệt model trả khi quyết định không reply lượt này (silent) | [openclaw-five-steps](../03-agent-loop/openclaw-five-steps.md) | `oc/docs/concepts/agent.md` |

---

## Cách dùng glossary này

- Gặp term lạ trong note bất kỳ → **Ctrl+F** ở đây trước.
- Đọc note "concept-*" của chương → mở glossary cạnh để khỏi quên.
- Nếu thiếu term: thêm vào và update cột "Lần đầu" + "Nguồn".

---

## Related

- [glossary-config-keys](./glossary-config-keys.md) — config keys OpenClaw + OpenHarness
- [glossary-tools](./glossary-tools.md) — 43+ tool name + grouping
- [conventions](./conventions.md) — quy ước citation
