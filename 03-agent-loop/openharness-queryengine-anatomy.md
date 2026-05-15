# OpenHarness -- `QueryEngine` Anatomy

> **TL;DR**
>
> `QueryEngine` (`oh/src/openharness/engine/query_engine.py`, 235 LOC) là class trung tâm OH -- sở hữu `_messages` (history), gọi `run_query` cho mỗi user turn, schedule auto-dream consolidation, track cost. Public API gồm `submit_message` (entry) + `continue_pending` (resume tool loop) + properties (model, system_prompt, messages, total_usage). Tất cả state in-process, persist riêng ra JSONL nếu cần.

---

## 1. Class signature

```python
class QueryEngine:
    """Owns conversation history and the tool-aware model loop."""

    def __init__(
        self,
        *,
        api_client: SupportsStreamingMessages,
        tool_registry: ToolRegistry,
        permission_checker: PermissionChecker,
        cwd: str | Path,
        model: str,
        system_prompt: str,
        max_tokens: int = 4096,
        context_window_tokens: int | None = None,
        auto_compact_threshold_tokens: int | None = None,
        max_turns: int | None = 8,
        permission_prompt: PermissionPrompt | None = None,
        ask_user_prompt: AskUserPrompt | None = None,
        hook_executor: HookExecutor | None = None,
        tool_metadata: dict[str, object] | None = None,
        settings: Settings | None = None,
    ): ...
```

11 fields injected ở init. Mọi dependency explicit -- dễ test (swap `api_client` ra mock).

---

## 2. State

```python
self._messages: list[ConversationMessage] = []
self._cost_tracker = CostTracker()
self._tool_metadata: dict[str, object]
```

3 mảng state:

- `_messages` -- history. Source of truth in-process.
- `_cost_tracker` -- token + dollar tracker.
- `_tool_metadata` -- dict mutable mọi tool có thể đọc/ghi (carry-over state).

---

## 3. Public methods

| Method | Mục đích |
|--------|----------|
| `submit_message(prompt)` | Entry: append user message, chạy loop, yield StreamEvent |
| `continue_pending(max_turns=None)` | Resume loop nếu interrupted (tool result còn pending) |
| `clear()` | Xoá history + reset cost |
| `set_system_prompt(prompt)` | Update system prompt cho future turns |
| `set_model(model)` | Switch model |
| `set_api_client(client)` | Swap API client (failover sang provider khác) |
| `set_max_turns(n)` | Update cap turns |
| `set_permission_checker(checker)` | Swap permission policy |
| `load_messages(msgs)` | Restore from saved JSONL |
| `has_pending_continuation()` | Check nếu cần `continue_pending` |

---

## 4. Properties

```python
@property
def messages(self) -> list[ConversationMessage]:
    """Return the current conversation history."""
    return list(self._messages)  # defensive copy

@property
def max_turns(self) -> int | None: ...

@property
def api_client(self) -> SupportsStreamingMessages: ...

@property
def model(self) -> str: ...

@property
def system_prompt(self) -> str: ...

@property
def tool_metadata(self) -> dict[str, object]: ...

@property
def total_usage(self): ...
```

Defensive copy ở `messages` -- caller không edit history trực tiếp.

---

## 5. `submit_message` flow (high-level)

```python
async def submit_message(self, prompt) -> AsyncIterator[StreamEvent]:
    # 1. Normalize prompt to ConversationMessage
    user_message = (
        prompt if isinstance(prompt, ConversationMessage)
        else ConversationMessage.from_user_text(prompt)
    )
    
    # 2. Remember user goal in task_focus_state
    if user_message.text.strip() and not self._tool_metadata.pop("_suppress_next_user_goal", False):
        remember_user_goal(self._tool_metadata, user_message.text)
    
    # 3. Sanitize history (remove orphan tool_use)
    self._messages = sanitize_conversation_messages(self._messages)
    
    # 4. Append user message
    self._messages.append(user_message)
    
    # 5. Fire USER_PROMPT_SUBMIT hook
    if self._hook_executor:
        await self._hook_executor.execute(HookEvent.USER_PROMPT_SUBMIT, {...})
    
    # 6. Build QueryContext (shared across run_query)
    context = QueryContext(
        api_client=self._api_client,
        tool_registry=self._tool_registry,
        permission_checker=self._permission_checker,
        cwd=self._cwd, model=self._model,
        system_prompt=self._system_prompt,
        max_tokens=self._max_tokens,
        max_turns=self._max_turns,
        ...
    )
    
    # 7. Optionally append coordinator context
    query_messages = list(self._messages)
    if (ctx := self._build_coordinator_context_message()):
        query_messages.append(ctx)
    
    # 8. Run loop, yield events, save state on turn complete
    try:
        async for event, usage in run_query(context, query_messages):
            if isinstance(event, AssistantTurnComplete):
                self._messages = list(query_messages)  # save mutated state
            if usage is not None:
                self._cost_tracker.add(usage)
            yield event
    finally:
        # 9. Schedule background auto-dream (fire and forget)
        self._schedule_auto_dream()
```

Chi tiết `run_query` xem [openharness-run-query-internals](./openharness-run-query-internals.md).

---

## 6. `continue_pending` -- resume từ tool_result interrupted

Khi loop bị cancel hoặc crash giữa tool execution, history có pattern:

```
... assistant(tool_use=...) -> tool_result(...) <-- last message
```

`has_pending_continuation()` detect:

```python
def has_pending_continuation(self) -> bool:
    if not self._messages:
        return False
    last = self._messages[-1]
    if last.role != "user":
        return False
    if not any(isinstance(block, ToolResultBlock) for block in last.content):
        return False
    # Find the assistant message before, check if it had tool_uses
    for msg in reversed(self._messages[:-1]):
        if msg.role != "assistant":
            continue
        return bool(msg.tool_uses)
    return False
```

Nếu True -> caller có thể gọi `continue_pending()` để loop tiếp model với history có tool_result đã có sẵn.

---

## 7. `_schedule_auto_dream`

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

Fire-and-forget background task consolidate memory sau mỗi user turn. Không block loop.

Xem [openharness-auto-dream](../05-context-memory/openharness-auto-dream.md).

---

## 8. `_build_coordinator_context_message`

Khi run trong **coordinator mode** (sub-agent của swarm), inject context từ parent:

```python
def _build_coordinator_context_message(self) -> ConversationMessage | None:
    context = get_coordinator_user_context()
    worker_tools_context = context.get("workerToolsContext")
    if not worker_tools_context:
        return None
    return ConversationMessage(
        role="user",
        content=[TextBlock(text=f"# Coordinator User Context\n\n{worker_tools_context}")],
    )
```

Inject như message user thứ N+1 trước khi loop start. Coordinator context không persist vào `_messages` -- chỉ vào `query_messages` (copy).

---

## 9. Cost tracking

```python
self._cost_tracker = CostTracker()

# trong loop:
if usage is not None:
    self._cost_tracker.add(usage)

# read:
@property
def total_usage(self):
    return self._cost_tracker.total
```

`CostTracker` (`oh/src/openharness/engine/cost_tracker.py`, 24 LOC) accumulate `UsageSnapshot` mỗi turn -> total tokens + cost.

---

## 10. Thread-safety

`QueryEngine` **không** thread-safe theo design:

- `_messages` là mutable list.
- `submit_message` async generator -- không re-entrant.
- 1 process / 1 user / 1 engine instance.

Nếu cần multi-tenant: tạo 1 `QueryEngine` per user/session. Không share instance.

---

## 11. Lifecycle

```
1. Init: create dependencies, build system prompt, instantiate QueryEngine
2. submit_message(user_input) -> async iterate StreamEvent
3. After done: optionally save _messages to JSONL
4. Next user input: submit_message(...) again (state persists in instance)
5. Eventually: clear() or destroy instance
```

Không có explicit `start()` / `stop()`. Lifecycle dựa Python instance.

---

## 12. Test-friendly

```python
class FakeApiClient:
    async def stream_messages(self, **kw):
        yield ...  # canned events

engine = QueryEngine(
    api_client=FakeApiClient(),
    tool_registry=ToolRegistry(),  # empty or mock tools
    permission_checker=PermissionChecker(...),
    cwd="/tmp/test",
    model="fake",
    system_prompt="test",
)

async for event in engine.submit_message("hello"):
    assert isinstance(event, AssistantTextDelta) or ...
```

Mọi dependency injectable -> unit test không cần real API.

---

## 13. Mental model

```
                  +-----------------+
                  |  QueryEngine    |
                  |                 |
   user input --> |  submit_message |
                  |       |         |
                  |       v         |
                  |  build context  |  (QueryContext dataclass)
                  |       |         |
                  |       v         |
                  |   run_query  ---|---> Yields StreamEvent
                  |  (in query.py)  |
                  |       |         |
                  |       v         |
                  | _messages mut   |
                  |       |         |
                  |       v         |
                  | _schedule_auto  |
                  |    _dream       |
                  +-----------------+
```

QueryEngine = orchestrator. `run_query` = workhorse.

---

## Related

- [concept-the-loop](./concept-the-loop.md) -- loop khái niệm chung
- [openharness-submit-message](./openharness-submit-message.md) -- chi tiết entry
- [openharness-run-query-internals](./openharness-run-query-internals.md) -- chi tiết core
- [openharness-task-focus-state](./openharness-task-focus-state.md) -- task_focus_state
- [openharness-max-turns](./openharness-max-turns.md) -- max_turns

---

## Source pins

- `oh/src/openharness/engine/query_engine.py:21-235` -- QueryEngine class
- `oh/src/openharness/engine/query_engine.py:165-212` -- submit_message
- `oh/src/openharness/engine/query.py:137-155` -- QueryContext
- `oh/src/openharness/engine/cost_tracker.py` -- CostTracker
