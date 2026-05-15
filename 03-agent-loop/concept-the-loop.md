# Concept: The Agent Loop

> **TL;DR**
>
> **Agent loop** là vòng lặp "intake -> context assembly -> model call -> tool dispatch -> persist + stream" chạy cho mỗi lượt user. Một lượt có thể nhiều **turn** (mỗi turn = 1 lần gọi model). Loop dừng khi: (a) model trả text không có `tool_use`, (b) max_turns đạt, hoặc (c) error không recover được. Mọi harness có giá trị đều **chia trách nhiệm** giữa 5 bước này; blend chúng = framework hangover.

---

## 1. Vì sao loop là khái niệm trung tâm

Khác với chat-completion 1-shot (`prompt -> reply -> done`), agent harness phải **chạy nhiều lần** model trong 1 lượt user vì model có thể yêu cầu **dùng tool** trước khi trả lời. Mỗi lần lặp = 1 turn:

```
User: "Đọc file requirements.txt và cài dependencies"

Turn 1: Model gọi tool file_read(path=requirements.txt)
        -> Tool trả nội dung
Turn 2: Model gọi tool bash(cmd="pip install -r requirements.txt")
        -> Tool trả output
Turn 3: Model trả text "Đã cài 5 packages: ..."
        -> Stop (no tool_use)
```

Không có loop -> mỗi turn user phải tự kích hoạt lại model. Có loop -> 1 input user = N turn, agent tự đi đến đáp án.

---

## 2. Cấu trúc 5 bước

```
+--------------------------------------------------------------+
|                      AGENT LOOP                              |
|                                                              |
|  +-----------+   +-----------+   +-----------+               |
|  | 1. INTAKE |-->| 2. CTX    |-->| 3. MODEL  |               |
|  |           |   |   ASSEMB  |   |   CALL    |               |
|  +-----------+   +-----------+   +-----+-----+               |
|                                        |                     |
|                                        v                     |
|  +-----------+   +-----------+   +-----------+               |
|  | 5. PERSIST|<--| 4. TOOL   |<--| has tool? |               |
|  |  & STREAM |   |  DISPATCH |   | yes/no    |               |
|  +-----------+   +-----------+   +-----+-----+               |
|        |               |               |                     |
|        |               +----back to 3--+ (next turn)         |
|        v                                                     |
|     done                                                     |
+--------------------------------------------------------------+
```

### Bước 1 -- Intake

- Nhận user input (message, attachment, command).
- Validate (length, format).
- Chuẩn hoá: convert sang `ConversationMessage` (role=user, content blocks).
- Append vào history.

### Bước 2 -- Context Assembly

- Build system prompt (base + bootstrap files + memory + skills).
- Sanitize history (xoá orphan tool_use, fix encoding).
- Apply prompt cache boundary (stable head + volatile tail).
- Inject dynamic context (time, project state, task focus).

### Bước 3 -- Model Call

- Send messages + tools schema to LLM provider.
- Stream response (event level).
- Capture text + tool_use blocks.
- Track usage (tokens, cost).

### Bước 4 -- Tool Dispatch

- For each `tool_use` block model trả:
  - Permission check (allow / deny / requireApproval).
  - Execute tool with validated args.
  - Capture `ToolResult`.
  - Append `tool_result` block to history.
- Hooks: `PRE_TOOL_USE`, `POST_TOOL_USE`.

### Bước 5 -- Persist + Stream

- Yield stream events tới caller (UI / channel).
- Append assistant turn to history.
- Persist transcript (JSONL append).
- Update memory state nếu có.
- Auto-compact check.

Sau bước 5, loop **quay lại bước 3** (next turn) nếu model có tool_use, hoặc **exit** nếu không.

---

## 3. Điều kiện dừng loop

| Điều kiện | Hành vi |
|-----------|---------|
| Model trả text không có `tool_use` | Stop, return final reply |
| `max_turns` đạt | Raise `MaxTurnsExceeded` hoặc graceful stop |
| Tool trả error không recoverable | Stop, return error |
| User cancel (Ctrl+C, channel disconnect) | Cleanup + stop |
| Compaction failed catastrophically | Stop, abort lượt |
| Token usage exceeds context | Auto-compact, retry; nếu fail -> stop |

---

## 4. Loop ownership

**1 process / 1 session = 1 loop tại 1 thời điểm**. Đây là **invariant** quan trọng:

- Không chạy 2 loop song song trên cùng session (race history).
- Khi user gửi 2 message nhanh -> queueing, không spawn 2 loop.
- Multi-agent = N session = N loop, nhưng mỗi session vẫn single-loop.

Lý do:

- `_messages` / transcript là source of truth in-memory. 2 loop ghi đồng thời = lost write.
- Tool side-effects (write file) cần ordering.
- Cost tracker, hook chain cần consistent.

Xem [adr-001-loop-per-process](../12-design-decisions/adr-001-loop-per-process.md).

---

## 5. Hook surface

Mỗi bước loop có hook để plugin can thiệp:

| Bước | Hook (OpenClaw) | Hook (OpenHarness) |
|------|-----------------|---------------------|
| 1. Intake | `on_message_received` | `USER_PROMPT_SUBMIT` |
| 2. Context | `before_context_assembly` | (qua tool_metadata) |
| 3. Model | `before_model_call`, `after_model_call` | `PRE_MODEL_CALL`, `POST_MODEL_CALL` |
| 4. Tool | `before_tool_call`, `after_tool_call` | `PRE_TOOL_USE`, `POST_TOOL_USE` |
| 5. Persist | `before_message_send`, `after_session_end` | `ON_AGENT_OUTPUT` |

Hook **không decide ngầm** -- phải explicit set decision (block / allow / requireApproval). Hook không decide -> harness tiếp tục bình thường.

Xem [openclaw-plugin-hooks-catalog](../10-governance-hooks/openclaw-plugin-hooks-catalog.md), [openharness-hook-events](../10-governance-hooks/openharness-hook-events.md).

---

## 6. State trong loop

Loop **không stateless** -- nó giữ state qua các turn:

| State | OpenClaw | OpenHarness |
|-------|----------|-------------|
| Conversation history | `_messages` per agent | `QueryEngine._messages` |
| Tool metadata / scratchpad | (varies) | `tool_metadata: dict` |
| Task focus | (implicit prompt) | `task_focus_state` (goal, recent_goals, active_artifacts, verified_state, next_step) |
| Cost tracker | Per session | `CostTracker` per QueryEngine |
| Pending approval | Queue | `permission_prompt` callback |

State sống trong process. Persist ra disk định kỳ. Khi process die -> rehydrate từ JSONL transcript.

Xem [openharness-task-focus-state](./openharness-task-focus-state.md).

---

## 7. Streaming vs blocking

Loop **phải stream**:

- User thấy text từng phần (50-100ms first token).
- Tool indicator: user biết "agent đang dùng tool X" trước khi tool xong.
- Cancellation: user cancel mid-stream -> abort tool, không waste tokens.

Stream **event level**, không phải raw token (xem [adr-015-streaming-events-not-tokens](../12-design-decisions/adr-015-streaming-events-not-tokens.md)). Event types:

- `text_delta` -- chunk text từ model.
- `tool_use_start` -- model bắt đầu emit tool_use block.
- `tool_use_input_delta` -- args đang streaming.
- `tool_execution_started` -- harness sắp chạy tool.
- `tool_execution_completed` -- tool xong.
- `assistant_turn_complete` -- 1 turn xong.
- `usage` -- token usage update.
- `error` -- soft error.
- `compact_progress` -- compaction đang chạy.

---

## 8. Timeout layers

Loop có **nhiều layer timeout** -- không phải 1 timeout duy nhất:

1. **Tool timeout** (per tool execute) -- 30s default cho file/shell, lâu hơn cho web.
2. **Turn timeout** (1 lần gọi model) -- 60-120s.
3. **Session timeout** (toàn lượt user) -- 300s default.
4. **Stuck warn** (no event for X ms) -- 30s -> warn log.
5. **Stuck abort** -- 120s -> force kill.

Mỗi layer là **failsafe** layer dưới. Tool timeout fail -> turn timeout vẫn chặn. Turn timeout fail -> session timeout chặn.

Xem [openclaw-timeouts](./openclaw-timeouts.md).

---

## 9. Khác biệt giữa "turn" và "lượt user"

| | Định nghĩa |
|--|-----------|
| **Turn** | 1 lần gọi model (input messages -> output assistant message) |
| **Lượt user** | 1 user message -> N turn -> stop. Một lượt có thể 1-N turn. |
| **Session** | Sequence các lượt user, có lifecycle (init/active/idle/reset/end) |

`max_turns` config:
- OH `QueryEngine.__init__` default = **8** (nhỏ, conservative).
- OH `QueryContext` default = **200** (cho phép loop sâu khi explicit override).
- OC `agents.defaults.maxTurns` default = **20**.

Why 8 nhỏ? Để tránh runaway agent trong dev. Production khi cần dài hơn override explicit.

Xem [openharness-max-turns](./openharness-max-turns.md).

---

## 10. Anti-pattern: loop nhúng vào tool

⚠️ **Bad**: Tool gọi lại model bên trong execute:

```python
class WeirdTool(BaseTool):
    async def execute(self, args, ctx):
        # tool tự gọi model bên trong -- BAD
        result = await ctx.api_client.stream(messages=[...])
        return ToolResult(output=result)
```

Vì sao bad:

- Loop ownership broken (nested loop).
- Permission check không bao quát turn lồng.
- Cost tracker không thấy.
- Hook không trigger.

✅ **Good**: Tool chỉ làm 1 việc xác định. Cần multi-step thinking -> spawn sub-agent qua `agent` tool, sub-agent có loop riêng.

Xem [ap-01-manager-of-managers](../13-anti-patterns/ap-01-manager-of-managers.md).

---

## 11. Loop là invariant -- không tuỳ chỉnh per-tool

Một tool **không** được tuỳ chỉnh hành vi loop (skip permission, skip hook, force compact). Lý do:

- Audit: mọi tool đi qua cùng đường = log nhất quán.
- Test: pattern fixed = test fixture chung.
- Security: tool malicious không thể bypass.

Tool **có thể** request `requireApproval` qua return value, nhưng **không tự ý** bypass.

---

## 12. Mental model: loop là state machine

```
    +-------+      +---------+      +--------+      +-------+
    | INIT  | ---> | ASSEMBLE| ---> | MODEL  | ---> | EVAL  |
    +-------+      +---------+      +--------+      +---+---+
        ^                                               |
        |          +-----------+      +--------+        |
        +----------|  PERSIST  | <----| TOOL   | <------+ (if tool_use)
                   +-----+-----+      +--------+        |
                         |                              | (else)
                         +------------------------------+
                                       |
                                       v
                                    +-----+
                                    |DONE |
                                    +-----+
```

State `EVAL`: model output -> kiểm tra có tool_use không -> branch.

Mỗi state có invariant. Transition rõ. Đó là pattern "agent loop = state machine với 5-6 state".

---

## Related

- [openclaw-agentic-loop](./openclaw-agentic-loop.md) -- OC version
- [openclaw-five-steps](./openclaw-five-steps.md) -- OC 5 bước
- [openharness-queryengine-anatomy](./openharness-queryengine-anatomy.md) -- OH version
- [openharness-submit-message](./openharness-submit-message.md) -- OH entry
- [openharness-run-query-internals](./openharness-run-query-internals.md) -- OH core
- [comparison](./comparison.md) -- OC vs OH loop
- [lessons-and-pitfalls](./lessons-and-pitfalls.md) -- bài học

---

## Source pins

- `oc/docs/concepts/agent-loop.md` -- OC agentic loop
- `oh/src/openharness/engine/query_engine.py:21-235` -- QueryEngine
- `oh/src/openharness/engine/query.py:129-155` -- QueryContext, MaxTurnsExceeded
- `oh/src/openharness/engine/stream_events.py` -- StreamEvent types
