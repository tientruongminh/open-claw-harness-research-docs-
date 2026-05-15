# OpenClaw -- Agentic Loop (Overview)

> **TL;DR**
>
> OpenClaw gọi loop là "**agentic loop**" -- vòng đời 1 lượt trả lời, gồm 5 bước (intake / context / model / tool / persist+stream). Mỗi agent có loop riêng chạy trong Gateway daemon. Loop có **8 hook surface points** + **4 layer timeout** + **per-session queue** đảm bảo concurrency safe. Source: `oc/docs/concepts/agent-loop.md`.

---

## 1. Định nghĩa OC

> "An agentic loop is the full real run of an agent: intake -> context assembly -> model inference -> tool execution -> streaming replies -> persistence."

OC cố ý chọn **"agentic loop"** thay vì "chat loop" hay "tool loop" -- nhấn mạnh tính agent (autonomous, multi-step, có quyết định).

---

## 2. Entry point

```
Channel inbound -> IntakeEvent -> Router -> Agent loop queue
                                              |
                                              v
                                        runEmbeddedPiAgent(...)
                                              |
                                              v
                                        agentic loop starts
```

`runEmbeddedPiAgent` là function nội bộ Gateway nhận `IntakeEvent`, lookup agent runtime, push vào session queue.

---

## 3. 5 bước (xem chi tiết [openclaw-five-steps](./openclaw-five-steps.md))

```
1. agent RPC          (validate params, route)
2. context assembly    (prompt + memory + skills + dynamic)
3. model inference     (provider call, streaming)
4. tool execution      (permission, hook, dispatch)
5. streaming replies   (event fan-out) + persistence (transcript)
```

---

## 4. Concurrency model

Mỗi **session-key** (composite: agent + channel + peer) có **queue** riêng. Loop nhận events FIFO từ queue:

```
session_key -> queue -> loop -> done -> pop next event
```

Nếu user gửi 5 message nhanh -> 5 events vào queue, loop xử lý tuần tự. KHÔNG spawn 5 loop song song.

Trên cùng agent, nhiều session khác nhau có thể chạy song song (mỗi session 1 loop).

Xem [openclaw-queueing](./openclaw-queueing.md).

---

## 5. Hook surface (8 điểm)

| Hook | Khi nào |
|------|---------|
| `on_message_received` | Inbound message vừa nhận |
| `before_context_assembly` | Trước khi build prompt |
| `before_model_call` | Trước khi gọi LLM |
| `after_model_call` | Sau khi model trả |
| `before_tool_call` | Trước mỗi tool call (có thể block / requireApproval) |
| `after_tool_call` | Sau mỗi tool xong |
| `before_message_send` | Trước khi gửi reply ra channel |
| `after_session_end` | Khi session kết thúc |

Plugin đăng ký hook qua `api.registerHook(event, fn)`. Mỗi hook fn nhận `(event, ctx)` và return `{block?, requireApproval?, mutate?, ...}`.

Xem [openclaw-plugin-hooks-catalog](../10-governance-hooks/openclaw-plugin-hooks-catalog.md).

---

## 6. Timeout layers (4 layer)

```
1. Tool exec timeout  -- 30s (file/shell) / 60s (web) / configurable per tool
2. Turn timeout       -- 90s (1 model call)
3. Session timeout    -- 300s (toàn lượt user)
4. Stuck abort        -- 120s no event -> force kill
```

Mỗi layer là failsafe layer dưới. Xem [openclaw-timeouts](./openclaw-timeouts.md).

---

## 7. Streaming events ra channel

Loop **không gửi text trực tiếp** -- nó yield event vào Gateway event bus. Channel plugin subscribe events:

```
loop -> event bus -> [telegram channel] -> Telegram API
                  -> [slack channel] -> Slack API
                  -> [companion app via WS] -> mac/iOS render
```

Cùng 1 lượt trả lời được render khác nhau tuỳ channel (Telegram MarkdownV2 vs Slack Block Kit vs raw text TUI).

Xem [openclaw-streaming-events](./openclaw-streaming-events.md).

---

## 8. Persistence

Sau mỗi turn:

- Append vào transcript JSONL: `agentDir/transcripts/<session-id>.jsonl`.
- Update memory file nếu có (qua tool `memory_save`, không tự động).
- Update cost tracker.
- Hook `after_session_end` (nếu session end).

Khi process restart -> Gateway load transcript JSONL từ disk, rehydrate session state.

---

## 9. Auto-compaction trong loop

Khi context window đầy (token > threshold hoặc byte > `maxActiveTranscriptBytes`):

1. Loop pause.
2. **Memory flush** (silent): model viết note quan trọng vào MEMORY.md trước khi compact (tránh quên).
3. **Compaction**: tóm tắt history cũ thành 1 message.
4. **Successor transcript**: tạo file JSONL mới, file cũ giữ làm archive.
5. Loop tiếp tục.

Chi tiết: [openclaw-compaction-rules](../05-context-memory/openclaw-compaction-rules.md), [openclaw-memory-flush](../05-context-memory/openclaw-memory-flush.md).

---

## 10. Subscriber pattern

`subscribeEmbeddedPiSession(sessionId, callback)` -- API cho companion app / plugin nghe events live:

```typescript
const unsubscribe = subscribeEmbeddedPiSession("session-xyz", (event) => {
  // event: text_delta, tool_use_start, ...
});
```

Hỗ trợ replay: subscriber join sau khi loop bắt đầu vẫn nhận đủ event từ start.

---

## 11. Cancel & abort

User cancel (button trên app, channel-specific signal):

```
1. Cancel signal vào Gateway
2. Gateway send abort to active loop
3. Loop: 
   a. If in tool execute -> kill tool subprocess (sandbox dependent)
   b. If in model call -> close stream
   c. Cleanup partial state
   d. Yield "aborted" event
   e. Persist partial transcript
```

Xem [openclaw-timeouts](./openclaw-timeouts.md).

---

## 12. Mental model tổng

```
                +--------------------+
   Channel ---> | Gateway daemon     |
   inbound      |                    |
                | per-session queue  |
                |   +--+--+--+       |
                |   |  |  |  |       |  (FIFO)
                |   +--+--+--+       |
                |       |            |
                |       v            |
                | runEmbeddedPiAgent |
                |       |            |
                |       v            |
                |  agentic loop      |
                |  (5 steps, hooks)  |
                |       |            |
                |       v            |
                |  event bus         |
                |  (fan-out)         |
                +--------------------+
                        |
                        v
              Channel plugins, Companion apps
```

---

## Related

- [concept-the-loop](./concept-the-loop.md) -- khái niệm loop chung
- [openclaw-five-steps](./openclaw-five-steps.md) -- 5 bước chi tiết
- [openclaw-queueing](./openclaw-queueing.md) -- per-session queue
- [openclaw-streaming-events](./openclaw-streaming-events.md) -- event bus
- [openclaw-timeouts](./openclaw-timeouts.md) -- 4 layer timeout

---

## Source pins

- `oc/docs/concepts/agent-loop.md` -- agentic loop definition
- `oc/docs/concepts/session.md` -- session queue
- `oc/docs/concepts/agent.md` -- agent runtime
- `oc/docs/plugins/hooks.md` -- 8 hook events
