# OpenHarness -- `max_turns`

> **TL;DR**
>
> `max_turns` là cap số **turn** (lần gọi model) trong 1 lượt user. `QueryEngine` default = **8** (conservative dev), `QueryContext` default = **200** (loop sâu khi explicit). Khi đạt cap -> raise `MaxTurnsExceeded`. Caller có thể catch và resume bằng `continue_pending` nếu muốn cho phép vượt cap. Source: `oh/src/openharness/engine/query_engine.py:36`, `oh/src/openharness/engine/query.py:129-152`.

---

## 1. Tại sao cần max_turns

Agent có thể loop vô tận trong các trường hợp:

- Model lặp đi lặp lại tool call y hệt.
- Tool trả error tạm thời, model retry mãi.
- 2 tool ping-pong nhau (A trả X, model gọi B với X, B trả Y, model gọi A với Y, ...).
- Bug trong tool implementation gây loop logic.

Không có cap -> đốt tiền + làm user chờ. Có cap -> "fail loud" để debug.

---

## 2. Default values

| Where | Default | Lý do |
|-------|---------|-------|
| `QueryEngine.__init__(max_turns: int | None = 8)` | 8 | Conservative cho dev mode |
| `QueryContext(max_turns: int | None = 200)` | 200 | Cho phép sâu khi explicit override |
| `None` | unlimited | KHÔNG nên dùng production |

`QueryEngine` default 8 nhỏ cố ý: dev thử nghiệm tool mới -> 8 turn đủ thấy hành vi, không đốt tiền do bug.

Production thường set 25-50 cho task phức tạp.

---

## 3. `MaxTurnsExceeded`

```python
class MaxTurnsExceeded(RuntimeError):
    """Raised when the agent exceeds the configured max_turns for one user prompt."""

    def __init__(self, max_turns: int) -> None:
        super().__init__(f"Exceeded maximum turn limit ({max_turns})")
        self.max_turns = max_turns
```

Custom exception class -> caller filter bằng isinstance.

---

## 4. Khi nào raise

Trong `run_query` loop:

```python
turns_used = 0
while True:
    # ... call model, execute tools ...
    
    if not has_tool_use:
        return  # normal exit
    
    turns_used += 1
    if context.max_turns is not None and turns_used >= context.max_turns:
        raise MaxTurnsExceeded(context.max_turns)
```

Raise **sau khi** append turn cuối vào history -> caller có thể inspect history khi catch.

---

## 5. Caller handling

### Soft fail

```python
try:
    async for event in engine.submit_message("complex task"):
        ...
except MaxTurnsExceeded as e:
    print(f"Đạt {e.max_turns} turn, dừng. Xem task_focus_state để biết tiếp.")
    print(f"Goal: {engine.tool_metadata['task_focus_state']['goal']}")
    # User decide có muốn tiếp không
```

### Auto-continue với cap mới

```python
async def run_with_extended_turns(engine, prompt, initial=8, extended=50):
    try:
        async for event in engine.submit_message(prompt):
            yield event
    except MaxTurnsExceeded:
        engine.set_max_turns(extended)
        async for event in engine.continue_pending():
            yield event
```

### Hard cap

```python
# Don't increase max_turns, let it fail
engine = QueryEngine(..., max_turns=10)
try:
    async for event in engine.submit_message("..."):
        ...
except MaxTurnsExceeded as e:
    raise RuntimeError("Agent stuck in loop") from e
```

---

## 6. `set_max_turns` runtime update

```python
def set_max_turns(self, max_turns: int | None) -> None:
    """Update the maximum number of agentic turns per user input."""
    self._max_turns = None if max_turns is None else max(1, int(max_turns))
```

`max(1, ...)` ensure không < 1 (1 turn ít nhất, không 0).

`None` = unlimited (dangerous).

Update runtime -> next `submit_message` dùng giá trị mới. Đang giữa loop -> không ảnh hưởng turn hiện tại.

---

## 7. Turn count semantics

```
1 lượt user = 1 user message + N turns
1 turn = 1 model call + (optional) tool dispatches của model call đó
```

Vd:

```
User: "Read file A, edit B, run tests"

Turn 1: Model -> tool_use(file_read, A)          [turn 1 count]
        tool_result -> append
Turn 2: Model -> tool_use(file_edit, B)          [turn 2 count]
        tool_result -> append
Turn 3: Model -> tool_use(bash, "npm test")      [turn 3 count]
        tool_result -> append
Turn 4: Model -> "Đã đọc A, edit B, tests pass"  [turn 4 count]
        no tool_use -> exit

Total: 4 turns (well below max_turns=8)
```

---

## 8. Turn count vs cost

`max_turns` cap số call **không** cap cost direct. Cost còn phụ thuộc:

- Token count per call (input + output).
- Model price.
- Cache hit rate.

Vd: 1 turn dài 30k input tokens > 5 turn 5k mỗi.

Cap cost cần track qua `_cost_tracker.total` và raise riêng.

---

## 9. Coordinator/sub-agent max_turns

Sub-agent có max_turns riêng (`agent` tool args):

```
parent: max_turns=20
  spawn sub: agent.spawn(name="researcher", max_turns=10)
  sub-agent runs with its own loop, cap 10
  return result to parent at turn 7 (within cap)
  parent continues with result (turn 5 of parent's 20)
```

Mỗi loop độc lập count.

---

## 10. Edge cases

| Tình huống | Hành vi |
|------------|---------|
| `max_turns = 0` | `max(1, 0) = 1` -> at least 1 turn |
| `max_turns = None` | Unlimited -> dangerous |
| Exception giữa loop trước max_turns | Propagate up, không raise MaxTurnsExceeded |
| User cancel | Cancel exception, không count turn |
| Tool error -> retry -> retry -> ... | Mỗi retry là 1 turn -> max_turns will catch |

---

## 11. `continue_pending` vs `submit_message`

```python
# submit_message -> new user message, fresh count
async for ev in engine.submit_message("..."):
    ...

# continue_pending -> không append user message, count tiếp turn
async for ev in engine.continue_pending(max_turns=50):
    ...
```

Khi `MaxTurnsExceeded` raise, `_messages` đã có pending tool_result (nếu loop dừng giữa tool exec) -> `continue_pending` tiếp.

---

## 12. Recommendation

| Use case | max_turns |
|----------|-----------|
| Dev/debug | 5-10 |
| Interactive chat (1 user) | 15-25 |
| Coding task tự động | 25-50 |
| Research deep task | 50-100 |
| Coordinator orchestration | 200+ |
| Production stable | profile + set 80th percentile |

---

## 13. Mental model

```
                  Lượt user
              +---------------+
              | user message  |
              +-------+-------+
                      |
              +-------v-------+
              |  Turn 1       | <-- model call + tools
              +-------+-------+
                      |
              +-------v-------+
              |  Turn 2       |
              +-------+-------+
                      |
                  ... ...
                      |
              +-------v-------+
              |  Turn N       | <-- N == max_turns ?
              +-------+-------+
                      |
              raise MaxTurnsExceeded
                      |
              caller decides:
              - stop (user-visible)
              - continue_pending with extended cap
```

---

## Related

- [openharness-run-query-internals](./openharness-run-query-internals.md) -- raise location
- [openharness-queryengine-anatomy](./openharness-queryengine-anatomy.md) -- set_max_turns
- [openclaw-timeouts](./openclaw-timeouts.md) -- OC timeout vs OH max_turns
- [comparison](./comparison.md) -- OC vs OH

---

## Source pins

- `oh/src/openharness/engine/query_engine.py:36` -- default `max_turns: int | None = 8`
- `oh/src/openharness/engine/query_engine.py:113-115` -- set_max_turns
- `oh/src/openharness/engine/query.py:129-134` -- MaxTurnsExceeded
- `oh/src/openharness/engine/query.py:152` -- QueryContext default 200
