# OpenClaw -- 4-Layer Timeout System

> **TL;DR**
>
> OpenClaw có **4 layer timeout** xếp chồng -- mỗi layer là failsafe cho layer dưới. Tool timeout (~30s) -> Turn timeout (~90s) -> Session timeout (~300s) -> Stuck abort (~120s). Pattern này đảm bảo loop không hang vô tận dù tool/model/sandbox mất kiểm soát. Source: `oc/docs/concepts/agent-loop.md`.

---

## 1. Vì sao cần nhiều layer

Một timeout duy nhất (e.g. 60s cho toàn loop) không đủ:

- Tool nhanh (file_read) khác tool chậm (web_fetch lớn).
- 1 turn có thể chạy 1 tool hoặc 5 tool.
- 1 lượt user có thể 1 turn hoặc 10 turn.
- Sandbox bị deadlock không respect timeout cấp app.

-> Cần các layer phân tầng, layer trên bắt được khi layer dưới fail.

---

## 2. Bốn layer

```
+------------------------------------------------+
|  Session timeout (300s default)                |  <-- toàn lượt user
|  +------------------------------------------+  |
|  |  Stuck warn (30s) / abort (120s)         |  |  <-- diagnostic
|  |  +------------------------------------+  |  |
|  |  |  Turn timeout (90s default)        |  |  |  <-- per model call
|  |  |  +------------------------------+  |  |  |
|  |  |  |  Tool timeout (per tool      |  |  |  |
|  |  |  |  config, e.g. 30s file)      |  |  |  |
|  |  |  +------------------------------+  |  |  |
|  |  +------------------------------------+  |  |
|  +------------------------------------------+  |
+------------------------------------------------+
```

---

## 3. Layer 1 -- Tool timeout

### Phạm vi

1 lần `tool.execute(args, ctx)` -- từ lúc bắt đầu đến khi return ToolResult.

### Default

| Tool group | Default timeout |
|------------|-----------------|
| `file_read`, `glob`, `grep` | 30s |
| `file_write`, `file_edit` | 30s |
| `bash` | 60s (configurable per tool spec) |
| `web_fetch`, `web_search` | 60s |
| `image_generation` | 120s |
| `agent` (sub-agent spawn) | 300s |

Configurable per tool registration:

```typescript
api.registerTool({
  name: "my_slow_tool",
  timeoutMs: 600_000,  // 10 phút
  ...
});
```

### Khi expired

- Kill tool subprocess (nếu sandbox).
- Capture stdout/stderr partial.
- Return ToolResult(is_error=true, output="timeout after 30s").
- Loop continue với next tool_call.

---

## 4. Layer 2 -- Turn timeout

### Phạm vi

1 lần gọi model + dispatch tools của turn đó -- bao gồm streaming time, tool exec time.

### Default

`agents.defaults.turnTimeoutSec = 90`

### Khi expired

- Close model stream connection (nếu đang stream).
- Wait active tools max 5s, sau đó kill.
- Emit `error(message="turn timeout", recoverable=true)`.
- Loop **stop** (không retry turn).

### Lưu ý

Turn timeout > sum(tool timeouts) cho nhiều tool / turn. Default 90s đủ cho 2-3 tool 30s.

---

## 5. Layer 3 -- Session timeout

### Phạm vi

Toàn lượt user -- từ user message đến `assistant_turn_complete` cuối.

### Default

`agents.defaults.timeoutSeconds = 300` (5 phút)

### Khi expired

- Hard abort current turn.
- Emit `error(message="session timeout", recoverable=false)`.
- Persist partial state.
- Loop **exit**, không retry.

### Lưu ý

Hiếm khi trigger -- usually turn timeout hoặc max_turns hit trước. Session timeout là failsafe cho "loop runaway" (model lặp tool vô tận, turn count chưa đụng max_turns nhưng đã quá lâu).

---

## 6. Layer 4 -- Stuck warn/abort

### Phạm vi

**Time since last event yielded**. Không phải timeout 1 step, mà timeout "no progress".

### Default

```
diagnostics.stuckSessionWarnMs = 30000   # 30s no event -> log warn
diagnostics.stuckSessionAbortMs = 120000 # 120s no event -> force kill loop
```

### Khi warn

- Log warning với session_id, last_event_time, current_step.
- Không abort.
- Ops có cơ hội inspect (attach debugger, check sandbox).

### Khi abort

- Kill loop's async context.
- Emit "stuck_aborted" event.
- Session marked unhealthy, no auto-retry.

### Use case

- Sandbox docker stuck (network hang).
- Model API stuck (no SSE event in 30s -- network drop).
- Tool subprocess deadlocked (mutex bug).

Stuck warn/abort cứu các trường hợp layer dưới respect timeout sai (e.g. tool timeout truyền vào sandbox không tôn trọng).

---

## 7. Diagram timing

```
t=0:    user send message
t=0.5:  loop start, turn 1 begin
t=2.5:  model call, streaming
t=10:   model yield tool_use(file_read)
t=10.1: tool start
t=10.5: tool done
t=10.6: tool_result append, turn 2 begin
t=12:   model yield "Đã đọc xong"
t=12.5: assistant_turn_complete, loop done

  Total time: 12.5s
  Vs:
  Tool timeout (per tool): 30s
  Turn timeout: 90s
  Session timeout: 300s
  Stuck warn: 30s no event
```

All layers slack -> nominal case.

---

## 8. Edge case: Cascade timeout

Scenario: web_fetch tool hang.

```
t=0:    tool start
t=60:   tool timeout -> kill, return is_error
        BUT: subprocess không die (zombie)
t=60.1: turn continue with tool_result(error="timeout")
t=70:   model yield "Thử lại với tool khác"
t=70.5: model yield tool_use(web_fetch) -- AGAIN
t=130:  tool timeout -- AGAIN
...
t=300:  session timeout -> hard exit
```

Session timeout là failsafe cuối cùng. Sub-process zombie cleanup là ops concern (cgroups, container cleanup).

---

## 9. Cancel preempt timeout

User cancel = explicit abort, không phụ thuộc timeout:

```
user click cancel
-> CancelEvent
-> loop receives, abort current step
-> cleanup, emit "cancelled" event
-> exit loop
```

Cancel time ~100-500ms (network + cleanup).

---

## 10. Timeout config layout

```yaml
agents:
  defaults:
    timeoutSeconds: 300         # session
    turnTimeoutSec: 90          # turn
    toolTimeoutMs: 30000        # tool default
  list:
    - id: slow-research-agent
      timeoutSeconds: 900       # override để cho web research lâu hơn
      toolTimeoutMs: 120000

diagnostics:
  stuckSessionWarnMs: 30000
  stuckSessionAbortMs: 120000
```

---

## 11. Anti-pattern: chỉ 1 timeout

⚠️ Code chỉ có 1 timeout cho toàn loop:

```typescript
// BAD
const result = await withTimeout(runLoop(...), 60000);
```

Lý do bad:

- Tool nhanh không cần đợi.
- Model chậm 1 lần fail toàn loop.
- Không có diagnostic warn before abort.

✅ Layered + warn first + abort last.

---

## 12. Observability

Mỗi timeout fire -> structured log:

```json
{
  "event": "timeout",
  "layer": "turn",
  "session": "ses-xyz",
  "turn": 3,
  "duration_ms": 90234,
  "step": "model_call",
  "model": "claude-3-5-sonnet"
}
```

Logs feed vào ops dashboard -> alert nếu rate timeout tăng.

---

## Related

- [openclaw-agentic-loop](./openclaw-agentic-loop.md) -- loop tổng
- [openclaw-queueing](./openclaw-queueing.md) -- session queue + stuck
- [openclaw-streaming-events](./openclaw-streaming-events.md) -- cancel event

---

## Source pins

- `oc/docs/concepts/agent-loop.md` -- 4 layer timeout
- `oc/docs/concepts/session.md` -- session timeout
- `oc/docs/concepts/retry.md` -- retry vs timeout
