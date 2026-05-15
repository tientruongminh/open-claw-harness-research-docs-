# Shared Principles -- 10 nguyên tắc OpenClaw và OpenHarness cùng tôn trọng

> **TL;DR**
>
> Dù khác stack (TypeScript vs Python), khác form factor (daemon vs CLI), khác audience (end-user vs developer), OpenClaw và OpenHarness vẫn **đồng thuận** trên 10 nguyên tắc thiết kế cốt lõi. Đây là các invariant đáng để **vay** cho bất kỳ harness nào. Vi phạm 1 nguyên tắc -> hệ trở nên khó debug, khó scale, hoặc không an toàn.

---

## 1. Loop là source of truth -- không tách thành microservice

### Nguyên tắc

**1 process sở hữu state của 1 session**. Không sharding loop giữa multiple process. Không lưu state vào DB rồi rehydrate mỗi turn.

### OC làm sao

Gateway daemon là 1 Node process. 1 agent loop chạy trong daemon đó. Persist transcript ra file JSONL, nhưng state in-memory là source of truth khi process còn sống.

### OH làm sao

`QueryEngine._messages` là `list[ConversationMessage]` in-memory. Restart -> resume từ JSONL transcript, nhưng state là dict in-process.

### Tại sao quan trọng

- DB roundtrip / IPC mỗi turn = 10-100ms latency bonus.
- Concurrency control phức tạp khi state distributed.
- Crash mid-loop -> state lệch giữa cache và DB.

⚠️ Anti-pattern: "agent state in Redis" -> mỗi turn read+write Redis -> latency + race condition.

Xem [adr-001-loop-per-process](../12-design-decisions/adr-001-loop-per-process.md).

---

## 2. Tool là code, không phải data

### Nguyên tắc

Tool phải là **class / function** có schema typed, không phải JSON record ngồi trong DB. Lý do: code = test-able + version control + import-time validation.

### OC làm sao

`api.registerTool(...)` -- plugin code call. Tool spec dùng TypeBox (compile-time + runtime). Manifest `contracts.tools` chỉ là **discovery list**, không define tool.

### OH làm sao

`class MyTool(BaseTool)` -- subclass code. Schema = Pydantic model. Registry là dict trong code.

### Tại sao quan trọng

- DB-driven tool = bug class "tool spec drift": tool prod vs tool test khác nhau.
- Schema phải typed để LLM provider validate.
- Refactor tool name = grep code, không phải SQL migration.

⚠️ Anti-pattern: "tool table" + "tool_args jsonb" + parse dynamic. Xem [adr-002-tool-is-code](../12-design-decisions/adr-002-tool-is-code.md), [ap-03-tool-as-data](../13-anti-patterns/ap-03-tool-as-data.md).

---

## 3. Permission nằm ngoài tool

### Nguyên tắc

Tool **không tự xin phép**. Permission check là 1 lớp riêng (`PermissionChecker` OH, `tools.allow/deny + before_tool_call hook` OC) chạy **trước** tool.

### OC làm sao

Trước khi loop gọi tool:

```
1. config check (tools.allow/deny)
2. before_tool_call hooks chain (plugins có thể block / requireApproval)
3. approval flow (user confirm)
4. tool.execute() finally
```

Tool body chỉ làm 1 việc: thực thi.

### OH làm sao

```python
async def _execute_tool(self, tool_call):
    decision = await self.permission_checker.check(tool_call.name, tool_call.args)
    if decision == DENIED:
        return ToolResult(error="permission denied")
    if decision == NEEDS_APPROVAL:
        user_answer = await self._ask_user(...)
    return await tool.execute(args, ctx)
```

### Tại sao quan trọng

- Tool code không biết user là ai, agent là ai -> không thể decide đúng permission.
- Audit log permission decision tập trung.
- Plug-in policy không cần fork tool.

⚠️ Anti-pattern: `def execute(...): if not is_admin(): raise`. Xem [adr-003-permission-outside-tool](../12-design-decisions/adr-003-permission-outside-tool.md), [ap-10-permission-inside-tool](../13-anti-patterns/ap-10-permission-inside-tool.md).

---

## 4. Pair `tool_use` ↔ `tool_result` không tách rời

### Nguyên tắc

Khi model trả `tool_use_block`, **phải** có 1 `tool_result_block` tương ứng trong message kế tiếp. Compaction, sanitize, trim -- mọi thao tác phải **giữ pair** hoặc xoá cả 2.

### OC làm sao

`compaction.identifierPolicy` + sanitize trước mỗi call. Truncate logic check pair trước khi cắt.

### OH làm sao

`sanitize_conversation_messages` (`oh/src/openharness/engine/query_engine.py`) -- xoá orphan `tool_use` không có `tool_result` kèm.

### Tại sao quan trọng

`BadRequestError: No tool output found for tool_use_id ...` là lỗi #1 khi compaction/trim sai. Model API requires strict pairing.

⚠️ Anti-pattern: trim "last 50 messages" naively. Xem [adr-004-pair-tool-use-result](../12-design-decisions/adr-004-pair-tool-use-result.md), [ap-04-orphan-tool-use](../13-anti-patterns/ap-04-orphan-tool-use.md).

---

## 5. Prompt cache boundary -- stable head + volatile tail

### Nguyên tắc

System prompt phải có cấu trúc **xác định**: phần header bất biến (system rules + tool spec + bootstrap files) đặt **trước**, phần volatile (history + current user turn) đặt **sau**. Cache provider (Anthropic, OpenAI) cache phần header.

### OC làm sao

3-layer assembly (`oc/docs/concepts/system-prompt.md`): base / project / dynamic. Mỗi layer có rule "có được change giữa turn không".

### OH làm sao

`oh/src/openharness/prompts/system_prompt.py`: build base + environment + CLAUDE.md trước, history sau. Environment có date (volatile nhẹ), nhưng date không đổi trong 1 phút -> cache vẫn hit 1 phút.

### Tại sao quan trọng

- Anthropic prompt cache giảm 90% chi phí cho phần cached.
- Inject volatile data vào head = bust cache mỗi turn = đốt tiền.

✅ Pattern: tách "static tools/system" lên head, "dynamic skills" xuống tail nếu được. Xem [adr-005-prompt-cache-boundary](../12-design-decisions/adr-005-prompt-cache-boundary.md).

---

## 6. Memory là file, không phải hidden DB

### Nguyên tắc

Memory **persist dưới dạng file Markdown** trong workspace, không phải state ẩn trong process / hidden DB. User mở file đọc được, edit được, version control được.

### OC làm sao

`MEMORY.md`, `memory/YYYY-MM-DD.md`, `agentDir/*.md` -- file thật trong filesystem. Memory backend (Honcho, LanceDB) là **index over files**, không phải source of truth.

### OH làm sao

`oh/src/openharness/memory/manager.py` -- read/write file. `atomic_write_text` để chống half-write. `exclusive_file_lock` để chống race.

### Tại sao quan trọng

- User own data, không lock-in vendor.
- Git diff memory changes -> debug + audit.
- Multi-tool có thể đụng file (editor, grep, ...).

⚠️ Anti-pattern: memory chỉ trong RAM / database vendor-locked. Xem [adr-006-memory-is-file](../12-design-decisions/adr-006-memory-is-file.md).

---

## 7. Hook là callback không phải plugin (cho OH); Hook + plugin tách rõ (OC)

### Nguyên tắc

Hook là **function** chạy tại lifecycle event. Hook **không có quyền** ngầm -- phải explicitly set decision (block / allow / requireApproval). Hook không decide -> harness vẫn check permission.

### OC làm sao

`api.registerHook(event, fn)`. Fn nhận event + ctx, return `{ block: bool, requireApproval, args, ... }`. Decision semantics: `block: false` **không** nghĩa allow -- nghĩa "không decide".

### OH làm sao

`HookEvent` enum + `HookManager.register(event, fn)`. Fn có thể raise hoặc return reject.

### Tại sao quan trọng

- Hook can thiệp nhưng không tự ý.
- Nhiều hook cùng event -> chain rõ thứ tự.
- Plugin có thể disable hook không ảnh hưởng tool registration.

✅ Pattern: `block: false === undecided`. Xem [adr-008-block-false-no-decision](../12-design-decisions/adr-008-block-false-no-decision.md).

---

## 8. Compaction != pruning

### Nguyên tắc

Khi history dài: chọn **compaction** (tóm tắt history cũ thành 1 message) thay vì **pruning** (cắt tool result để giữ message). Tóm tắt phải **giữ identifier** (UUID, hash, ID database).

### OC làm sao

`compaction.model`: model riêng cho summary. `identifierPolicy: preserve` mặc định. `successor transcript`: tạo file mới, giữ file cũ làm archive. Byte guard `maxActiveTranscriptBytes`.

### OH làm sao

`run_query` detect token > threshold OR error pattern -> tóm tắt. Pair preservation. Successor in-place replace `_messages`.

### Tại sao quan trọng

- Pruning mất context, agent quên giữa chừng.
- Compaction giữ "story" nhưng cắt detail tool intermediate.
- Identifier preservation = không lừa model bằng "id_abc" thành "id_some".

✅ Pattern: 2 layers (active head + compacted summary). Xem [adr-016-compaction-not-pruning](../12-design-decisions/adr-016-compaction-not-pruning.md), [adr-018-identifier-preservation](../12-design-decisions/adr-018-identifier-preservation.md).

---

## 9. Streaming là event level, không phải token raw

### Nguyên tắc

Output stream theo **event** có nghĩa (`text_delta`, `tool_use_start`, `tool_use_input_delta`, `usage`, `error`, `completed`), không phải SSE raw token. Event level cho phép channel adapter render khác nhau và cho UI biết khi nào "model đang dùng tool".

### OC làm sao

Streaming events qua WS với envelope `{type, payload, sessionId}`. Companion app + channel plugin đều subscribe events tương ứng.

### OH làm sao

`oh/src/openharness/engine/stream_events.py` định nghĩa enum events. `submit_message` yields `StreamEvent` objects.

### Tại sao quan trọng

- Different channels render khác nhau (Slack vs Telegram vs TUI).
- Tool-use indicator: user thấy "agent đang dùng tool X" -> không nghĩ bot hang.
- Replay log: event log dễ debug hơn token stream.

✅ Pattern: enum events thay raw text. Xem [adr-015-streaming-events-not-tokens](../12-design-decisions/adr-015-streaming-events-not-tokens.md).

---

## 10. CLAUDE.md / AGENTS.md là contract bootstrap

### Nguyên tắc

Có **convention file name** để inject vào system prompt mà không cần khai báo: `AGENTS.md`, `CLAUDE.md`, `MEMORY.md`, `SOUL.md`, `TOOLS.md`. Harness auto-discover từ cwd / workspace / agentDir.

### OC làm sao

`agents.defaults.documentationFiles` -- list default bootstrap. Custom file qua plugin.

### OH làm sao

`oh/src/openharness/prompts/claudemd.py` -- discover `CLAUDE.md` trong cwd + parents. `AGENTS.md` cũng được discover.

### Tại sao quan trọng

- Standard naming -> user/team biết file ở đâu.
- Cross-tool compat (Claude Code, Cursor, OpenClaw, OpenHarness đều đọc).
- Inject với budget -> tránh prompt blowup.

✅ Pattern: convention over configuration. Xem [adr-019-deterministic-prompt-order](../12-design-decisions/adr-019-deterministic-prompt-order.md).

---

## Tổng kết

10 nguyên tắc là **tinh thần chung** của 2 hệ. Khi build harness của bạn:

- 10/10 -> đủ standard.
- 7/10 -> ok, biết tại sao bỏ 3 cái.
- <7 -> dễ rớt sau 6 tháng vận hành.

Mỗi nguyên tắc có ADR (Architecture Decision Record) riêng -- xem chương 12.

---

## Related

- [philosophical-differences](./philosophical-differences.md) -- chỗ 2 hệ chọn khác
- [mental-model-the-seven-walls](../01-foundations/mental-model-the-seven-walls.md) -- 7 wall
- [chapter 12 -- ADR list](../12-design-decisions/) -- chi tiết từng quyết định

---

## Source pins

- `oc/AGENTS.md` -- OC plugin rule
- `oh/README.md` -- harness definition
- `oc/VISION.md` -- triết lý
- `oc/docs/concepts/system-prompt.md` -- prompt boundary
- `oh/src/openharness/engine/query_engine.py` -- in-process state
- `oh/src/openharness/memory/manager.py` -- file lock pattern
