# OpenHarness -- `task_focus_state`

> **TL;DR**
>
> `task_focus_state` là dict trong `tool_metadata` lưu **5 mảng state** về tiến độ agent: `goal`, `recent_goals` (cap 5), `active_artifacts` (cap 8), `verified_state` (cap 10), `next_step`. State được update **tự động** bởi các helper `_remember_*` khi user message, tool call, file edit, skill use. Inject vào system prompt section "Task Focus" cho mỗi turn, giúp model không lạc trong lượt dài. Source: `oh/src/openharness/engine/query.py:165-388`.

---

## 1. Vấn đề cần giải

Trong 1 lượt user dài (~10-20 turn), model dễ **quên** đang làm gì:

- Goal user yêu cầu từ turn 1 (đã summary trong message lịch sử).
- File nào đang edit (nằm trong tool_result của 5 turn trước).
- Pass/fail status của 1 verification step.
- Next step plan ra.

Compaction tóm tắt history -> mất detail. Cần state **ngoài history** để track.

`task_focus_state` là chỗ đó.

---

## 2. State shape

```python
task_focus_state = {
    "goal": "",                    # user goal hiện tại (summary 240 chars)
    "recent_goals": [],            # last 5 goals
    "active_artifacts": [],        # last 8 file paths đang touch
    "verified_state": [],          # last 10 facts đã verify
    "next_step": "",               # agent plan tiếp theo (240 chars)
}
```

Init lazy qua `_task_focus_state` -- chỉ tạo khi `tool_metadata` provided.

---

## 3. Cap constants

```python
MAX_TRACKED_USER_GOALS = 5
MAX_TRACKED_ACTIVE_ARTIFACTS = 8
MAX_TRACKED_VERIFIED_WORK = 10
MAX_TRACKED_WORK_LOG = 10
```

Cap tránh state blowup. FIFO eviction qua `_append_capped_unique`.

---

## 4. `_append_capped_unique`

```python
def _append_capped_unique(bucket: list, value, *, limit: int) -> None:
    if value in bucket:
        bucket.remove(value)
    bucket.append(value)
    if len(bucket) > limit:
        del bucket[:-limit]
```

3 hành vi:

- Nếu value đã có -> remove rồi append (move to end).
- Append vào cuối.
- Trim đầu nếu over limit.

Pattern này = "LRU-like ordered list".

---

## 5. `remember_user_goal`

```python
def remember_user_goal(tool_metadata, prompt):
    state = _task_focus_state(tool_metadata)
    summary = _summarize_focus_text(prompt)  # 240 chars
    if not summary:
        return
    recent_goals = state.setdefault("recent_goals", [])
    if isinstance(recent_goals, list):
        _append_capped_unique(recent_goals, summary, limit=MAX_TRACKED_USER_GOALS)
    state["goal"] = summary
```

Gọi từ `submit_message` (xem [openharness-submit-message](./openharness-submit-message.md) bước 2).

---

## 6. `_remember_active_artifact`

```python
def _remember_active_artifact(tool_metadata, artifact):
    state = _task_focus_state(tool_metadata)
    summary = _summarize_focus_text(artifact)
    if not summary:
        return
    active_artifacts = state.setdefault("active_artifacts", [])
    if isinstance(active_artifacts, list):
        _append_capped_unique(active_artifacts, summary, limit=MAX_TRACKED_ACTIVE_ARTIFACTS)
```

Gọi khi tool file_read/write/edit chạy. `artifact` = file path.

---

## 7. `_remember_verified_work`

Khi tool `bash` chạy command kiểm tra (test, lint, build, ...) success -> ghi vào `verified_state`:

```python
def _remember_verified_work(tool_metadata, fact):
    state = _task_focus_state(tool_metadata)
    summary = _summarize_focus_text(fact)
    if not summary:
        return
    verified_state = state.setdefault("verified_state", [])
    if isinstance(verified_state, list):
        _append_capped_unique(verified_state, summary, limit=MAX_TRACKED_VERIFIED_WORK)
```

Detection logic ở `_record_tool_carryover` (parse output of `bash`, `tool_search`, etc.).

---

## 8. `_remember_read_file`, `_remember_skill_invocation`, `_remember_async_agent_*`

Specialized helpers cho từng tool category:

- `_remember_read_file` -- khi file_read -> active_artifacts.
- `_remember_skill_invocation` -- khi `skill` tool -> verified_state ("invoked skill X").
- `_remember_async_agent_task` -- khi spawn sub-agent qua `agent` tool.
- `_remember_async_agent_activity` -- khi sub-agent yield event.
- `_remember_work_log` -- generic work log.

Mỗi helper biết tool nào trigger và filter info quan trọng.

---

## 9. `_record_tool_carryover` -- orchestrator

```python
def _record_tool_carryover(
    tool_metadata: dict[str, object] | None,
    tool_name: str,
    args: BaseModel,
    result: ToolResult,
) -> None:
    """Dispatch to appropriate _remember_* helper based on tool_name."""
    if tool_name == "file_read":
        _remember_read_file(tool_metadata, args.path)
    elif tool_name in ("file_write", "file_edit"):
        _remember_active_artifact(tool_metadata, args.path)
    elif tool_name == "bash" and not result.is_error:
        _remember_verified_work(tool_metadata, f"bash: {args.command[:100]}")
    elif tool_name == "skill":
        _remember_skill_invocation(tool_metadata, args.name)
    elif tool_name == "agent":
        _remember_async_agent_task(tool_metadata, args)
    # ... etc
```

Gọi từ `_execute_tool_call` sau khi tool xong.

---

## 10. `_summarize_focus_text`

```python
def _summarize_focus_text(text: str) -> str:
    normalized = " ".join(text.split())  # collapse whitespace
    if not normalized:
        return ""
    return normalized[:240]
```

Cắt 240 chars, normalize whitespace. Đủ ngắn để inject vào prompt mà vẫn có info.

---

## 11. Inject vào system prompt

Trong `system_prompt.py` builder (hoặc context section), task_focus_state được render thành section markdown:

```markdown
# Task Focus

**Current goal**: Fix the broken authentication flow

**Recent goals**:
- Fix the broken authentication flow
- Add unit tests for login
- Refactor user model

**Active artifacts**:
- src/auth/login.ts
- src/auth/middleware.ts
- tests/auth.test.ts

**Verified state**:
- bash: npm test (passed)
- skill: typescript-refactor

**Next step**: Add integration test for forgot-password flow
```

Section này nằm gần đầu system prompt (sau base + memory) để model thấy ngay.

---

## 12. State persistence

`task_focus_state` ở trong `tool_metadata` dict -- persist cùng với `QueryEngine` instance. Khi save state ra disk (caller responsibility) -> save `tool_metadata` cùng `_messages`.

Restart -> load lại tool_metadata -> task_focus_state phục hồi.

---

## 13. Khi nào clear

- User start new task explicitly (e.g. command `/new-task`).
- Compaction major -> reset (because old goals không relevant).
- Caller explicitly clear.

Default: state grow theo lượt, sau khi đầy thì FIFO evict.

---

## 14. Anti-pattern: blow state into prompt

⚠️ Đừng inject ALL của task_focus_state -- cap render:

- `goal` -- always.
- `recent_goals` -- 3 cuối.
- `active_artifacts` -- 5 cuối.
- `verified_state` -- 3 cuối.
- `next_step` -- always.

Tổng inject ~500-1000 chars max. Còn lại model có thể search nếu cần.

---

## 15. Mental model

```
+--------------------------+
| tool_metadata (dict)     |
|  +--------------------+  |
|  | task_focus_state   |  |
|  |  goal: str         |  |
|  |  recent_goals: [5] |  |  <-- LRU cap 5
|  |  active_artifacts  |  |  <-- LRU cap 8
|  |    : [8]           |  |
|  |  verified_state    |  |  <-- LRU cap 10
|  |    : [10]          |  |
|  |  next_step: str    |  |
|  +--------------------+  |
+----------+---------------+
           |
           v
   _record_tool_carryover
   (dispatch by tool_name)
           |
   +---+---+---+---+---+
   |   |   |   |   |   |
   v   v   v   v   v   v
remember_*  helpers (8+)
   |
   v
 update appropriate field
```

---

## 16. Use case: long debugging session

```
Turn 1: User: "App crash on login, fix it"
       -> goal = "fix login crash"

Turn 2-3: Read login.ts, auth.ts
       -> active_artifacts = [login.ts, auth.ts]

Turn 4: Run tests -> pass
       -> verified_state = ["bash: npm test (passed)"]

Turn 5: Edit login.ts to fix null check
       -> active_artifacts = [login.ts, auth.ts] (re-ordered)

Turn 6: Re-run tests -> pass
       -> verified_state = ["bash: npm test (passed)"] (re-ordered)

Turn 7: Compact triggered. History tóm tắt mất chi tiết.
       Nhưng task_focus_state vẫn nguyên.
       
Turn 8: Model thấy task_focus_state -> hiểu mình đang fix login,
       active file là login.ts, tests đã pass.
       Tiếp tục plan next steps.
```

Mà không cần model phải re-read history.

---

## Related

- [openharness-run-query-internals](./openharness-run-query-internals.md) -- run_query update state
- [openharness-submit-message](./openharness-submit-message.md) -- remember_user_goal
- [openharness-base-prompt](../06-prompt-skills/openharness-base-prompt.md) -- inject task focus
- [concept-five-layers](../05-context-memory/concept-five-layers.md) -- task focus là layer 2 (working state)

---

## Source pins

- `oh/src/openharness/engine/query.py:60-63` -- cap constants
- `oh/src/openharness/engine/query.py:157-163` -- _append_capped_unique
- `oh/src/openharness/engine/query.py:165-193` -- _task_focus_state
- `oh/src/openharness/engine/query.py:196-200` -- _summarize_focus_text
- `oh/src/openharness/engine/query.py:203-214` -- remember_user_goal
- `oh/src/openharness/engine/query.py:217-243` -- _remember_active_artifact, _remember_verified_work
- `oh/src/openharness/engine/query.py:259-388` -- specialized _remember_* helpers
- `oh/src/openharness/engine/query.py:394-510` -- _record_tool_carryover orchestrator
