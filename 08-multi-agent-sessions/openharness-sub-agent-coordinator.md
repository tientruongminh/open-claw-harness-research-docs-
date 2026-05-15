# OpenHarness -- Sub-Agent Coordinator Pattern

> **TL;DR**
>
> `_build_coordinator_context_message` (`oh/src/openharness/engine/query_engine.py`) build context message that "coordinates" sub-agent task. Main agent emit coordinator message describing subtask -> sub QueryEngine spawn -> result returned to main. Pattern: coordinator decompose task into steps, each step = light sub-agent. Sequential. Each step result feeds next. Tach -> manageable complexity, focused prompts per step.

---

## 1. Pattern overview

```
Main agent:
  "User wants to build feature X"
  Step 1: design (spawn sub) -> design doc
  Step 2: code (spawn sub) -> code files
  Step 3: test (spawn sub) -> test results
  Step 4: compose (use results) -> final response to user
```

Each sub-agent focus 1 step. Main agent orchestrate.

---

## 2. Coordinator context message

```python
def _build_coordinator_context_message(parent_state, task):
    return {
        "role": "user",
        "content": f"""
Step task: {task}

Parent agent context summary:
{summarize(parent_state.messages[-10:])}

Active files in parent's workspace:
{list_active_files(parent_state)}

Inheritance:
- cwd: {parent_state.cwd}
- env: {parent_state.env}
""",
    }
```

Sub-agent receive context bundle. Light enough to fit prompt, rich enough to be useful.

---

## 3. Sub-engine spawn

```python
async def spawn_step(parent_engine, task, custom_prompt=None):
    sub_engine = QueryEngine(
        api_client=parent_engine.client,
        custom_prompt=custom_prompt or default_step_prompt,
        tool_registry=filtered_registry(parent_engine.tools),
        max_turns=5,
        cost_tracker=parent_engine.cost_tracker,  # accumulate to parent
    )

    coordinator_msg = _build_coordinator_context_message(parent_engine.state, task)
    sub_engine._messages.append(coordinator_msg)

    result = []
    async for event in sub_engine.submit_message(task):
        result.append(event)

    return result
```

Inherit client + cost tracker. Filter tools.

---

## 4. Filtered registry

```python
def filtered_registry(parent_registry, allowed):
    sub = ToolRegistry()
    for name in allowed:
        tool = parent_registry.get(name)
        if tool:
            sub.register(tool)
    return sub
```

Sub-agent see only allowed tools. Less surface = focus.

---

## 5. Step decomposition

Main agent prompt include guidance:

```
When user asks complex task, decompose:
1. design -- system architecture
2. code -- implementation
3. test -- verification

For each step, spawn coordinator sub-agent with focused prompt.
```

Main learn pattern. Decomposition via prompt engineering.

---

## 6. Sequential dependencies

Step 2 needs result of step 1:

```python
design_result = await spawn_step(engine, "design feature X")
code_result = await spawn_step(
    engine,
    f"implement based on design:\n{design_result}",
)
test_result = await spawn_step(
    engine,
    f"test implementation:\n{code_result}",
)
final = compose_response(design_result, code_result, test_result)
```

Result chaining. Manual but explicit.

---

## 7. Streaming to user

```python
async def coordinator_orchestrate(task):
    yield StreamEvent.thinking(f"Step 1: design")
    design = await spawn_step("design")
    yield StreamEvent.intermediate(design)

    yield StreamEvent.thinking(f"Step 2: code")
    code = await spawn_step(f"implement: {design}")
    yield StreamEvent.intermediate(code)

    yield StreamEvent.thinking(f"Step 3: test")
    test = await spawn_step(f"test: {code}")
    yield StreamEvent.intermediate(test)

    yield StreamEvent.complete(compose(design, code, test))
```

User see progress. Better UX than 1 long wait.

---

## 8. Cost accumulation

Sub-engine's cost tracker = parent's:

```python
sub_engine = QueryEngine(cost_tracker=parent.cost_tracker)
```

Each sub-call increment parent's running total.

---

## 9. Error in step

```python
try:
    design = await spawn_step("design")
except SubAgentError:
    # retry or fail
    yield StreamEvent.error("Design step failed")
```

Step fail = coordinator handle. Compose without that step or retry.

---

## 10. Recursion guard

```python
MAX_NESTING = 3

async def spawn_step(engine, task, depth=0):
    if depth >= MAX_NESTING:
        raise RecursionLimit()
    ...
```

Sub-agent shouldn't spawn unbounded. Cap.

---

## 11. Compare OC

OC formalize as `spawnSubAgent` API. OH coordinator pattern is **DIY** with QueryEngine reuse.

| | OH coordinator | OC sub-agent |
|-|----------------|--------------|
| API formality | Build with QueryEngine | spawnSubAgent() |
| Auto-isolation | Manual filter | Built-in |
| Hot reload | N/A | Possible |
| Streaming | Manual orchestrate | Built-in to spawn |

---

## 12. Pattern phai theo

### PATTERN -- 1 step, 1 sub-agent

Don't multi-task sub. Focused.

### PATTERN -- Result chain explicit

Pass step N result to step N+1.

### PATTERN -- Stream intermediate

User see progress.

### PATTERN -- Cap recursion

Hard limit on nesting.

---

## 13. Anti-pattern

> WARNING -- Sub-agent inherit all parent context:
>
> 50K context dragged into sub. Defeats purpose.

> WARNING -- Sub-agent spawn sub-agent unrelated:
>
> Should stay focused. Coordinator decompose, doesn't sub-coordinate.

> WARNING -- No max_turns:
>
> Sub run-on.

---

## 14. Related

- [concept-multi-agent](./concept-multi-agent.md)
- [openclaw-sub-agent-spawn](./openclaw-sub-agent-spawn.md)
- [openharness-swarm-pattern](./openharness-swarm-pattern.md)
- [chapter 3 openharness-queryengine-anatomy](../03-agent-loop/openharness-queryengine-anatomy.md)

---

## Source pins

- `oh/src/openharness/engine/query_engine.py` -- _build_coordinator_context_message
