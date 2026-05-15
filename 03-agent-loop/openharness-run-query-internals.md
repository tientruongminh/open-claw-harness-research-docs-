# OpenHarness -- `run_query` Internals (Deep Dive)

> **TL;DR**
>
> `run_query` (`oh/src/openharness/engine/query.py:632-877`, ~245 LOC) là core loop OH. Async generator yield `(event, usage)`. Mỗi turn: image preprocessing -> model stream -> handle text/tool_use -> dispatch tools (`_execute_tool_call`) -> append history -> compact nếu cần -> next turn. Detect prompt-too-long qua **15 error pattern**, completion token limit qua regex parse. Cap `max_tokens` qua `_bounded_completion_tokens`. Track `task_focus_state` thông qua tool side-effects. Source: `oh/src/openharness/engine/query.py`.

---

## 1. Top signature

```python
async def run_query(
    context: QueryContext,
    messages: list[ConversationMessage],
) -> AsyncIterator[tuple[StreamEvent, UsageSnapshot | None]]:
    """Run the agentic loop until exit condition."""
```

- `context` -- shared dependencies.
- `messages` -- mutable list; loop append vào (sync với QueryEngine._messages khi turn complete).

---

## 2. Detect prompt-too-long -- 15 patterns

```python
def _is_prompt_too_long_error(exc: Exception) -> bool:
    text = str(exc).lower()
    return any(
        needle in text
        for needle in (
            "prompt too long",
            "context_length_exceeded",
            "context length",
            "maximum context",
            "context window",
            "input tokens exceed",
            "messages resulted in",
            "reduce the length of the messages",
            "configured limit",
            "too many tokens",
            "too large for the model",
            "maximum context length",
            "exceed_context",
            "exceeds the available context size",
            "available context size",
        )
    )
```

15 phrase mỗi provider (Anthropic, OpenAI, Azure, Bedrock, vLLM, ...) dùng khác nhau. Pattern match là cách **robust** không lock-in provider.

Khi match -> trigger **reactive compaction** (compact giữa lượt, ngược với auto-compact threshold-based).

---

## 3. Detect completion token limit

```python
def _extract_completion_token_limit(exc: Exception) -> int | None:
    """Parse 'supports at most 128000 completion tokens'."""
    text = str(exc).lower().replace(",", "")
    patterns = (
        r"supports at most\s+(\d+)\s+completion tokens",
        r"at most\s+(\d+)\s+completion tokens",
        r"max(?:imum)?(?:_completion)?[_\s-]tokens.*?(?:<=|less than or equal to|at most)\s+(\d+)",
    )
    for pattern in patterns:
        match = re.search(pattern, text)
        if match:
            return max(1, int(match.group(1)))
    return None
```

Khi 1 provider mới có cap thấp hơn cấu hình (e.g. user set max_tokens=200000 nhưng model chỉ support 128000):

1. Parse error -> extract real limit.
2. Lower `max_tokens` runtime trong context.
3. Retry turn.

Pattern này = "self-healing" cho config sai.

---

## 4. `_bounded_completion_tokens`

```python
def _bounded_completion_tokens(
    max_tokens: int, context_window_tokens: int | None = None
) -> int:
    """Return a conservative per-request output token cap."""
    limit = MAX_SAFE_COMPLETION_TOKENS  # e.g. 128_000
    if context_window_tokens is not None and context_window_tokens > 0:
        limit = min(limit, int(context_window_tokens))
    return max(1, min(int(max_tokens), limit))
```

Cap defensive cho `max_tokens` parameter:

- Không quá `MAX_SAFE_COMPLETION_TOKENS` (constant ~128k).
- Không quá `context_window_tokens` (nếu set).
- Ít nhất 1.

Lý do: 1 số provider OpenAI-compatible reject request có `max_tokens` quá lớn **trước khi** chạm context management. Cap = avoid fail.

---

## 5. `MaxTurnsExceeded`

```python
class MaxTurnsExceeded(RuntimeError):
    """Raised when the agent exceeds the configured max_turns for one user prompt."""

    def __init__(self, max_turns: int) -> None:
        super().__init__(f"Exceeded maximum turn limit ({max_turns})")
        self.max_turns = max_turns
```

Khi loop chạy quá `max_turns` cap (default `QueryEngine` = 8, `QueryContext` = 200). Raise sau khi append last assistant message (để caller có thể recover history).

---

## 6. `QueryContext` dataclass

```python
@dataclass
class QueryContext:
    api_client: SupportsStreamingMessages
    tool_registry: ToolRegistry
    permission_checker: PermissionChecker
    cwd: Path
    model: str
    system_prompt: str
    max_tokens: int
    context_window_tokens: int | None = None
    auto_compact_threshold_tokens: int | None = None
    permission_prompt: PermissionPrompt | None = None
    ask_user_prompt: AskUserPrompt | None = None
    max_turns: int | None = 200
    hook_executor: HookExecutor | None = None
    tool_metadata: dict[str, object] | None = None
```

Tách `QueryContext` từ `QueryEngine` để `run_query` thuần function (testable, không cần instance). Mọi state per-call qua context.

---

## 7. `task_focus_state` state machine

```python
def _task_focus_state(tool_metadata: dict[str, object] | None) -> dict[str, object]:
    """Get or init task_focus_state in tool_metadata."""
    return tool_metadata.setdefault(
        "task_focus_state",
        {
            "goal": "",
            "recent_goals": [],
            "active_artifacts": [],
            "verified_state": [],
            "next_step": "",
        },
    )
```

5 sub-state:

- `goal` -- user goal hiện tại (summary 240 chars).
- `recent_goals` -- last 5 goals (cap `MAX_TRACKED_USER_GOALS`).
- `active_artifacts` -- last 8 file paths agent đang touch (cap `MAX_TRACKED_ACTIVE_ARTIFACTS`).
- `verified_state` -- last 10 verified facts (cap `MAX_TRACKED_VERIFIED_WORK`).
- `next_step` -- string mô tả agent đang plan làm gì.

State được update tự động bởi:

- `remember_user_goal` (khi user message).
- `_remember_active_artifact` (khi tool file_read/write/edit chạy).
- `_remember_verified_work` (khi bash success).
- `_remember_read_file` (track read files).
- `_remember_skill_invocation` (track skill use).

Inject vào system prompt section "Task Focus" -- model biết "đang ở đâu" giữa lượt dài.

Chi tiết: [openharness-task-focus-state](./openharness-task-focus-state.md).

---

## 8. Loop pseudo (simplified run_query)

```python
async def run_query(context, messages):
    turns_used = 0
    while True:
        # 1. Image preprocessing
        await _preprocess_images_in_messages(context, messages)
        
        # 2. Build tool schemas
        tools = context.tool_registry.to_api_schema()
        
        # 3. Bounded max_tokens
        max_tokens = _bounded_completion_tokens(
            context.max_tokens, context.context_window_tokens
        )
        
        # 4. PRE_MODEL_CALL hook
        if context.hook_executor:
            await context.hook_executor.execute(HookEvent.PRE_MODEL_CALL, ...)
        
        # 5. Call API
        try:
            stream = context.api_client.stream_messages(
                model=context.model,
                messages=messages,
                tools=tools,
                system=context.system_prompt,
                max_tokens=max_tokens,
            )
        except Exception as exc:
            if _is_prompt_too_long_error(exc):
                # Reactive compact
                yield (CompactProgressEvent(phase="compact_start", trigger="reactive"), None)
                messages = await compact_messages(context, messages)
                yield (CompactProgressEvent(phase="compact_end", trigger="reactive"), None)
                continue  # retry turn
            if _is_completion_token_limit_error(exc):
                new_limit = _extract_completion_token_limit(exc)
                if new_limit:
                    context.max_tokens = new_limit
                    continue
            raise
        
        # 6. Process stream
        text_buffer = ""
        tool_calls = []
        async for chunk in stream:
            if chunk.type == "text_delta":
                text_buffer += chunk.text
                yield (AssistantTextDelta(text=chunk.text), None)
            elif chunk.type == "tool_use":
                tool_calls.append(chunk)
                # Maybe emit ToolExecutionStarted
        
        # 7. Build assistant message
        assistant_msg = ConversationMessage(
            role="assistant",
            content=[TextBlock(text_buffer), *tool_call_blocks],
        )
        messages.append(assistant_msg)
        
        yield (AssistantTurnComplete(message=assistant_msg, usage=usage), usage)
        
        # 8. POST_MODEL_CALL hook
        if context.hook_executor:
            await context.hook_executor.execute(HookEvent.POST_MODEL_CALL, ...)
        
        # 9. If no tool_use -> done
        if not tool_calls:
            return
        
        # 10. Execute tools
        tool_results = []
        for tool_call in tool_calls:
            result = await _execute_tool_call(context, tool_call)
            tool_results.append(result)
            yield (ToolExecutionCompleted(...), None)
        
        # 11. Append tool_results as user message
        messages.append(ConversationMessage(
            role="user",
            content=[ToolResultBlock(...) for r in tool_results],
        ))
        
        # 12. Check max_turns
        turns_used += 1
        if context.max_turns and turns_used >= context.max_turns:
            raise MaxTurnsExceeded(context.max_turns)
        
        # 13. Auto-compact threshold check
        if _should_auto_compact(context, messages):
            messages = await compact_messages(context, messages)
        
        # Loop back to step 1
```

---

## 9. `_execute_tool_call` flow

```python
async def _execute_tool_call(context, tool_call):
    tool = context.tool_registry.get(tool_call.name)
    if not tool:
        return ToolResultBlock(error="unknown_tool")
    
    # Validate args
    try:
        args = tool.input_model(**tool_call.input)
    except ValidationError as e:
        return ToolResultBlock(error=f"invalid_args: {e}")
    
    # Permission check
    decision = await context.permission_checker.check(tool, args)
    if decision == DENIED:
        return ToolResultBlock(error="denied")
    if decision == NEEDS_APPROVAL:
        approved = await context.permission_prompt(tool, args)
        if not approved:
            return ToolResultBlock(error="not_approved")
    
    # PRE_TOOL_USE hook
    if context.hook_executor:
        await context.hook_executor.execute(HookEvent.PRE_TOOL_USE, ...)
    
    # Execute
    try:
        tool_ctx = ToolExecutionContext(
            cwd=context.cwd,
            tool_metadata=context.tool_metadata,
            ...
        )
        result = await tool.execute(args, tool_ctx)
    except Exception as e:
        result = ToolResult(output=str(e), is_error=True)
    
    # Track in task_focus_state
    _record_tool_carryover(context.tool_metadata, tool_call.name, args, result)
    
    # POST_TOOL_USE hook
    if context.hook_executor:
        await context.hook_executor.execute(HookEvent.POST_TOOL_USE, ...)
    
    return ToolResultBlock(output=result.output, is_error=result.is_error)
```

Note: actual code (`oh/src/openharness/engine/query.py:877-1010`) chi tiết hơn, có offload large output ra file, image generation logic, etc.

---

## 10. `_offload_tool_output_if_needed`

Khi tool output rất dài (e.g. `grep` 10k matches) -> không nhồi vào history (tốn token):

```python
def _offload_tool_output_if_needed(tool_name, output) -> str:
    if len(output) > OFFLOAD_THRESHOLD:
        path = _safe_tool_artifact_name(tool_name)
        atomic_write_text(path, output)
        return f"[Output offloaded to {path}; size {len(output)} bytes. Use file_read to inspect.]"
    return output
```

Output > threshold -> ghi ra file, history chỉ giữ pointer. Tool sau (file_read) inspect được.

Pattern này = "lazy load tool output". Tránh prompt blowup.

---

## 11. `_preprocess_images_in_messages`

Multimodal: nếu user gửi image (path local), function:

- Read file, encode base64.
- Compress nếu > size limit (1 số provider có cap).
- Validate format.
- Replace path placeholder thành `ImageBlock(base64=...)`.

Chạy đầu mỗi turn (không phải chỉ turn 1) vì image có thể được inject giữa turn (qua tool output).

---

## 12. Compaction trigger

```python
def _should_auto_compact(context, messages) -> bool:
    if context.auto_compact_threshold_tokens is None:
        return False
    estimated = estimate_tokens(messages, context.system_prompt)
    return estimated > context.auto_compact_threshold_tokens
```

Threshold-based (proactive). Khác **reactive** compaction (chỉ trigger khi error pattern match).

Compact function tóm tắt history cũ, giữ pair tool_use/tool_result, giữ identifier.

---

## 13. Mental model

```
+----- run_query(context, messages) -----+
|                                        |
|  while True:                           |
|    preprocess images                   |
|    call API (handle prompt-too-long)   |
|    stream + yield events               |
|    if no tool_use: return              |
|    execute tools (perm + hook)         |
|    append tool_results                 |
|    check max_turns                     |
|    check auto-compact threshold        |
|                                        |
+----------------------------------------+
```

---

## Related

- [concept-the-loop](./concept-the-loop.md) -- khái niệm loop
- [openharness-queryengine-anatomy](./openharness-queryengine-anatomy.md) -- caller
- [openharness-submit-message](./openharness-submit-message.md) -- entry
- [openharness-task-focus-state](./openharness-task-focus-state.md) -- focus state
- [openharness-max-turns](./openharness-max-turns.md) -- max_turns
- [comparison](./comparison.md) -- OC vs OH

---

## Source pins

- `oh/src/openharness/engine/query.py:66-87` -- _is_prompt_too_long_error (15 patterns)
- `oh/src/openharness/engine/query.py:90-100` -- _bounded_completion_tokens
- `oh/src/openharness/engine/query.py:103-118` -- _extract_completion_token_limit
- `oh/src/openharness/engine/query.py:121-126` -- _is_completion_token_limit_error
- `oh/src/openharness/engine/query.py:129-134` -- MaxTurnsExceeded
- `oh/src/openharness/engine/query.py:137-155` -- QueryContext
- `oh/src/openharness/engine/query.py:165-193` -- _task_focus_state
- `oh/src/openharness/engine/query.py:632+` -- run_query main loop
- `oh/src/openharness/engine/query.py:877+` -- _execute_tool_call
