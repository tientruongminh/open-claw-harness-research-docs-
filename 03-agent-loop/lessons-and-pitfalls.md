# Lessons & Pitfalls -- Agent Loop

> **TL;DR**
>
> 10 bài học + 7 pitfall từ thiết kế loop của OpenClaw và OpenHarness. Bài học = pattern đáng vay. Pitfall = anti-pattern phải tránh. Khi xây loop của bạn, đọc note này trước cuối; cuối khi review code, đọc lại để self-audit.

---

## A. Bài học (10)

### Bài học 1: Loop ownership = 1 process / 1 session / 1 loop

**Pattern**: Mỗi conversation chỉ 1 loop chạy tại 1 thời điểm. Khác session = parallel OK.

**Vi phạm**: Spawn 2 loop trên cùng session khi user gửi nhanh.

**Lý do**: Race condition history, tool side-effect ordering, hook chain consistency.

✅ Áp dụng: Queue per session-key. FIFO.

---

### Bài học 2: Tách entry function khỏi core function

**Pattern**:

- Entry function: handle plumbing (normalize input, sanitize, build context, hook).
- Core function: thuần loop (model call, tool dispatch, yield events).

**Vi phạm**: Entry function dài 500 dòng có cả plumbing + core. Khó test core riêng.

**Lý do**: Separation of concerns. Test core với mocked plumbing.

✅ Áp dụng: OC = `runEmbeddedPiAgent` + agent runtime fn. OH = `submit_message` + `run_query`.

---

### Bài học 3: Sanitize history trước mỗi turn

**Pattern**: Trước khi call model, scan history xoá orphan `tool_use` không có `tool_result` kèm.

**Vi phạm**: Trust history blindly -> `BadRequestError: No tool output found for tool_use_id ...`.

**Lý do**: Lần trước loop bị cancel/crash mid-tool, để lại orphan. Lần này call sẽ fail.

✅ Áp dụng: OH `sanitize_conversation_messages`. OC `_sanitize_tool_pairs`.

---

### Bài học 4: Stream event level

**Pattern**: Yield events có meaning (`text_delta`, `tool_use_start`, `tool_execution_completed`, `usage`).

**Vi phạm**: Yield raw token, downstream phải tự parse.

**Lý do**: Channel adapter, UI, audit log đều cần semantic.

✅ Áp dụng: OC event bus + envelope. OH `StreamEvent` dataclass enum.

---

### Bài học 5: Reactive compaction là failsafe

**Pattern**: Detect provider error "prompt too long" qua **pattern list** (không depend specific error class), trigger compaction inline rồi retry turn.

**Vi phạm**: Lock-in 1 provider's error format. Khi provider change format -> fail.

**Lý do**: 15 phrase variation across providers (Anthropic, OpenAI, Azure, Bedrock, vLLM, ...).

✅ Áp dụng: OH `_is_prompt_too_long_error` 15 patterns.

---

### Bài học 6: Pair `tool_use` <-> `tool_result` không tách rời

**Pattern**: Trong loop, sau khi model emit `tool_use`, **luôn** append `tool_result` (kể cả error). Compaction phải giữ pair.

**Vi phạm**: Compaction "trim đầu" naively, để lại tool_use không có tool_result. Hoặc loop crash giữa tool exec, không append tool_result.

**Lý do**: API requires strict pairing. Orphan = `BadRequestError`.

✅ Áp dụng: Sanitize trước call (bài học 3) + compact với pair preservation.

---

### Bài học 7: Permission gác trước, không inside tool

**Pattern**: PermissionChecker là 1 lớp riêng chạy **trước** `tool.execute(...)`.

**Vi phạm**: Tool body chứa `if not is_admin(): raise PermissionError`.

**Lý do**: Audit log tập trung. Plugin policy không cần fork tool. Test policy độc lập.

✅ Áp dụng: OH `permission_checker.check(tool, args)`. OC `tools.allow/deny` + `before_tool_call` hook.

---

### Bài học 8: 4-layer timeout (OC pattern)

**Pattern**: Tool / Turn / Session / Stuck abort. Mỗi layer failsafe cho layer dưới.

**Vi phạm**: Chỉ 1 timeout cho toàn loop. Tool fast không cần đợi. Tool stuck không bắt được.

**Lý do**: Sandbox/network/model có thể fail sai cách. Layered = robust.

✅ Áp dụng: OC `agents.defaults.{toolTimeout,turnTimeout,sessionTimeout}` + `diagnostics.stuckSessionAbortMs`.

---

### Bài học 9: max_turns conservative cho dev, override cho prod

**Pattern**: Default cap thấp (OH=8) cho dev mode để debug bug loop. Production set explicit cao hơn.

**Vi phạm**: Default `None` (unlimited) -> production runaway = burn money.

**Lý do**: Bug loop dễ unnoticed nếu cap cao. Cap thấp = fail fast.

✅ Áp dụng: OH default `max_turns=8`. Caller explicit `set_max_turns(50)` production.

---

### Bài học 10: Task focus state structured

**Pattern**: Track 5 mảng state (goal, recent_goals, active_artifacts, verified_state, next_step) trong harness, không phụ thuộc model self-track.

**Vi phạm**: Trust model nhớ tất cả qua prompt. Lượt dài -> drift.

**Lý do**: Compaction tóm tắt history -> state mất. Structured state survives compaction.

✅ Áp dụng: OH `task_focus_state` dict trong tool_metadata.

---

## B. Pitfalls (7)

### Pitfall 1: Loop nhúng vào tool

⚠️ **Bad**: Tool gọi model lại bên trong execute.

```python
class WeirdTool(BaseTool):
    async def execute(self, args, ctx):
        result = await ctx.api_client.stream(messages=[...])  # nested model call
        return ToolResult(output=result)
```

**Vì sao tệ**:

- Loop ownership broken (nested loop).
- Permission không bao quát.
- Cost tracker không thấy.
- Hook không trigger.

**Fix**: Tool chỉ làm 1 việc xác định. Cần multi-step thinking -> spawn sub-agent qua `agent` tool.

Xem [ap-01-manager-of-managers](../13-anti-patterns/ap-01-manager-of-managers.md).

---

### Pitfall 2: Trim history theo "N last messages"

⚠️ **Bad**:

```python
messages = messages[-50:]  # keep last 50
```

**Vì sao tệ**: Có thể xé pair tool_use/tool_result. Đẩy lên API = BadRequestError.

**Fix**: Trim theo pair (xoá cả pair khi cần) hoặc compact thay vì trim.

Xem [ap-04-orphan-tool-use](../13-anti-patterns/ap-04-orphan-tool-use.md).

---

### Pitfall 3: Inject volatile data vào stable head

⚠️ **Bad**:

```python
system_prompt = f"""
You are a helpful assistant.
Current time is {datetime.now()}.  # volatile!
...
"""
```

**Vì sao tệ**: `datetime.now()` mỗi turn khác -> bust prompt cache mỗi turn -> đốt tiền.

**Fix**: Time ở volatile tail (last user message hoặc environment section). Stable head bất biến trong session.

Xem [openclaw-cache-boundary](../06-prompt-skills/openclaw-cache-boundary.md).

---

### Pitfall 4: Không yield events ngay

⚠️ **Bad**:

```python
async def submit_message(...):
    text = ""
    async for chunk in stream:
        text += chunk.text
    yield AssistantTextDelta(text=text)  # only once at end!
```

**Vì sao tệ**: User chờ toàn turn xong mới thấy chữ. Latency cảm nhận cao.

**Fix**: Yield mỗi chunk ngay khi nhận:

```python
async for chunk in stream:
    if chunk.type == "text_delta":
        yield AssistantTextDelta(text=chunk.text)
```

---

### Pitfall 5: Cancel = full restart

⚠️ **Bad**: User cancel -> clear toàn bộ history + start fresh.

**Vì sao tệ**: Mất context. User cancel chỉ vì model làm sai 1 step, không phải restart toàn lượt.

**Fix**: Cancel -> abort current step, persist partial state (sanitize), wait next user.

---

### Pitfall 6: Stuck warn = silent

⚠️ **Bad**: Không có diagnostic warn khi loop stuck. Chỉ có timeout abort.

**Vì sao tệ**: Ops không biết bug gì khi loop hang. Abort log không đủ context.

**Fix**: 2-step: warn (log structured, no abort) trước, abort sau.

Xem [openclaw-timeouts](./openclaw-timeouts.md).

---

### Pitfall 7: Tool registry mutable runtime

⚠️ **Bad**:

```python
# In middle of loop
tool_registry.register(new_tool)  # tool name "new_tool" model chưa thấy
```

**Vì sao tệ**: Tools schema đã cache trong prompt. Thay đổi giữa session -> model confused, có thể call tool không tồn tại trong cache (race).

**Fix**: Đăng ký tool ở init, không thay đổi runtime. Nếu cần dynamic tool -> dùng MCP adapter pattern.

Xem [mcp-as-adapter-pattern](../04-tool-management/mcp-as-adapter-pattern.md).

---

## C. Checklist cho loop của bạn

Trước khi merge code loop, check:

```
[ ] Loop ownership invariant (1 process / 1 session / 1 loop)?
[ ] Entry function tách khỏi core?
[ ] Sanitize history mỗi turn?
[ ] Stream event level (không raw token)?
[ ] Reactive compaction detect prompt-too-long?
[ ] Pair tool_use/tool_result preserved?
[ ] Permission gác trước tool exec?
[ ] Timeout layered (tool/turn/session/stuck)?
[ ] max_turns set + raise dedicated exception?
[ ] Task focus state structured?

[ ] Tool không tự gọi model lại?
[ ] Trim history theo pair, không theo N last?
[ ] Volatile data ở tail, stable ở head?
[ ] Yield events incremental?
[ ] Cancel preserve state?
[ ] Stuck warn + abort 2-step?
[ ] Tool registry immutable runtime?
```

13/16 trở lên = OK. <13 = cần refactor.

---

## D. Khi review PR loop

Hỏi 5 câu:

1. "Một lượt user trace bao nhiêu file?" (>10 = framework hangover).
2. "Cache hit rate prompt bao nhiêu?" (<50% = bust cache somewhere).
3. "Khi tool stuck, loop hang bao lâu?" (chính xác = layered timeout).
4. "Khi prompt overflow, hệ recover được không?" (cần reactive compact).
5. "Khi process restart, state phục hồi đầy đủ không?" (cần persist + rehydrate test).

---

## Related

- [concept-the-loop](./concept-the-loop.md) -- concept
- [comparison](./comparison.md) -- OC vs OH
- [chapter 12 -- ADR](../12-design-decisions/) -- design decisions
- [chapter 13 -- anti-patterns](../13-anti-patterns/) -- anti-patterns

---

## Source pins

- `oc/docs/concepts/agent-loop.md`
- `oh/src/openharness/engine/query.py`
- `oh/src/openharness/engine/query_engine.py`
