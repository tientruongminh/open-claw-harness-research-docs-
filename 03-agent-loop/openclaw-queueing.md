# OpenClaw -- Per-Session Queueing

> **TL;DR**
>
> Mỗi **session-key** (composite: agent + channel + peer) có **1 queue FIFO**. Loop chạy events tuần tự từ queue, không spawn parallel loop trên cùng session. Khác session = parallel OK. Giải pháp này tránh race condition history + đảm bảo tool side-effect ordering. Source: `oc/docs/concepts/session.md`, `oc/docs/concepts/agent-loop.md`.

---

## 1. Vấn đề cần giải

User gửi 3 message trong 2 giây:

```
t=0.0s: "Hãy đọc file A"
t=0.5s: "Sao chép sang file B"
t=1.0s: "Rồi delete file A"
```

Nếu spawn 3 loop song song:

- Loop 1 đọc A.
- Loop 2 copy A->B (nhưng A có thể đã bị Loop 3 delete).
- Loop 3 delete A.

-> Inconsistent state. User intent là sequence, nhưng parallel destroys ordering.

Solution: FIFO queue per session, 1 loop tại 1 thời điểm.

---

## 2. Session-key composite

```
session_key = agentId + "::" + channelId + "::" + accountId + "::" + peerId
```

- `agentId` -- agent đang trả lời.
- `channelId` -- channel inbound (telegram).
- `accountId` -- account trong channel (bot token).
- `peerId` -- chat id hoặc user id.

Hai message **cùng** session-key -> cùng queue. **Khác** session-key -> queue khác.

---

## 3. Queue lifecycle

```
session_key X: queue created khi inbound đầu tiên
  -> [event1, event2, event3]
  -> loop pop event1, process
  -> queue: [event2, event3]
  -> loop pop event2, process
  -> ...
  -> queue empty
  -> session idle (60min) -> session reset (compact)
  -> next inbound -> new queue?
```

OC handle 2 cách:

- **Persist queue**: queue tồn tại đến khi session destroyed. Đảm bảo events không bị lost khi process restart.
- **In-memory queue**: queue chỉ in RAM, lost on restart, channel retry.

Default: in-memory với JSONL persist transcript separately.

---

## 4. Inter-session parallelism

```
session_key A: queue [evA1, evA2]  -> Loop A (workspace A)
session_key B: queue [evB1]        -> Loop B (workspace B)
session_key C: queue [evC1, evC2]  -> Loop C (workspace C)
```

3 loop chạy **song song**, mỗi loop trong 1 worker. Concurrency limit:

- `agents.list[].maxConcurrentSessions` -- bao nhiêu session song song của 1 agent.
- Process-level Node thread pool.

---

## 5. Cross-session same agent

User dùng 1 agent từ Telegram + Slack đồng thời:

```
session A: telegram peer @user_abc
session B: slack peer U12345
```

Đây là **2 session khác nhau** (peer khác) -> 2 queue -> 2 loop song song. Mỗi loop có history riêng, transcript riêng.

Nhưng cùng **workspace** -> nếu cả 2 cùng edit file -> race condition tool level (file lock needed in tool).

---

## 6. Sub-agent / spawned task

Khi agent A spawn sub-agent B:

```
session A (parent)
  -> tool call: agent.spawn(B, task="...")
  -> sub-session B created with new session_key
  -> sub-loop B starts on its own queue
```

Sub-loop B chạy **song song** với loop A. A có thể tiếp tục turn khác trong khi B work.

Khi B done -> result được push lại vào session A via `send_message` hoặc `task_result` tool.

---

## 7. Cancel signal qua queue

User cancel:

```
1. Cancel signal vào Gateway
2. Gateway push CancelEvent vào HEAD of queue (priority)
3. Active loop: nhận signal, abort current step
4. Subsequent events trong queue: marked "stale" hoặc dropped per policy
```

Cancel **không clear queue tự động** -- user phải explicit clear nếu muốn discard events đang đợi.

---

## 8. Backpressure

Nếu queue ngày càng đầy (channel spam, user gửi 100 msg/s):

- `queueDepth` limit -- vượt -> reject new event, channel notify user "đang busy".
- Rate limit per peer/channel.
- Telegram channel có thể debounce ở client.

---

## 9. Stuck queue detection

Diagnostic timer:

```
stuckSessionWarnMs = 30000   # nếu loop pause > 30s -> warn log
stuckSessionAbortMs = 120000 # nếu pause > 120s -> abort loop, requeue
```

Warning giúp ops detect tool hang / model hang. Abort là failsafe khi sandbox không respect timeout.

---

## 10. Visual

```
                          +-----------+
                          | Gateway   |
                          +-----------+
                                |
              +-----------------+----------------+
              |                 |                |
        session_key A      session_key B   session_key C
              |                 |                |
           queue A           queue B          queue C
        [e1, e2, e3]       [e1]            [e1, e2]
              |                 |                |
           Loop A            Loop B           Loop C
        (workspace A)     (workspace B)   (workspace C)
              |                 |                |
           Persist          Persist          Persist
          transcripts/A    /B               /C
```

---

## 11. Sample concurrency scenarios

### Scenario 1: 2 user khác nhau dùng cùng bot

```
session telegram-userA (queue: 3 events) -> Loop 1 working
session telegram-userB (queue: 1 event)  -> Loop 2 working
```

-> Parallel OK, isolated workspaces.

### Scenario 2: 1 user gửi 5 message nhanh

```
session telegram-userA (queue: 5 events) -> Loop processes 1-by-1
```

-> Sequential, user nhận reply theo thứ tự.

### Scenario 3: User cancel giữa lượt 2

```
queue: [e3, e4, e5]  (e1, e2 done)
loop processing e3 -> mid model call
user click cancel
loop aborts e3 -> events e4, e5 still in queue
user choose: keep or clear queue
```

-> Tuỳ policy. Default: keep, continue.

---

## 12. Code skeleton (pseudo TS)

```typescript
class SessionQueue {
  private queue: IntakeEvent[] = [];
  private running = false;

  async enqueue(event: IntakeEvent) {
    this.queue.push(event);
    if (!this.running) {
      this.running = true;
      try {
        while (this.queue.length > 0) {
          const ev = this.queue.shift()!;
          await runEmbeddedPiAgent(ev);  // 1 loop run
        }
      } finally {
        this.running = false;
      }
    }
  }
}
```

Mỗi `SessionQueue` instance gắn với 1 session_key. Gateway maintain dict `{session_key -> SessionQueue}`.

---

## 13. Khi nào break ra (anti-pattern)

⚠️ **Bad**: Cho phép 2 loop trên cùng session vì "user chờ lâu":

```typescript
// BAD
if (queue.length > 3) {
  spawnParallelLoop(event);
}
```

Lý do bad:

- Race history (transcript ghi đè nhau).
- Tool side-effect order broken (delete trước copy).
- Hard to debug khi state lệch.

✅ **Good**: Backpressure (reject thừa) + notify user.

---

## Related

- [openclaw-agentic-loop](./openclaw-agentic-loop.md) -- loop overview
- [openclaw-session-lifecycle](../08-multi-agent-sessions/openclaw-session-lifecycle.md) -- session lifecycle
- [openclaw-timeouts](./openclaw-timeouts.md) -- stuck detection

---

## Source pins

- `oc/docs/concepts/session.md` -- session + queue
- `oc/docs/concepts/agent-loop.md` -- concurrency
- `oc/docs/concepts/queue.md` -- queue mechanics
- `oc/docs/concepts/queue-steering.md` -- backpressure
