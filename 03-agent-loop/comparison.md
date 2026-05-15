# Comparison -- Agent Loop OC vs OH

> **TL;DR**
>
> 2 hệ cùng làm loop "intake -> context -> model -> tool -> persist + stream", nhưng OC tập trung **concurrency + multi-channel + production-grade** (per-session queue, 4-layer timeout, event bus fan-out, streaming WS), OH tập trung **đơn giản + testable** (async function, AsyncIterator, in-process state). Note này tổng kết 10 trục đối chiếu + 5 bài học rút ra.

---

## 1. Bảng 10 trục đối chiếu

| Trục | OpenClaw | OpenHarness |
|------|----------|-------------|
| **Loop owner** | Gateway daemon (1 process N agent loops) | QueryEngine instance (1 process 1 engine) |
| **Entry function** | `runEmbeddedPiAgent(intakeEvent)` | `QueryEngine.submit_message(prompt)` |
| **Core function** | (per agent runtime) | `run_query(context, messages)` |
| **Return type** | Subscribe event bus | `AsyncIterator[StreamEvent]` |
| **Concurrency** | Per-session queue, parallel across sessions | Single-threaded asyncio (1 engine = 1 loop) |
| **Max turns** | `agents.defaults.maxTurns = 20` | QueryEngine=8, QueryContext=200 |
| **Timeout** | 4 layer (tool / turn / session / stuck abort) | Per-tool + overall, no separate stuck |
| **Streaming** | Event bus + WS to subscribers (channel, app) | AsyncIterator yields events |
| **Cancel** | CancelEvent into event bus -> loop abort | Python `CancelledError` propagation |
| **State** | Per agent (workspace + transcript JSONL) | In-process `_messages` + JSONL save (caller) |

---

## 2. Five steps mapping

| Step | OpenClaw | OpenHarness |
|------|----------|-------------|
| **1. Intake** | Channel -> IntakeEvent -> Router | `submit_message(prompt)` normalize ConversationMessage |
| **2. Context Assembly** | 3-layer prompt builder + sanitize + skills inject | `sanitize_conversation_messages` + system prompt assembled at init (reused) |
| **3. Model Call** | AuthProfile select + stream + failover | `api_client.stream_messages(...)` + retry on prompt-too-long |
| **4. Tool Dispatch** | permission + before_tool_call hooks + execute + after_tool_call | `_execute_tool_call`: permission_checker + PRE_TOOL_USE hook + execute + POST_TOOL_USE |
| **5. Persist + Stream** | Event bus fan-out + JSONL transcript append | Yield StreamEvent + save `_messages` (caller persist) |

---

## 3. Khác biệt then chốt

### 3.1 Concurrency model

**OpenClaw**:

- N session = N loop song song.
- Mỗi session có queue FIFO.
- Thread-safe across session (workspace isolation).

**OpenHarness**:

- 1 engine = 1 loop tại 1 thời điểm.
- Re-entrant không safe.
- Caller phải tạo nhiều engine instance nếu cần multi-user.

**Hệ quả**:

- OC scale lên 100s session trong 1 process.
- OH scale = nhân process (mỗi user 1 process Python).

---

### 3.2 Stream protocol

**OpenClaw**:

```typescript
// Subscriber pattern
const unsub = api.subscribeEmbeddedPiSession(sessionId, (event) => {
  // event: StreamEnvelope với type, payload, turnId
});
```

Fan-out: 1 loop -> N subscribers (channel plugins, companion apps, logger plugin).

**OpenHarness**:

```python
# AsyncIterator pattern
async for event in engine.submit_message(prompt):
    # event: StreamEvent dataclass
    ...
```

1-1: 1 loop -> 1 caller. Fan-out cần caller layer broadcast.

**Hệ quả**:

- OC fan-out built-in (channel + app subscribe cùng lúc).
- OH cần wrapper nếu cần fan-out.

---

### 3.3 Timeout model

**OpenClaw**: 4 layer xếp chồng.

```
Tool timeout (30s) -> Turn timeout (90s) -> Session timeout (300s) -> Stuck abort (120s)
```

**OpenHarness**: per-tool timeout + caller's `asyncio.wait_for(...)` cho overall.

```python
await asyncio.wait_for(
    engine.submit_message(prompt).__anext__(), timeout=300
)
```

**Hệ quả**:

- OC failsafe layered.
- OH simpler nhưng dễ thiếu lớp ngoài (chỉ tool timeout không đủ cho stuck loop).

---

### 3.4 Reactive compaction

**OpenClaw**: trigger qua `maxActiveTranscriptBytes` byte guard hoặc explicit token threshold. Compaction là step rõ ràng giữa lượt user.

**OpenHarness**: trigger 2 đường:

1. **Proactive**: `auto_compact_threshold_tokens` -> sau turn nếu vượt.
2. **Reactive**: 15 error pattern match -> compact giữa turn rồi retry.

**Hệ quả**:

- OH self-heal khi prompt overflow.
- OC chủ động hơn, ít fail giữa lượt.

---

### 3.5 Task focus state

**OpenClaw**: prompt-driven. System prompt có section "Task focus" được model viết và đọc.

**OpenHarness**: `task_focus_state` dict trong `tool_metadata`, **harness update tự động** qua `_remember_*` helpers theo tool side-effects. Inject vào prompt section.

**Hệ quả**:

- OH state structured -> dễ inject reliably.
- OC dựa vào model self-tracking -> linh hoạt hơn nhưng dễ drift.

---

### 3.6 Hook surface

| Hook | OpenClaw | OpenHarness |
|------|----------|-------------|
| User message | `on_message_received` | `USER_PROMPT_SUBMIT` |
| Before model | `before_model_call` | `PRE_MODEL_CALL` |
| After model | `after_model_call` | `POST_MODEL_CALL` |
| Before tool | `before_tool_call` (có thể block/approval/mutate) | `PRE_TOOL_USE` |
| After tool | `after_tool_call` | `POST_TOOL_USE` |
| Before send | `before_message_send` | `ON_AGENT_OUTPUT` (rough equiv) |
| Session end | `after_session_end` | — (no equivalent) |

OC có hook **per-event richer** với decision semantics (block/allow/mutate/requireApproval). OH hook nhẹ hơn, chủ yếu observation.

---

## 4. Tương đồng

1. **Loop ownership** -- 1 process / 1 session = 1 loop. Cả 2 đều giữ invariant.
2. **Stream event level** (không raw token).
3. **Tool result append-only** trong loop (history immutable trong turn).
4. **`tool_use`/`tool_result` pair invariant** -- sanitize trước call.
5. **System prompt cache-friendly** -- stable head + volatile tail.
6. **Permission outside tool** -- gác trước khi execute.
7. **Hook không decide ngầm** -- explicit decision.

Xem [shared-principles](../02-overview/shared-principles.md) chi tiết.

---

## 5. Mental model so sánh

```
OPENCLAW                             OPENHARNESS
==========                           ===========

Channel inbound                      User input (stdin/TUI)
    |                                    |
    v                                    v
Gateway router                       QueryEngine.submit_message
    |                                    |
    v                                    v
Per-session queue                    (sequential, no queue)
    |                                    |
    v                                    v
runEmbeddedPiAgent                   build QueryContext
    |                                    |
    v                                    v
Agent loop (5 steps)  --hook-->      run_query (5 steps)
    |        |                           |
    v        v                           v
Event bus  Transcript                Yield StreamEvent
    |        |                           |
    v        v                           v
N subscribers                        1 caller (caller fan-out)
(channels, apps, logger)
```

---

## 6. Bài học rút ra

### Bài học 1: Loop ownership là invariant cốt lõi

Cả 2 đều "1 process / 1 session / 1 loop". Khi vay design, **giữ invariant này** dù stack/form factor khác. Distributed loop = race condition.

### Bài học 2: Tách entry function khỏi core function

- OC: `runEmbeddedPiAgent` (entry from event bus) + agent runtime function (core).
- OH: `submit_message` (entry from caller) + `run_query` (core).

Tách 2 lớp = entry handle plumbing (sanitize, hook, build context), core thuần loop. Dễ test core.

### Bài học 3: Streaming event level hơn raw token

Channel adapter, UI, audit log đều cần event semantic. Stream raw token = mọi consumer phải parse lại.

### Bài học 4: Reactive compaction là failsafe value

OH `_is_prompt_too_long_error` với 15 patterns -- không lock-in provider. Khi prompt overflow, recover giữa lượt thay vì hard fail.

Đây là pattern đáng vay cho production harness.

### Bài học 5: task_focus_state structured > model self-tracking

OH approach (harness update state qua tool side-effects) -> reliable.

OC approach (model tự ghi vào prompt) -> linh hoạt nhưng drift theo lượt dài.

Hybrid (OC + add structured state) là sweet spot.

---

## 7. Khi nào vay cái nào

| Bạn cần | Vay OC | Vay OH |
|---------|--------|--------|
| Concurrency multi-session 1 process | ✅ | |
| Event bus fan-out | ✅ | |
| 4-layer timeout | ✅ | |
| Reactive compaction (15 patterns) | | ✅ |
| Structured task_focus_state | | ✅ |
| AsyncIterator simple API | | ✅ |
| Hook semantic richer | ✅ | |
| MCP first-class | | ✅ |

---

## Related

- [concept-the-loop](./concept-the-loop.md) -- khái niệm chung
- [openclaw-agentic-loop](./openclaw-agentic-loop.md) -- OC overview
- [openharness-queryengine-anatomy](./openharness-queryengine-anatomy.md) -- OH overview
- [lessons-and-pitfalls](./lessons-and-pitfalls.md) -- bài học loop chung
- [shared-principles](../02-overview/shared-principles.md) -- principle chung 2 hệ

---

## Source pins

- `oc/docs/concepts/agent-loop.md` -- OC loop
- `oh/src/openharness/engine/query_engine.py` -- OH QueryEngine
- `oh/src/openharness/engine/query.py` -- OH run_query
- `oc/docs/plugins/hooks.md` -- OC hook surface
- `oh/src/openharness/hooks/events.py` -- OH HookEvent
