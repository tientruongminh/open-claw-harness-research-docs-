# Concept -- Model vs Provider vs Runtime

> **TL;DR**
>
> **Model** = LLM thuc te (claude-3-5-sonnet, gpt-4-turbo). **Provider** = nha cung cap (Anthropic, OpenAI, local Ollama). **Runtime** = code wrap provider API thanh interface chung cho harness. **Auth profile** = key/secret/endpoint bound voi provider. Tach 4 khai niem nay = harness co the swap model/provider khong sua loop code, va failover khi 1 provider down.

---

## 1. 4 khai niem rieng

| | Model | Provider | Runtime | Auth profile |
|-|-------|----------|---------|--------------|
| What | LLM family + version | API hosted | Code adapter | Credentials + endpoint |
| Example | claude-3-5-sonnet | Anthropic | `AnthropicRuntime` | `{api_key: ..., endpoint: ...}` |
| Replaceable | Yes | Yes | Yes | Yes |
| Determine | User config | User config | Harness ships | User config |

---

## 2. Why split?

| Goal | Achieve by |
|------|------------|
| Swap model without sub code | Model = config |
| Failover | Multiple providers configured |
| Multi-tenant (each user own key) | Auth profile per user |
| Test against fake LLM | Mock runtime |

---

## 3. Mapping vidu

```
Model: claude-3-5-sonnet-20241022
Provider: Anthropic
Runtime: AnthropicRuntime
Auth profile: prod-anthropic
  - api_key: sk-ant-...
  - endpoint: https://api.anthropic.com
  - region: us-east-1
```

Same model, different provider:

```
Model: claude-3-5-sonnet-20241022
Provider: AWS Bedrock
Runtime: BedrockRuntime
Auth profile: aws-prod
  - access_key_id: ...
  - secret_key: ...
  - region: us-east-1
```

Model name same, provider/auth/runtime differ.

---

## 4. Runtime interface

```python
class BaseRuntime(ABC):
    @abstractmethod
    async def stream(self, messages, tools, ...) -> AsyncIterator[ModelEvent]: ...

    @abstractmethod
    def to_api_messages(self, conv_messages) -> list: ...

    @abstractmethod
    def parse_response(self, raw) -> AssistantMessage: ...
```

3 concerns: call API, format input, parse output.

Each provider has different API shape -> Runtime adapter normalizes to harness expectation.

---

## 5. Runtime ship voi harness

| Harness | Built-in runtime |
|---------|------------------|
| OC | Anthropic, OpenAI, Codex (local Anthropic-compat), Bedrock, Vertex |
| OH | Anthropic primary, OpenAI minimal, custom via subclass |

Add new provider = subclass `BaseRuntime` + register.

---

## 6. Model alias

`oc/docs/concepts/agent.md`:

```yaml
agent:
    modelAliases:
        smart: claude-3-5-sonnet
        fast: claude-3-5-haiku
        long: claude-3-opus
```

Agent code:

```typescript
api.chat({ model: "smart" });
```

Resolution: `smart` -> `claude-3-5-sonnet`. Allows swap without code change.

---

## 7. Auth profile -- multi-tenant

```yaml
authProfiles:
    user-alice:
        provider: anthropic
        api_key: ${ALICE_KEY}
    user-bob:
        provider: openai
        api_key: ${BOB_KEY}
        org_id: bob-org

agent:
    id: customer-bot
    authProfile: per-user      # resolves at session start
```

Each user uses own API key + own quota.

---

## 8. Failover chain

```yaml
agent:
    modelChain:
        primary:
            model: claude-3-5-sonnet
            provider: anthropic
            authProfile: prod-anthropic
        fallback:
            - model: claude-3-5-sonnet
              provider: bedrock
              authProfile: prod-aws
            - model: gpt-4-turbo
              provider: openai
              authProfile: prod-openai
```

Primary fail (rate limit, timeout) -> next fallback. Pre-configured, agent doesn't decide.

---

## 9. OH simple by comparison

OH typically:

```python
client = AsyncAnthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))
engine = QueryEngine(api_client=client, model="claude-3-5-sonnet")
```

1 client, 1 model. Failover = retry with backoff. No alternative provider built-in.

---

## 10. Pattern phai theo

### PATTERN -- Tach 4 khai niem

Don't conflate. Code abstraction.

### PATTERN -- Runtime per provider

Subclass for each. Test independently.

### PATTERN -- Alias for model

Insulate code from version bump.

---

## 11. Anti-pattern

> WARNING -- Hard-code model name in tool / loop:
>
> ```python
> if model == "claude-3-5-sonnet": ...  # ANTI
> ```
>
> Coupling. Use capabilities flag instead.

> WARNING -- Single auth profile for multi-tenant:
>
> Anthropic rate limit per key -> 1 user steal quota of all.

> WARNING -- Failover without backoff:
>
> Primary 500 -> immediate fallback -> fallback 500 -> chaos. Exponential retry first.

---

## 12. Related

- [openclaw-runtime-architecture](./openclaw-runtime-architecture.md)
- [openclaw-auth-profiles](./openclaw-auth-profiles.md)
- [openclaw-model-failover](./openclaw-model-failover.md)
- [openharness-api-client](./openharness-api-client.md)
- [provider-abstraction-pattern](./provider-abstraction-pattern.md)

---

## Source pins

- `oc/docs/concepts/agent-runtimes.md`
- `oc/docs/concepts/model-failover.md`
- `oh/src/openharness/engine/query_engine.py` -- api_client field
