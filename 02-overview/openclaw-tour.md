# OpenClaw -- One-page Tour

> **TL;DR**
>
> OpenClaw là **Personal AI Assistant daemon** chạy local, expose 1 WebSocket Gateway cho companion apps (mac/iOS/Android/CLI) và channel plugins (Telegram/Slack/Discord). Mỗi agent là 1 cấu hình **độc lập** (workspace + AGENTS.md + prompt + binding rule). Một process Gateway có thể chạy N agent đồng thời, mỗi cuộc trò chuyện được routing tới đúng agent qua **bindings**. Loop, tool, memory, sandbox đều được mở rộng qua **plugin SDK**.

---

## 1. Hệ ở đâu

| | |
|---|---|
| **Repo** | `/home/tiencd/code/openclaw` |
| **Stack** | TypeScript, Node, monorepo |
| **Form factor** | Gateway daemon (1 process) + companion apps + channel plugins |
| **Định vị** | Personal AI Assistant, commercial-grade |
| **Entry** | `oc/docs/index.md`, `oc/docs/start/...` |

---

## 2. Bức tranh kiến trúc

```
            +-------------------+                +-------------------+
   Channel  | Telegram channel  | <-- WS msg --> |                   |
   inbound  | Slack channel     | <-- WS msg --> |   Gateway daemon  | <----+
            | Discord channel   | <-- WS msg --> |  (single process) |      |
            +-------------------+                |                   |      |
                                                 |  +-------------+  |   Companion
                                                 |  | Router      |  |   apps
                                                 |  +-------------+  |   (mac/iOS/
                                                 |  | Agent A loop|  |   Android)
                                                 |  | Agent B loop|  |
                                                 |  | Agent C loop|  |
                                                 |  +-------------+  |
                                                 |  | Plugin reg  |  |
                                                 |  +-------------+  |
                                                 +---------+---------+
                                                           |
                                          +----------------+----------------+
                                          |                                 |
                                  +---------------+                +----------------+
                                  | Model         |                | File / Shell   |
                                  | (Anthropic,   |                | Sandbox        |
                                  |  OpenAI, vLLM)|                | (docker/firejail)|
                                  +---------------+                +----------------+
```

3 thực thể chính:

1. **Gateway daemon** -- 1 Node process, expose WS server, host nhiều agent loops và plugin registry.
2. **Companion apps** -- mac app / iOS app / Android app / CLI / WebChat, đều là **client** kết nối WS Gateway, không có loop riêng.
3. **Channel plugins** -- mỗi kênh chat thật (Telegram, Slack...) là 1 plugin chạy trong Gateway, nhận inbound từ channel rồi forward vào Gateway router.

---

## 3. Dòng chảy 1 lượt trả lời

```
1. Message vào channel (e.g. Telegram bot nhận message từ user)
2. Telegram channel plugin convert -> IntakeEvent với meta (channelId, accountId, peerId)
3. Gateway router xét bindings -> chọn agent (e.g. "personal-assistant")
4. Agent loop của agent đó queue event
5. Loop chạy: context assembly -> model call -> tool call (nếu có) -> stream output
6. Stream event được fan out:
   a. Channel plugin send về Telegram user
   b. Companion app (nếu user đang mở mac app) cũng nhận live
7. Persist transcript (JSONL) vào agent workspace
```

Chi tiết step-by-step xem [openclaw-five-steps](../03-agent-loop/openclaw-five-steps.md).

---

## 4. Agent = workspace + prompt + binding

Mỗi agent có:

- **Identity**: `id` (slug), `name` (display).
- **Workspace**: thư mục local chứa file agent đụng tới. `~/openclaw/workspaces/<agentId>/`.
- **agentDir**: thư mục chứa cấu hình runtime: `AGENTS.md`, `SOUL.md`, `TOOLS.md`, `MEMORY.md` (bootstrap files auto-inject vào system prompt).
- **Model**: provider + slug + runtime.
- **Tools**: allowlist từ tool registry (inherit + override).
- **Channels**: list channel có quyền route vào.
- **Bindings**: rule match channel/account/peer.
- **Sandbox** (optional): mode + scope.

Một agent **không** biết agent khác tồn tại. Agent isolation là **lớp an toàn cơ bản** -- xem [openclaw-agent-isolation](../08-multi-agent-sessions/openclaw-agent-isolation.md).

---

## 5. Plugin SDK -- ranh giới mở rộng

Tất cả phần mở rộng đi qua **plugin SDK** (`oc/docs/plugins/sdk-overview.md`):

| API | Mục đích |
|-----|----------|
| `api.registerChannel(...)` | Thêm 1 kênh chat |
| `api.registerTool(...)` | Thêm 1 tool model có thể gọi |
| `api.registerCommand(...)` | Thêm 1 slash command CLI |
| `api.registerHook(...)` | Đăng ký callback lifecycle |
| `api.registerCapability(...)` | Đăng ký capability nhóm |
| `api.registerTrustedToolPolicy(...)` | Policy bypass approval cho tool tin tưởng |
| `api.registerInfrastructure(...)` | Backend riêng (memory backend, vector store) |

Mỗi plugin = 1 thư mục có `package.json` + `plugin.json` (manifest) + `src/index.ts` (entry register mọi thứ vào api).

Manifest contract khai báo: tên plugin, version, **contracts.tools** (tool nào plugin này expose), **dependencies** (plugin khác cần load trước), **optional tools** (tool tuỳ ý bật).

---

## 6. Bootstrap files -- agent identity

Khi loop start, Gateway đọc các file markdown trong `agentDir/` để build system prompt:

```
agentDir/
├── AGENTS.md      Tự giới thiệu + rule + role
├── SOUL.md        Personality + voice + style
├── TOOLS.md       Mô tả tool ngôn ngữ tự nhiên (model đọc dễ hơn schema raw)
├── MEMORY.md      Curated long-term memory
├── prompts/       (optional) prompt template extra
└── memory/        Daily notes YYYY-MM-DD.md (KHÔNG auto-inject, search bằng tool)
```

Bootstrap có **char budget** (`bootstrapMaxChars` / `bootstrapTotalMaxChars`) để không bùng nổ system prompt. Quá budget -> truncate + warn. Chi tiết: [openclaw-bootstrap-files](../05-context-memory/openclaw-bootstrap-files.md).

---

## 7. Memory -- 5 backend pluggable

`oc/docs/concepts/memory.md`. Có 5 backend mặc định (xem [openclaw-memory-backends](../05-context-memory/openclaw-memory-backends.md)):

- **memory-core** -- file-based, default.
- **QMD** -- Quoted-Markdown Database, structured.
- **Honcho** -- session memory service.
- **LanceDB** -- vector DB local.
- **Memory Wiki** -- collaborative wiki style.

Plugin có thể `api.registerInfrastructure("memory", ...)` để thêm backend.

**Compaction**: khi history dài, đoạn cũ được tóm tắt thành 1 message, tạo "successor transcript". Identifier (UUID, hash) phải **preserve** -- không tóm tắt mất. Xem [openclaw-compaction-rules](../05-context-memory/openclaw-compaction-rules.md).

---

## 8. Model & failover

OpenClaw tách 4 lớp:

- **Provider** (Anthropic / OpenAI / Azure / vLLM / ...)
- **Model** (slug)
- **Runtime** (flavour agent dùng: thinking / fast / balanced)
- **AuthProfile** (bộ key có thể có nhiều profile / provider)

Khi 1 profile bị 429 -> cooldown N giây, chuyển sang profile khác cùng provider. Khi cả provider down -> fallback chain sang model khác. Loop **giữ context** suốt failover. Chi tiết: [openclaw-fallback-chain](../07-models-providers/openclaw-fallback-chain.md).

---

## 9. Governance -- 3 bức tường gác

Trước khi tool chạy:

```
1. Permission check (config tĩnh)
   tools.allow / tools.deny ở 3 tier (agent / session / turn)

2. Approval (động)
   tools.requireApproval list -> hỏi user qua companion app
   timeout -> deny mặc định

3. Hook (plugin can thiệp)
   before_tool_call: plugin có thể block / mutate args / set requireApproval
```

3 lớp **độc lập** -- không bypass nhau. Hook không decide -> permission check vẫn chạy. Chi tiết: [concept-three-walls](../10-governance-hooks/concept-three-walls.md).

---

## 10. Sandbox (optional)

Mỗi agent có thể có `sandbox.mode`:

- `none` -- agent đụng host trực tiếp (dev mode).
- `process` -- chạy tool trong child process bị giới hạn.
- `firejail` -- Linux jail.
- `docker` -- container per agent.

`sandbox.scope` định nghĩa path agent đụng được, `sandbox.network` định nghĩa truy cập net. Chi tiết: [sandbox-modes](../09-gateway-channels/sandbox-modes.md).

---

## 11. Multi-channel routing

```
bindings:
  - agentId: personal-assistant
    match:
      channel: telegram
      account: my-tele-bot
      peer: "@user_abc"       # chat ID hoặc username
    priority: 100

  - agentId: ops-bot
    match:
      channel: slack
      account: ops-workspace
    priority: 50

  - agentId: fallback
    match: {}                   # catch-all
    priority: 1
```

Khi message vào, Gateway router chọn rule priority cao nhất khớp. Cùng 1 kênh có thể route tới nhiều agent dựa peer/account. Chi tiết: [openclaw-bindings](../08-multi-agent-sessions/openclaw-bindings.md).

---

## 12. Auth & remote access

- **Local mode**: companion app trên cùng máy -> WS qua localhost, không cần auth.
- **Device-token mode**: companion app trên máy khác -> pair qua QR code, device token cấp.
- **Tailscale mode**: cho phép companion truy cập qua Tailnet (mạng riêng), không expose public.

KHÔNG có public WAN access mặc định. Chi tiết: [pairing-and-trust](../09-gateway-channels/pairing-and-trust.md).

---

## 13. Lifecycle session

```
init    -> Message đầu của user vào agent: session tạo, transcript bắt đầu
active  -> Loop chạy, tool, model, stream
idle    -> User không nhắn N phút (default 60)
reset   -> Auto compact + bắt đầu transcript mới (successor)
end     -> Manual end hoặc agent removed
```

Multiple session đồng thời được queue per session-key, không chạy chồng. Chi tiết: [openclaw-session-lifecycle](../08-multi-agent-sessions/openclaw-session-lifecycle.md).

---

## 14. Khi nào nên đọc kỹ OpenClaw

Đọc kỹ OC khi bạn cần:

- Build harness **đa kênh** (không chỉ CLI/web).
- Cần **multi-tenant** với agent isolation.
- Cần **production**: failover, sandbox, audit log.
- Cần **plugin ecosystem** -- 3rd party đóng góp tool/channel/memory backend.

Nếu chỉ cần CLI tool đơn, OpenHarness gọn hơn.

---

## 15. Mở đầu file để đọc tiếp

| Quan tâm | File start |
|----------|-----------|
| Architecture tổng | `oc/docs/concepts/architecture.md` |
| Agent loop | `oc/docs/concepts/agent-loop.md` |
| Plugin SDK | `oc/docs/plugins/sdk-overview.md` |
| Memory | `oc/docs/concepts/memory.md` |
| Multi-agent | `oc/docs/concepts/multi-agent.md` |
| Session | `oc/docs/concepts/session.md` |
| System prompt | `oc/docs/concepts/system-prompt.md` |
| Compaction | `oc/docs/concepts/compaction.md` |
| Model failover | `oc/docs/concepts/model-failover.md` |

---

## Related

- [openharness-tour](./openharness-tour.md) -- tour OH
- [side-by-side](./side-by-side.md) -- 2 hệ trên 1 trang
- [philosophical-differences](./philosophical-differences.md) -- vì sao 2 hệ chọn khác
- [shared-principles](./shared-principles.md) -- nguyên tắc chung

---

## Source pins

- `oc/README.md` -- positioning
- `oc/VISION.md` -- triết lý
- `oc/AGENTS.md` -- plugin boundary rule
- `oc/docs/concepts/architecture.md` -- gateway architecture
- `oc/docs/concepts/agent.md` -- agent runtime contract
- `oc/docs/concepts/agent-loop.md` -- agent loop
- `oc/docs/plugins/sdk-overview.md` -- plugin SDK
- `oc/docs/concepts/memory.md` -- memory backends
- `oc/docs/concepts/multi-agent.md` -- bindings
- `oc/docs/concepts/session.md` -- session lifecycle
