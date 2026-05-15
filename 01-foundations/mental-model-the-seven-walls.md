# Mental Model: The Seven Walls

> **TL;DR**
>
> Mọi harness có giá trị đều **chia nhỏ** thành 7 module tách biệt — gọi là "7 bức tường". Mỗi bức là **một ranh giới đóng**: code bên trong tự chịu trách nhiệm 1 thứ, không xé sang bức khác. Khi 2 bức blend lại → hệ trở nên không debug nổi, không thay thế nổi, không an toàn.
>
> 7 bức: **Loop / Tool / Context / Memory / Model & Providers / Channels & I-O / Governance**. OpenClaw và OpenHarness đều tôn trọng 7 ranh giới này dù vẽ ra khác nhau.

---

## 1. Tại sao "tường", không phải "lớp"

"Layer" gợi xếp chồng (network 7 layer). Nhưng harness không phải pipeline xếp chồng — nó là một **process** với nhiều module song song nói chuyện với nhau qua interface. Đó là metaphor "phòng" — mỗi module là một phòng, có cửa định danh, không tự đục lỗ sang phòng khác.

```
                           +---------------------+
   inbound  ───►  CHANNELS │   (Wall 6)          │  outbound
                  ───────► │  channel plugins    │ ◄────────
                           └────────┬────────────┘
                                    │
                                    ▼
                           ┌─────────────────────┐
                           │      LOOP           │  (Wall 1)
                           │  intake → assemble  │
                           │  → call → dispatch  │
                           │  → persist → stream │
                           └─┬───────┬───────┬───┘
                             │       │       │
              ┌──────────────┘       │       └──────────────┐
              ▼                      ▼                      ▼
       ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
       │   TOOLS     │        │  CONTEXT    │        │   MODEL     │
       │  (Wall 2)   │        │  (Wall 3)   │        │  (Wall 5)   │
       │ registry    │        │ prompt asm  │        │ providers   │
       │ schema      │        │ history     │        │ auth profile│
       │ approve     │        │ injection   │        │ fallback    │
       └──────┬──────┘        └──────┬──────┘        └─────────────┘
              │                      │
              │                      ▼
              │              ┌─────────────┐
              │              │   MEMORY    │  (Wall 4)
              │              │   (Wall 4)  │
              │              │ MEMORY.md   │
              │              │ daily notes │
              │              │ compaction  │
              │              └─────────────┘
              │
              ▼
       ┌─────────────────────┐
       │   GOVERNANCE        │  (Wall 7)
       │  permission / hook  │
       │  approval / sandbox │
       └─────────────────────┘
```

Mũi tên = cửa giao tiếp. Không có cửa = không được nhảy qua.

---

## 2. Wall 1 — **Loop**

**Trách nhiệm**: chạy đúng vòng "intake → context assembly → model call → tool dispatch → persist + stream", lặp tới max_turns hoặc tới khi model trả không có tool_call. Một lượt trả lời = một lần xuyên loop từ đầu đến cuối.

**Đặc trưng**:

- 1 process / 1 session = 1 loop tại 1 thời điểm (không gọi loop chồng).
- Có **trạng thái có tên** trong loop (`run_status`, `task_focus`, `pending_approval`).
- Có cap (max_turns, max_runtime, max_tokens) để tránh vô tận.
- Không được biết kênh nào gửi (channel work là Wall 6).

**OpenClaw**: `agentic loop` (`oc/docs/concepts/agent-loop.md`) — 5 bước, có queueing per session, hook surface 8 điểm.

**OpenHarness**: `QueryEngine.submit_message → run_query` (`oh/src/openharness/engine/query.py`) — async function lặp turn, 14 error pattern bắt prompt-too-long.

**Bài kiểm**: "Một lượt trả lời chạy hết bao nhiêu file? Bạn trace bằng stack trace được không?" — Trả lời ≤5 file là sạch. ≥20 file = framework hangover.

---

## 3. Wall 2 — **Tool**

**Trách nhiệm**: định nghĩa, đăng ký, gọi tool. Lưu schema để model thấy, validate input, gọi đúng function, trả `ToolResult`.

**Đặc trưng**:

- Tool có **name immutable** (không đổi sau khi prompt cache).
- Tool spec là **code** (`BaseTool` subclass / `api.registerTool` call), không phải JSON ngồi đâu đó.
- Có **schema strong-typed** (Pydantic / TypeBox).
- Có flag `is_read_only` cho permission tier.
- Permission check nằm **ngoài** tool (Wall 7).

**OpenClaw**: `api.registerTool` + manifest `contracts.tools` + 3-tier allow/deny (`oc/docs/plugins/building-plugins.md`).

**OpenHarness**: `BaseTool` ABC + `ToolRegistry` (`oh/src/openharness/tools/base.py:35-90`).

**Bài kiểm**: "Tôi muốn thêm 1 tool mới — tôi sửa 1 file hay 5 file? Tool có thể bị 1 user gọi nhưng cấm 1 user khác không?"

Chi tiết → [chapter 04](../04-tool-management/concept-tool-as-contract.md).

---

## 4. Wall 3 — **Context**

**Trách nhiệm**: dựng **working snapshot** cho 1 turn — gồm system prompt, history, dynamic injection (skill, file, time, project context). Là input vào model call.

**Đặc trưng**:

- **Stable head + volatile tail** để tận dụng prompt cache.
- **Sanitize** history (pair tool_use/tool_result, không để orphan).
- Injection có **budget** (bootstrapMaxChars, bootstrapTotalMaxChars).
- Working context = **ephemeral** — sống 1 turn rồi đi, không persist (persist là Wall 4).

**OpenClaw**: 3-layer assembly (`oc/docs/concepts/system-prompt.md`) — base / project / dynamic.

**OpenHarness**: `_messages` in-process (`oh/src/openharness/engine/query_engine.py`) + `sanitize_conversation_messages` + system prompt builder (`oh/src/openharness/prompts/system_prompt.py`).

**Bài kiểm**: "Cache hit rate của bạn bao nhiêu? Nếu cache bị bust mỗi turn → bạn đặt volatile data vào stable head."

Chi tiết → [chapter 05](../05-context-memory/concept-five-layers.md) + [chapter 06](../06-prompt-skills/concept-assembly-pipeline.md).

---

## 5. Wall 4 — **Memory**

**Trách nhiệm**: lưu **persistent state** sống qua process restart, qua session, qua agent. Cấu trúc tách rõ "curated vs auto-generated", "global vs session", "search vs inject".

**Đặc trưng**:

- **File-based** (Markdown) là chuẩn — không hidden state.
- **MEMORY.md curated** auto-inject vào system prompt.
- **Daily notes / slug notes** không inject, model tự search qua tool.
- **Compaction** ≠ pruning (xem [openclaw-compaction-rules](../05-context-memory/openclaw-compaction-rules.md)).
- **Atomic write + file lock** vì nhiều process có thể đụng vào.

**OpenClaw**: 5 backend pluggable (memory-core, QMD, Honcho, LanceDB, Memory Wiki) — `oc/docs/concepts/memory.md`.

**OpenHarness**: `MemoryManager` + `exclusive_file_lock` + `atomic_write_text` (`oh/src/openharness/memory/manager.py`).

**Bài kiểm**: "Khi user nhắc 'tuần trước tôi nói X', bạn lấy X từ đâu? Search hay inject?"

---

## 6. Wall 5 — **Model & Providers**

**Trách nhiệm**: kết nối với model thực — Anthropic, OpenAI, Azure, vLLM... Xử lý auth, retry, fallback, streaming, cost tracking.

**Đặc trưng**:

- **Tách 4 khái niệm**: Provider (vendor) / Model (slug) / Runtime (agent flavour) / AuthProfile (key set).
- **AuthProfile rotation**: dùng cùng provider nhưng nhiều key, có cooldown khi rate-limit.
- **Fallback chain**: model A fail → model B → model C, có rule "fall qua provider tốt hơn vs rẻ hơn".
- Streaming là **event level** (`tool_use_start`, `text_delta`, `usage`), không phải token raw.

**OpenClaw**: model registry + fallback (`oc/docs/concepts/agent-runtimes.md`, `model-failover.md`).

**OpenHarness**: provider abstraction nhẹ (`oh/src/openharness/api/`).

**Bài kiểm**: "Khi 1 key bị 429, hệ bạn tự xoay sang key khác hay user phải đợi? Khi 1 model bị down, fallback có giữ tool/cache không?"

Chi tiết → [chapter 07](../07-models-providers/concept-taxonomy.md).

---

## 7. Wall 6 — **Channels & I-O**

**Trách nhiệm**: nhận message từ kênh (Telegram, Slack, mobile app, CLI, WebChat), trả message ra cùng kênh. **KHÔNG** biết loop chạy gì, KHÔNG biết model là ai.

**Đặc trưng**:

- **Channel = plugin**, không phải code trong loop.
- 1 channel có **N accounts** (user A có Telegram của A, user B có Telegram của B).
- DM scoping: ai được nhắn vào chat bot? Allowlist.
- Inbound chuẩn hoá thành `IntakeEvent`, outbound chuẩn hoá thành `StreamEvent`.
- Channel-specific policy (rate, format) **không leak** vào loop.

**OpenClaw**: channel plugin (`oc/docs/plugins/`) — Telegram, Slack, Discord, mac app, mobile.

**OpenHarness**: chủ yếu CLI/TUI → Wall 6 cực mỏng. Đây là sự khác biệt lớn giữa OC và OH.

**Bài kiểm**: "Nếu mai bạn thêm Twitter DM channel — bạn động vào Wall 1 (Loop) không? Nếu có → bạn đang blend."

Chi tiết → [chapter 09](../09-gateway-channels/gateway-architecture.md).

---

## 8. Wall 7 — **Governance**

**Trách nhiệm**: gác cửa **giữa** model và hành động. 3 lớp gác độc lập, ai cũng có thể từ chối:

| Lớp | OpenClaw | OpenHarness |
|-----|----------|-------------|
| **Permission** (cấu hình tĩnh) | `tools.allow` + `tools.deny` 3 tier | `PermissionChecker` + `denied_tools`/`allowed_tools` |
| **Approval** (động, hỏi user) | `requireApproval` flow trong hook | Interactive `ask_user_question` cho mutating tools (default mode) |
| **Hook** (plugin can thiệp) | `before_tool_call`, `after_tool_call`, `on_message_received` | `HookEvent.PRE_TOOL_USE`, `POST_TOOL_USE` |

**Đặc trưng**:

- **Permission outside tool**: tool không tự xin phép, harness gọi `PermissionChecker.check(tool, args)` trước mỗi call.
- **Approval có timeout**: không chặn loop vô hạn, hết thời gian → decision mặc định (deny).
- **`block: false` ≠ allow**: hook không decide → harness vẫn check permission. Decide là khi hook explicit set `block: true|false`.
- **Sandbox** là tầng vật lý cuối: container/firejail/process isolation chạy tool.

**Bài kiểm**: "Nếu plugin code có bug, hệ bạn có thể bị bypass permission không?"

Chi tiết → [chapter 10](../10-governance-hooks/concept-three-walls.md).

---

## 9. Wall blending — anti-pattern

Khi 2 bức tường bị **blend** (code chung 1 chỗ, không phân chia rõ):

| Blend | Triệu chứng | Hậu quả |
|-------|-------------|---------|
| Loop + Channel | Loop biết `if channel == "telegram"` | Thêm channel = sửa loop |
| Loop + Tool | Loop có `if tool == "file_write"` | Thêm tool = sửa loop, dễ break |
| Tool + Permission | Tool tự gọi `prompt_user(...)` xin phép | Không thể audit, không thể disable |
| Context + Memory | History tự ghi vào MEMORY.md | Spam memory, không curate được |
| Model + Loop | Loop biết `if model == "gpt-4"` retry kiểu A, `if model == "claude"` retry kiểu B | Thêm model = sửa loop |
| Channel + Governance | DM allowlist nằm trong channel plugin code | Mỗi channel có 1 luật riêng → leak |
| Memory + Tool | Tool tự update MEMORY.md mà không qua memory manager | Race condition, không lock |

Mỗi cặp blend là 1 anti-pattern riêng — xem [chapter 13](../13-anti-patterns/ap-01-manager-of-managers.md).

---

## 10. "Wall test" — self-audit checklist

Khi review 1 harness (của bạn hay của người khác), hỏi 7 câu:

1. **Loop**: Trace 1 lượt từ inbound đến outbound — bao nhiêu file? (≤7 = ổn)
2. **Tool**: Thêm tool mới — sửa bao nhiêu file? (1 hoặc 2 = ổn)
3. **Context**: Cache hit rate / prompt cache có ổn định không?
4. **Memory**: Khi process restart, hệ nhớ lại gì? Curated hay raw?
5. **Model**: 1 key bị 429 → hệ xoay tự động hay người phải can thiệp?
6. **Channels**: Thêm 1 channel mới — Wall 1 có bị động không?
7. **Governance**: Plugin có thể bypass permission không?

Nếu **5/7** trở lên = OK. **<5** = cần refactor trước khi scale.

---

## 11. Sequencing rule — build wall theo thứ tự nào

Khi tự build harness, dựng tường **đúng thứ tự**:

```
1. Loop          (≤200 LOC Python)   — chạy được 1 turn
2. Tool          (≤100 LOC)          — đăng ký 3-5 tool đơn giản
3. Memory        (≤100 LOC)          — MEMORY.md inject + manager
4. Context       (≤80 LOC)           — assemble + sanitize
5. Model         (≤80 LOC)           — wrap 1 provider
6. Governance    (≤100 LOC)          — permission mode + interactive ask
7. Channels      (≤50 LOC + plugin)  — sau cùng, khi đã ổn 6 wall trên
```

Lý do thứ tự:

- **Loop trước**: phải chạy được mới biết các wall khác có ý nghĩa gì.
- **Tool sớm**: định nghĩa contract trước khi đa dạng hoá.
- **Memory trước Context**: memory inject vào context, không ngược.
- **Governance gần cuối**: cần Tool + Channel đầy đủ mới có gì để gác.
- **Channels sau cùng**: thêm channel dễ, mà thêm channel sớm dễ bị blend Wall 1+6.

Xem [chapter 11 — order-of-build](../11-rebuild-blueprint/order-of-build.md).

---

## Related

- [what-is-a-harness](./what-is-a-harness.md) — định nghĩa harness
- [concept-the-loop](../03-agent-loop/concept-the-loop.md) — Wall 1 đầy đủ
- [concept-tool-as-contract](../04-tool-management/concept-tool-as-contract.md) — Wall 2 đầy đủ
- [concept-five-layers](../05-context-memory/concept-five-layers.md) — Wall 3+4 sâu
- [concept-taxonomy](../07-models-providers/concept-taxonomy.md) — Wall 5 sâu
- [concept-control-plane](../09-gateway-channels/concept-control-plane.md) — Wall 6 (chỉ OpenClaw)
- [concept-three-walls](../10-governance-hooks/concept-three-walls.md) — Wall 7 sâu
- [order-of-build](../11-rebuild-blueprint/order-of-build.md) — thứ tự dựng MVP

---

**Source pins**

- `oh/src/openharness/engine/query.py` — Loop sạch top-down
- `oh/src/openharness/tools/base.py:35-90` — Tool wall
- `oh/src/openharness/engine/query_engine.py` — Context wall
- `oh/src/openharness/memory/manager.py` — Memory wall
- `oh/src/openharness/api/` — Model wall (nhẹ)
- `oh/src/openharness/permissions/checker.py` — Governance
- `oc/docs/concepts/agent.md` — Agent runtime contract
- `oc/docs/concepts/agent-runtimes.md` — tách provider/model/runtime/channel
- `oc/docs/plugins/sdk-overview.md` — plugin = đơn vị mở rộng
