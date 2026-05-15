# OpenHarness -- `submit_message` Walkthrough

> **TL;DR**
>
> `QueryEngine.submit_message(prompt)` là entry point cho 1 lượt user. Function async generator yield `StreamEvent`. Trước khi gọi `run_query`: normalize prompt thành `ConversationMessage`, remember user goal, sanitize history, append message, fire `USER_PROMPT_SUBMIT` hook, build `QueryContext`. Sau khi loop done, schedule auto-dream. Source: `oh/src/openharness/engine/query_engine.py:165-212`.

---

## 1. Signature

```python
async def submit_message(
    self, prompt
) -> AsyncIterator[StreamEvent]:
    """Append a user message and execute the query loop."""
```

- Input: `str` (plain text) hoặc `ConversationMessage` (pre-built, ví dụ có image).
- Output: async generator của `StreamEvent` (xem [openclaw-streaming-events](./openclaw-streaming-events.md) -- OH dùng tương tự).

---

## 2. Bước 1 -- Normalize prompt

```python
user_message = (
    prompt if isinstance(prompt, ConversationMessage)
    else ConversationMessage.from_user_text(prompt)
)
```

Nếu caller có `ConversationMessage` (multimodal với `ImageBlock`), giữ nguyên. Còn lại factory wrap text thành `[TextBlock(text=prompt)]`.

---

## 3. Bước 2 -- Remember user goal

```python
if user_message.text.strip() and not self._tool_metadata.pop("_suppress_next_user_goal", False):
    remember_user_goal(self._tool_metadata, user_message.text)
```

`remember_user_goal` (`oh/src/openharness/engine/query.py:203-214`):

- Summarize prompt thành ~240 chars.
- Append vào `task_focus_state["recent_goals"]` (cap 5 -- `MAX_TRACKED_USER_GOALS`).
- Set `task_focus_state["goal"]` = summary.

Mục đích: agent có "memory ngắn hạn" về điều user vừa yêu cầu, dùng trong system prompt section "Task Focus".

Flag `_suppress_next_user_goal`: dùng cho tin nhắn auto-generated (e.g. coordinator context inject) -- không tracking.

Xem [openharness-task-focus-state](./openharness-task-focus-state.md).

---

## 4. Bước 3 -- Sanitize history

```python
self._messages = sanitize_conversation_messages(self._messages)
```

`sanitize_conversation_messages` (`oh/src/openharness/engine/messages.py`):

- Tìm orphan `tool_use` (assistant message có tool_use blocks nhưng không có user message với tool_result block tương ứng).
- Xoá orphan hoặc inject synthetic `tool_result(error="orphaned")`.
- Validate role transitions (user / assistant / user / assistant).

Lý do: nếu lần trước loop bị cancel mid-tool, history có orphan -> API call ném `BadRequestError: No tool output found for tool_use_id ...`. Sanitize trước khi gọi tránh lỗi.

Xem [openharness-sanitize](../05-context-memory/openharness-sanitize.md).

---

## 5. Bước 4 -- Append user message

```python
self._messages.append(user_message)
```

History grows. State giờ là source of truth in-process.

---

## 6. Bước 5 -- Fire `USER_PROMPT_SUBMIT` hook

```python
if self._hook_executor is not None:
    await self._hook_executor.execute(
        HookEvent.USER_PROMPT_SUBMIT,
        {
            "event": HookEvent.USER_PROMPT_SUBMIT.value,
            "prompt": user_message.text,
        },
    )
```

Hooks registered cho `USER_PROMPT_SUBMIT` được gọi tuần tự. Use case:

- Log prompt vào audit DB.
- Send to analytics.
- Filter content (raise nếu vi phạm policy).

Xem [openharness-hook-events](../10-governance-hooks/openharness-hook-events.md).

---

## 7. Bước 6 -- Build `QueryContext`

```python
context = QueryContext(
    api_client=self._api_client,
    tool_registry=self._tool_registry,
    permission_checker=self._permission_checker,
    cwd=self._cwd,
    model=self._model,
    system_prompt=self._system_prompt,
    max_tokens=self._max_tokens,
    context_window_tokens=self._context_window_tokens,
    auto_compact_threshold_tokens=self._auto_compact_threshold_tokens,
    max_turns=self._max_turns,
    permission_prompt=self._permission_prompt,
    ask_user_prompt=self._ask_user_prompt,
    hook_executor=self._hook_executor,
    tool_metadata=self._tool_metadata,
)
```

`QueryContext` là dataclass shared across `run_query`. Mọi reference cần thiết để dispatch tool, gọi model, check permission, hook được gói gọn trong 1 object. Lý do dùng dataclass: function signature gọn, dễ refactor.

---

## 8. Bước 7 -- Prepare query_messages

```python
query_messages = list(self._messages)
coordinator_context = self._build_coordinator_context_message()
if coordinator_context is not None:
    query_messages.append(coordinator_context)
```

Khi run trong **coordinator mode** (xem [openharness-coordinator-mode](../08-multi-agent-sessions/openharness-coordinator-mode.md)):

- `coordinator_context` là synthetic user message chứa context từ parent agent.
- Inject vào tail của `query_messages` **trước khi** loop start.
- KHÔNG persist vào `_messages` -- chỉ visible trong 1 query này.

Pattern: "context inject ephemeral".

---

## 9. Bước 8 -- Loop & yield events

```python
try:
    async for event, usage in run_query(context, query_messages):
        if isinstance(event, AssistantTurnComplete):
            self._messages = list(query_messages)
        if usage is not None:
            self._cost_tracker.add(usage)
        yield event
finally:
    self._schedule_auto_dream()
```

3 logic key:

- `run_query` yield `(event, usage)` tuple.
- Khi `AssistantTurnComplete` -> sync `_messages` từ `query_messages` (run_query mutate query_messages in-place trong khi loop).
- `finally`: schedule auto-dream dù exception hay normal exit.

---

## 10. Bước 9 -- Schedule auto-dream

```python
def _schedule_auto_dream(self) -> None:
    if self._settings is None:
        return
    context = self._tool_metadata.get("autodream_context")
    kwargs = dict(context) if isinstance(context, dict) else {}
    schedule_auto_dream(
        cwd=self._cwd,
        settings=self._settings,
        model=self._model,
        current_session_id=str(self._tool_metadata.get("session_id") or ""),
        **kwargs,
    )
```

Fire-and-forget background coroutine consolidate memory. Không block loop tiếp theo.

Xem [openharness-auto-dream](../05-context-memory/openharness-auto-dream.md).

---

## 11. Caller sample

```python
engine = QueryEngine(...)

async for event in engine.submit_message("Đọc file requirements.txt"):
    if isinstance(event, AssistantTextDelta):
        print(event.text, end="", flush=True)
    elif isinstance(event, ToolExecutionStarted):
        print(f"\n[Using tool: {event.tool_name}]\n", flush=True)
    elif isinstance(event, AssistantTurnComplete):
        print(f"\n[Turn done, tokens: {event.usage.input}/{event.usage.output}]\n")
```

---

## 12. Re-entrant?

**KHÔNG**. `submit_message` mutate `_messages` -- call 2 lần song song = race condition. Caller phải đảm bảo serial.

Nếu cần concurrent: instantiate 2 `QueryEngine` instance (1 per user/session).

---

## 13. Error handling

`submit_message` không catch exception trong `run_query`. Caller catch:

```python
try:
    async for event in engine.submit_message("..."):
        ...
except MaxTurnsExceeded as e:
    print(f"Reached {e.max_turns} turns limit")
except Exception as e:
    print(f"Loop error: {e}")
```

`run_query` có internal recovery cho:
- Prompt too long (auto-compact).
- Completion token limit (lower max_tokens, retry).

Hard errors (auth fail, network) propagate up.

---

## 14. Mental model

```
                 +-----------------------+
                 | submit_message(prompt)|
                 +---------+-------------+
                           |
        +------------------+--------------------+
        |              |                |       |
    normalize      remember         sanitize  USER_PROMPT
    prompt         user_goal        history   _SUBMIT hook
        |              |                |       |
        v              v                v       v
        append user message to _messages
                       |
                       v
              build QueryContext
                       |
                       v
        prepare query_messages (+coordinator?)
                       |
                       v
          async for event, usage in run_query:
              yield event
              save _messages on AssistantTurnComplete
                       |
                       v
                schedule_auto_dream
```

---

## Related

- [openharness-queryengine-anatomy](./openharness-queryengine-anatomy.md) -- class structure
- [openharness-run-query-internals](./openharness-run-query-internals.md) -- core loop
- [openharness-task-focus-state](./openharness-task-focus-state.md) -- task_focus_state
- [openharness-sanitize](../05-context-memory/openharness-sanitize.md) -- sanitize history
- [openharness-auto-dream](../05-context-memory/openharness-auto-dream.md) -- auto-dream

---

## Source pins

- `oh/src/openharness/engine/query_engine.py:165-212` -- submit_message
- `oh/src/openharness/engine/query.py:203-214` -- remember_user_goal
- `oh/src/openharness/engine/messages.py` -- sanitize_conversation_messages
- `oh/src/openharness/hooks/events.py` -- HookEvent.USER_PROMPT_SUBMIT
- `oh/src/openharness/services/autodream/service.py` -- schedule_auto_dream
