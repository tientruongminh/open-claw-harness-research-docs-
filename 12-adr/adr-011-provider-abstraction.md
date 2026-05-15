# ADR-011 -- Runtime Interface for Provider Abstraction

## Status

Accepted.

## Context

LLM providers (Anthropic, OpenAI, Bedrock, Azure) differ:

- API URL, auth method
- Message shape
- Streaming protocol
- Tool spec format
- Error types
- Token pricing

Coupling the agent loop to one SDK = vendor lock-in.

## Decision

**Define a `Runtime` interface. Each provider implements. Loop uses interface only.**

```python
class Runtime(ABC):
    @abstractmethod
    async def stream(self, system, messages, tools) -> AsyncIterator[ModelEvent]: ...
    
    @abstractmethod
    def capabilities(self) -> Capabilities: ...
    
    @abstractmethod
    def estimate_tokens(self, messages) -> int: ...


class AnthropicRuntime(Runtime): ...
class OpenAIRuntime(Runtime): ...
class BedrockRuntime(Runtime): ...
```

Loop never imports `anthropic` or `openai` SDK directly.

## Consequences

### Positive

- Swap provider without touching loop
- A/B test models across providers
- Failover chain enabled
- Easier to mock for tests

### Negative

- Each provider adapter ~150 LOC
- Normalize event shape requires effort
- Different providers have different feature sets (capabilities matter)

### Capability advertising

```python
class Capabilities:
    max_context: int           # window in tokens
    supports_tools: bool
    supports_streaming: bool
    supports_prompt_cache: bool
    supports_vision: bool
    price_per_input_1k_tokens: float
    price_per_output_1k_tokens: float
```

Loop checks capabilities before using feature.

## Alternatives considered

- **Direct SDK coupling**: simpler. Vendor lock. Rejected.
- **HTTP-only abstraction**: each provider has different shape. Still need adapter. Rejected.

## OH compromise

OH directly couples `AsyncAnthropic`. For OpenAI: wrap with `OpenAIAnthropicCompat` shim.

Works but: not true abstraction. ADR aspirational. Recommend refactor.

## Source pins

- `oc/src/runtime/base.ts`
- `oc/src/runtime/anthropic.ts`
- `oc/src/runtime/openai.ts`
- See [chapter 7 provider-abstraction-pattern](../07-models-providers/provider-abstraction-pattern.md)
