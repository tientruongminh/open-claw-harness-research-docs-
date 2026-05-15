# OpenClaw -- Streaming Events

> **TL;DR**
>
> OpenClaw stream output **event level** qua **WebSocket event bus** -- không stream raw token. Mỗi event có envelope `{type, payload, sessionId, turnId, eventId}`. Channel plugin và companion app subscribe events tương ứng. Pattern cho phép cùng 1 lượt trả lời render khác nhau trên Telegram, Slack, mac app cùng lúc. Source: `oc/docs/concepts/streaming.md`, `oc/docs/concepts/agent-loop.md`.

---

## 1. Tại sao event level

Raw token stream:

- Channel adapter không biết khi nào model bắt đầu/kết thúc tool.
- Không biết khi nào turn xong.
- Không có cost/usage info inline.
- Khó cancel mid-stream.

Event level:

```
text_delta(chunk="Hello ")
text_delta(chunk="world")
tool_use_start(name="file_read")
tool_use_input_delta(args_partial={"path":"req"})
tool_use_input_delta(args_partial={"path":"requirements.txt"})
tool_execution_started(name="file_read", args={...})
tool_execution_completed(name="file_read", output="...", is_error=false)
text_delta(chunk="Đã đọc xong")
assistant_turn_complete(message={...}, usage={tokens: 1234})
```

Mỗi event có ý nghĩa rõ -> downstream consumer biết cách render.

---

## 2. Event types

| Event | Payload | Khi nào |
|-------|---------|---------|
| `text_delta` | `text: string` | Model emit chunk text |
| `tool_use_start` | `name: string, id: string` | Model bắt đầu emit tool_use block |
| `tool_use_input_delta` | `args_partial: object` | Args đang streaming |
| `tool_execution_started` | `name: string, args: object, id: string` | Harness sắp execute tool |
| `tool_execution_completed` | `name: string, output: string, is_error: bool, metadata?: object` | Tool xong |
| `assistant_turn_complete` | `message: ConversationMessage, usage: UsageSnapshot` | 1 turn của loop xong |
| `usage_update` | `usage: UsageSnapshot` | Token tracker delta |
| `error` | `message: string, recoverable: bool` | Lỗi softfail |
| `compact_progress` | `phase, trigger, message?, attempt?` | Compaction in progress |
| `status` | `message: string` | Generic status (e.g. "rotating auth profile") |
| `agent_started` | `agentId, sessionId` | Loop start |
| `agent_done` | `sessionId, reason` | Loop exit |
| `cancelled` | `reason` | User cancel |

---

## 3. Event envelope

Mọi event wrap trong envelope:

```typescript
interface StreamEnvelope {
  type: string;          // event name
  payload: any;          // event-specific
  sessionId: string;     // routing
  turnId: string;        // turn-level ordering
  eventId: string;       // monotonic per turn
  timestamp: number;     // unix ms
}
```

Envelope cho phép:

- **Replay**: subscriber join sau khi loop start -> nhận events từ start theo `eventId`.
- **Filter**: subscriber chỉ quan tâm 1 session -> filter `sessionId`.
- **Ordering**: `turnId` + `eventId` guarantee causal order.

---

## 4. Event bus architecture

```
       Loop (1 active per session)
            |
            v
       +---------+
       | Event   |
       |  Bus    |  (in-process pub-sub)
       +---------+
       /    |    \
      v     v     v
  Channel  Companion  Plugin
  plugin   app via WS subscriber
  (e.g.    (via WS)   (e.g. logger,
  Telegram)            analytics)
```

Bus là **in-process pub-sub** trong Gateway daemon. Subscribers register theo session/event-type pattern.

---

## 5. Channel plugin transform

Mỗi channel transform event thành format channel:

### Telegram (long-form)

```
text_delta -> accumulate in buffer
tool_use_start -> show "🔧 Đang dùng file_read..."
tool_execution_completed -> remove tool indicator
assistant_turn_complete -> send final message với MarkdownV2 formatted
```

### Slack (Block Kit)

```
text_delta -> accumulate
tool_use_start -> post "Using tool..." message (or context block)
assistant_turn_complete -> send chat.postMessage với blocks
```

### Discord

```
text_delta -> accumulate (edit message every 1.5s due to rate limit)
tool_use_start -> "..."
assistant_turn_complete -> finalize
```

### mac/iOS app (raw)

```
Mọi event -> render real-time
Tool indicator -> animated icon
Cost -> show inline
```

Channel có **policy** riêng (Telegram rate limit 1 msg/s/chat, Slack rich Block Kit, Discord embed) -- transform layer ẩn các policy này khỏi loop.

---

## 6. Subscribe API

```typescript
const unsub = api.subscribeEmbeddedPiSession("session-xyz", (event) => {
  // event là StreamEnvelope
  if (event.type === "text_delta") {
    appendToUI(event.payload.text);
  }
});

// Cancel subscribe
unsub();
```

Plugin có thể subscribe để:

- Log events vào DB phân tích.
- Send notification khi tool cụ thể được dùng.
- Inject analytics.
- Mirror events sang channel khác.

---

## 7. Replay & catch-up

Khi subscriber join sau khi loop start:

```typescript
const unsub = api.subscribeEmbeddedPiSession("session-xyz", handler, {
  fromEventId: "0"  // replay từ đầu turn
});
```

Bus buffer events trong active turn -> subscriber catch-up. Sau khi turn done, buffer flush.

Persistent replay (load JSONL transcript -> stream events) là feature riêng cho audit/debug.

---

## 8. Error event vs throw

| | Khi nào |
|--|---------|
| `error` event | Soft error: tool fail, model retry, channel send fail. Loop continue. |
| Throw exception | Hard error: invariant violation, security breach. Loop abort. |

Hard error rarely. Soft error common (tool returns is_error=true, channel temporarily down).

---

## 9. Cancel mid-stream

```
1. User click cancel (UI/companion)
2. Cancel signal -> Gateway -> Event bus -> CancelEvent
3. Active loop nhận CancelEvent:
   a. Close model stream connection
   b. Kill tool subprocess if running
   c. Emit "cancelled" event
   d. Persist partial state (tool_use không có tool_result -> sanitize next turn)
4. Subscribers nhận "cancelled" -> cleanup UI
```

---

## 10. Performance: backpressure

Subscribers slow -> event bus có 2 strategy:

- **Drop**: old events drop, latest still flow (UI render gì cũng được, tránh memory blowup).
- **Block**: chờ subscriber consume (correctness > responsiveness).

Default channel plugin: drop với cap buffer = 100 events. Logger plugin: block (cần đủ events để audit).

---

## 11. Mental model

```
+--------+      +----+      +--------+
|  Loop  |----->|Bus |<-----| Sub-1  | (Channel TG)
+--------+      +----+      +--------+
                  |
                  +<-------- Sub-2 (Companion app)
                  |
                  +<-------- Sub-3 (Logger plugin)
```

Loop **chỉ publish**, không biết ai subscribe. Subscribers **chỉ consume**, không biết ai publish. Tách lớp -> dễ test, dễ thêm subscriber.

---

## Related

- [openclaw-agentic-loop](./openclaw-agentic-loop.md) -- loop tổng
- [openclaw-five-steps](./openclaw-five-steps.md) -- 5 bước
- [channel-plugins](../09-gateway-channels/channel-plugins.md) -- channel adapter

---

## Source pins

- `oc/docs/concepts/streaming.md` -- streaming events
- `oc/docs/concepts/agent-loop.md` -- event publish
- `oc/docs/concepts/architecture.md` -- event bus
- `oc/docs/concepts/messages.md` -- message format
