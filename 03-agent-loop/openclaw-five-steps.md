# OpenClaw -- 5 Steps in Detail

> **TL;DR**
>
> 5 bước của agentic loop OC, mỗi bước có invariant + hook + edge case. Step 1 (Intake) chuẩn hoá IntakeEvent. Step 2 (Context) đảm bảo prompt cache boundary. Step 3 (Model) handle streaming + failover. Step 4 (Tool) gác permission + approval. Step 5 (Persist+Stream) yield events + ghi transcript. Source: `oc/docs/concepts/agent-loop.md`.

---

## Bước 1 -- Intake

### Mục đích

Nhận input từ channel/companion, chuẩn hoá thành `IntakeEvent`, route tới đúng agent.

### Input

- Message từ channel (text, attachment, sticker, voice, ...).
- Metadata: `channelId`, `accountId`, `peerId`, `timestamp`.
- Capability flags (channel này có cho phép typing indicator, edit, ...).

### Output

- `IntakeEvent` được push vào session queue.
- Session created nếu chưa tồn tại.

### Invariant

- 1 IntakeEvent = 1 user message logical (channel có thể gửi nhiều physical message để compose 1 logical).
- Validate length: nếu quá dài -> truncate hoặc reject + báo user.
- Validate sender: kiểm tra `dmScope` + `allowFrom`.

### Hook

- `on_message_received` -- plugin có thể block, mutate input, hoặc tag metadata.

### Edge case

| Tình huống | Hành vi |
|------------|---------|
| Channel gửi 2 message nhanh trong <1s | Optional debounce/merge tuỳ channel |
| Attachment > size limit | Reject + báo user |
| Message từ non-allow sender | Reject silently (security) |
| Channel disconnect giữa lúc gửi | Event lost, channel retry sau |

---

## Bước 2 -- Context Assembly

### Mục đích

Build messages + system prompt + tools schema cho 1 turn.

### Process

```
1. Lock session history snapshot
2. Build system prompt:
   a. Base (role + general rules)
   b. Project (workspace state)
   c. Dynamic (skills, time, task focus)
3. Sanitize history:
   a. Pair tool_use <-> tool_result
   b. Fix encoding (utf-8 validate)
   c. Truncate if over budget
4. Inject bootstrap files (AGENTS.md, SOUL.md, TOOLS.md, MEMORY.md)
5. Inject skills nếu match trigger
6. Build tools schema (allowed tools cho turn này)
```

### Invariant

- Prompt cache boundary: stable head bất biến trong session.
- Volatile data (current time, dynamic skills) chỉ ở tail.
- Bootstrap char budget (`bootstrapMaxChars`, `bootstrapTotalMaxChars`).
- Tools schema giữ thứ tự để cache hit.

### Hook

- `before_context_assembly` -- plugin có thể thêm/bớt skill, modify prompt section.

### Edge case

| Tình huống | Hành vi |
|------------|---------|
| Bootstrap quá budget | Truncate + warn |
| Tool schema thay đổi giữa turn | Bust cache (warn nếu detected) |
| MEMORY.md không tồn tại | Skip section |
| History có orphan tool_use | Sanitize remove |

---

## Bước 3 -- Model Call

### Mục đích

Gọi LLM provider với messages + tools, stream response back.

### Process

```
1. Select AuthProfile (rotation theo cooldowns)
2. Send request: messages + tools + model_params
3. Stream response:
   a. text_delta events
   b. tool_use_start + tool_use_input_delta events
   c. usage event (token tracker)
4. On error:
   a. Rate limit (429) -> cooldown profile, retry với profile khác
   b. Context length -> trigger auto-compact
   c. Auth fail -> permanently disable profile
   d. Network -> retry exponential backoff
5. Failover chain nếu primary fail repeatedly
```

### Invariant

- Stream events đều phải gắn `turn_id`.
- Token usage track per profile (cost attribution).
- Cancel signal: close stream gracefully.
- Failover **giữ context** -- không clear history khi switch model.

### Hook

- `before_model_call` -- plugin có thể modify messages, add system instruction.
- `after_model_call` -- post-process, log.

### Edge case

| Tình huống | Hành vi |
|------------|---------|
| All profile cooldown | Wait shortest cooldown |
| Provider down (5xx) | Fallback chain |
| Context length still big after compact | Hard fail, return error |
| Streaming stalls (no event 30s) | Stuck warn, possible abort |

---

## Bước 4 -- Tool Dispatch

### Mục đích

Cho mỗi `tool_use` block model trả, validate + permission + execute + capture result.

### Process per tool_call

```
1. Lookup tool by name in plugin registry
   - If not found -> tool_result(error="unknown_tool")
2. Validate args với tool schema (TypeBox)
   - If invalid -> tool_result(error="invalid_args")
3. Permission check:
   a. tools.allow / tools.deny (3 tier)
   b. If deny -> tool_result(error="denied")
4. before_tool_call hooks chain:
   a. Each hook return {block?, requireApproval?, mutate?}
   b. If any hook block -> tool_result(error="hook_blocked")
   c. If any hook set requireApproval -> step 5
5. Approval flow (if needed):
   a. Send approval request to user via channel/app
   b. Wait timeout (approvalTimeoutSec)
   c. If denied/timeout -> tool_result(error="not_approved")
6. Execute tool.execute(args, ctx):
   a. Apply sandbox (if mode != none)
   b. Tool timeout
   c. Capture stdout, stderr, structured output
7. after_tool_call hooks chain
8. Append tool_result block to history
9. Emit tool_execution_started + tool_execution_completed events
```

### Invariant

- 1 tool_use -> exactly 1 tool_result (pair invariant).
- Tool error -> still produce tool_result (with is_error=true), không throw.
- Sandbox scope enforced.
- Tool execution **atomic** -- không partial.

### Hook

- `before_tool_call` -- block, mutate args, requireApproval.
- `after_tool_call` -- post-process, log, learning.

### Edge case

| Tình huống | Hành vi |
|------------|---------|
| Tool crashes (uncaught) | Capture exception -> tool_result(error=...) |
| Tool runs > timeout | Kill subprocess -> tool_result(error="timeout") |
| Approval timeout | tool_result(error="approval_timeout") |
| Sandbox violation | tool_result(error="sandbox_denied") |
| Hook chain block | tool_result(error="hook_blocked") + log |

---

## Bước 5 -- Persist + Stream

### Mục đích

Yield events tới channel/app, append transcript, update memory.

### Process

```
1. Yield events from loop into event bus:
   - text_delta
   - tool_use_start, tool_use_input_delta
   - tool_execution_started, tool_execution_completed
   - assistant_turn_complete
   - usage
2. Channel plugins subscribe -> format + send to channel
3. Companion app subscribe -> render live
4. After assistant_turn_complete:
   a. Append assistant message to history
   b. JSONL append transcript file
   c. Update cost tracker
   d. Run after_session_end if session ending
5. If has more tool_use -> back to step 3 (next turn)
6. If no tool_use -> emit "done" event, exit loop
```

### Invariant

- Events ordered (turn_id, event_id).
- JSONL append atomic (fsync after each).
- Channel send fail -> log + retry queue (don't break loop).
- Compact check: nếu token > threshold sau turn -> trigger compaction trước next user input.

### Hook

- `before_message_send` -- modify outbound message per channel.
- `after_session_end` -- cleanup.

### Edge case

| Tình huống | Hành vi |
|------------|---------|
| Channel disconnect giữa stream | Buffer, retry, eventually drop |
| Transcript disk full | Log error, in-memory only |
| Multi-channel: 1 channel error | Continue other channels |
| Compaction fail | Warn user, continue with truncated context |

---

## Quy tắc liên-bước

### Invariant 1: 1 turn = 1 model call

Không gọi model 2 lần trong 1 turn. Nếu cần retry -> trong layer model (step 3), không lặp lại step 3 từ step 4.

### Invariant 2: Tool result append immediately

Tool xong -> tool_result append vào history ngay trước khi next turn bắt đầu. Không buffer multiple tool_result.

### Invariant 3: History append-only trong loop

Loop **chỉ append** vào history, không edit history existing. Edit/compact xảy ra **giữa các lượt user**, không giữa các turn của cùng lượt.

### Invariant 4: Hook decision idempotent

Hook return giống nhau nếu input giống nhau. Không side effect bên trong hook (trừ logging).

---

## Sample trace 1 lượt 3 turn

```
[t=0]   User: "Đọc requirements.txt và cài"

Step 1: IntakeEvent created, queue push
Step 2: Build prompt v1 (history empty -> only system + bootstrap)
Step 3: Model call -> tool_use(file_read, path=requirements.txt)
Step 4: Permission OK, execute file_read -> output "fastapi\nuvicorn"
Step 5: Yield events. Append tool_result. Turn 1 done.

[t=1.2s] Loop tiếp turn 2

Step 2: Build prompt v2 (now has user + assistant turn 1 + tool_result)
Step 3: Model call -> tool_use(bash, cmd="pip install -r requirements.txt")
Step 4: Permission CHECK -> approval required (bash mutating)
        User approves -> execute bash
        Output: "Successfully installed fastapi-... uvicorn-..."
Step 5: Yield events. Append tool_result. Turn 2 done.

[t=8.5s] Loop tiếp turn 3

Step 2: Build prompt v3
Step 3: Model call -> "Đã cài fastapi và uvicorn xong."
Step 4: No tool_use -> skip
Step 5: Yield text_delta + assistant_turn_complete. Append message. 
        Exit loop (no tool_use).

[t=9.0s] Lượt user xong. Loop pop next event.
```

---

## Related

- [concept-the-loop](./concept-the-loop.md) -- khái niệm chung
- [openclaw-agentic-loop](./openclaw-agentic-loop.md) -- overview OC
- [openclaw-queueing](./openclaw-queueing.md) -- per-session queue
- [openclaw-streaming-events](./openclaw-streaming-events.md) -- event types
- [openclaw-timeouts](./openclaw-timeouts.md) -- 4 layer timeout

---

## Source pins

- `oc/docs/concepts/agent-loop.md` -- 5 bước definition
- `oc/docs/plugins/hooks.md` -- hook events
- `oc/docs/concepts/agent.md` -- agent runtime context
- `oc/docs/concepts/architecture.md` -- channel + event bus
