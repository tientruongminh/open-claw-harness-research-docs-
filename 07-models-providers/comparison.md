# Models & Providers -- OC vs OH Comparison

> **TL;DR**
>
> OC built for **multi-provider failover**: formal Runtime interface, auth profile, model alias, plugin per provider, failover chain. OH built for **single-provider simplicity**: Anthropic SDK direct, env-based key, retry inside engine. Tradeoff: OC complex but resilient + multi-tenant ready; OH simple but Anthropic-locked. Borrow Runtime pattern when need multi-provider; borrow OH simplicity when 1 provider enough.

---

## 1. Bang so sanh

| Khia canh | OH | OC |
|-----------|-----|-----|
| Formal abstraction | No (Anthropic SDK direct) | YES (Runtime interface) |
| Default provider | Anthropic | Anthropic (config) |
| Multi-provider | Wrap manually | Native (plugin) |
| Failover | Retry only | Chain primary + fallback |
| Auth method | Env var | Named auth profile |
| Multi-tenant key | Wrap | Per-user profile native |
| Model alias | No (DIY) | YES |
| Provider quirk handling | Engine code | Runtime per provider |
| Pricing tracking | `CostTracker` simple | Per-profile per-agent |
| Streaming format | Anthropic SSE assumed | Normalized ModelEvent |
| Tool spec format | Anthropic | Per-runtime convert |
| Capability advertise | Implicit | Explicit capabilities() |
| Provider plugin | No | YES |
| Test infrastructure | Mock api_client | Mock Runtime |

---

## 2. Architecture diff

### OH

```
+--------------+
| QueryEngine  |
|  - messages  |
|  - api_client|       <- AsyncAnthropic
+--------------+
        |
        v
+--------------+
| Anthropic    |
|    SDK       |
+--------------+
```

Direct dependency.

### OC

```
+--------------+
| Loop / Agent |
+--------------+
        |
        v
+--------------+
| Runtime if   |
+--------------+
        |
        v
+--------------+----------+--------------+
| Anthropic    | OpenAI   | Bedrock      |
| Runtime      | Runtime  | Runtime      |
+--------------+----------+--------------+
        |          |             |
        v          v             v
   Anthropic    OpenAI       AWS SDK
     SDK         SDK
```

Pluggable per provider.

---

## 3. Failover

### OH

Retry same provider only:

```python
for attempt in range(3):
    try:
        return await client.messages.create(...)
    except RateLimitError:
        await sleep(2 ** attempt)
```

### OC

Chain across providers:

```yaml
modelChain:
    primary: anthropic
    fallback:
        - bedrock
        - openai
```

Each fallback diff provider, diff key. Failover = swap runtime+auth.

---

## 4. Multi-tenant

### OH

User wraps:

```python
def get_client_for_user(user_id):
    key = lookup_key(user_id)
    return AsyncAnthropic(api_key=key)
```

Hand-roll.

### OC

Native auth profile per user:

```yaml
authProfiles:
    user-${USER_ID}:
        provider: anthropic
        api_key: ${USER_KEY}    # resolve runtime
```

Quota / cost / privacy isolated.

---

## 5. Model alias

### OH

Manual:

```python
MODEL = {"smart": "claude-3-5-sonnet-20241022"}
engine = QueryEngine(model=MODEL["smart"])
```

### OC

Built-in:

```yaml
modelAliases:
    smart: claude-3-5-sonnet-20241022
```

Agent code: `model: smart`.

---

## 6. Capabilities

### OH

Implicit. Engine assume Anthropic features (caching, tools).

If swap to OpenAI -> code rewrite.

### OC

Explicit:

```typescript
runtime.capabilities() -> {
    supportsCaching: bool,
    supportsParallelTools: bool,
    contextWindow: int,
    ...
}
```

Loop check before use.

---

## 7. Pricing

### OH

`CostTracker` track tokens. Pricing constant hard-coded.

### OC

Per-runtime pricing:

```typescript
class AnthropicRuntime {
    pricing = { input: 3.0, output: 15.0, cached: 0.3 }
}
class BedrockRuntime {
    pricing = { input: 3.0, output: 15.0, cached: null }   // no cache
}
```

Aggregate per profile, agent, user, org.

---

## 8. Streaming

### OH

Consume Anthropic SSE directly:

```python
async for chunk in stream:
    if chunk.type == "content_block_delta": ...
```

Engine code knows Anthropic shape.

### OC

Runtime normalize to ModelEvent:

```typescript
async for event of runtime.stream(input):
    if event.type == "text_delta": ...
```

Engine code provider-agnostic.

---

## 9. Token bound

### OH

`_bounded_completion_tokens`:

```python
return min(max_tokens, context_window // 4, 8000)
```

Conservative.

### OC

Runtime advertise capability:

```typescript
runtime.capabilities().maxOutputTokens   // 8192 for Sonnet
```

Loop check against this.

Similar logic, different layering.

---

## 10. When to use which?

### OH (simplicity)

- 1 provider (Anthropic)
- 1 user
- Local dev / CLI
- Iteration speed > production reliability
- No tenant isolation
- Cost not critical

### OC (production)

- Multi-provider (failover, BYO key)
- Multi-tenant
- Production reliability SLO
- Cost critical (cache discipline matter)
- Plugin ecosystem
- Audit / observability

---

## 11. Hybrid (Amoiq)

For Amoiq server backend:

| Borrow OH | Borrow OC |
|-----------|-----------|
| Engine dependency injection | Runtime interface |
| `_bounded_completion_tokens` | Capabilities advertise |
| `_is_prompt_too_long_error` patterns | Auth profile multi-tenant |
| Reactive compaction fallback | Proactive compaction + failover |
| Pure cost tracker simple | Per-profile cost tracking |

Build hybrid:
- Multi-provider Runtime (OC-style)
- Per-tenant auth profile (OC)
- Reactive compaction safety net (OH)
- Output cap + budget (both)
- Capabilities check (OC)

---

## 12. Pattern -- shared

Both:
- Cap output tokens
- Async streaming
- Tool spec conversion
- Error handling

These are universal.

---

## 13. Pattern -- different

OC has, OH doesn't:
- Runtime interface
- Failover chain
- Auth profile
- Model alias
- Provider plugin
- Capabilities advertise

These accumulate with scale.

---

## 14. Related

- All notes in 07-models-providers/
- [chapter 3 openharness-queryengine-anatomy](../03-agent-loop/openharness-queryengine-anatomy.md)
- [chapter 11 minimal-harness](../11-rebuild-blueprint/minimal-harness-300-loc.md) -- minimal approach

---

## Source pins

- All sub-notes
- `oc/docs/concepts/agent-runtimes.md`
- `oh/src/openharness/engine/query_engine.py`
