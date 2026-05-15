# ADR-008 -- Pure Function for Prompt Assembly

## Status

Accepted.

## Context

System prompt assembly involves:

- Static base content
- Dynamic environment (cwd, date)
- Memory injection
- Tool list
- Agent identity

Could be a class with state, or a pure function with explicit inputs.

## Decision

**Implement prompt assembly as pure function. All inputs explicit. No side effects, no global reads.**

```python
def build_system_prompt(
    cwd: str | None = None,
    memory_content: str | None = None,
    custom_base: str | None = None,
    env: EnvironmentInfo | None = None,
) -> str:
    ...
```

No `os.environ` access, no `time.now()` (caller supplies via `env`), no file I/O.

## Consequences

### Positive

- Easy to unit test (snapshot test)
- Deterministic given inputs
- No hidden coupling
- Plugins / extensions can replace
- Cache-friendly (same inputs -> same output)

### Negative

- Caller must gather inputs (extra boilerplate)
- Cannot read latest memory at build time (must reload)

### Mitigation

- Caller helper: `gather_prompt_inputs(session) -> PromptInput`
- Make `gather_prompt_inputs` the impure layer

```python
def gather_prompt_inputs(session):
    return PromptInput(
        cwd=session.cwd,
        memory_content=load_memory(session.cwd),   # impure here
        env=get_env(),
    )

def build_system_prompt(inputs: PromptInput) -> str:
    return ...   # pure
```

Layered: impure gather + pure render.

## Alternatives considered

- **Class with internal state**: Harder to test. Mock state. Rejected.
- **Singleton with globals**: Same problem, worse. Rejected.

## Snapshot testing pattern

```python
def test_prompt(snapshot):
    inputs = PromptInput(cwd="/test", memory_content="key fact", env=fake_env())
    output = build_system_prompt(inputs)
    snapshot.assert_match(output)
```

Renders deterministic. Snapshot file in repo. CI detects drift.

## Source pins

- `oh/src/prompts/builder.py:build_system_prompt`
- `oc/src/prompts/build-agent-system-prompt.ts`
- See [chapter 6 openharness-build-system-prompt](../06-prompt-skills/openharness-build-system-prompt.md)
- See [chapter 6 openclaw-three-layer-assembly](../06-prompt-skills/openclaw-three-layer-assembly.md)
