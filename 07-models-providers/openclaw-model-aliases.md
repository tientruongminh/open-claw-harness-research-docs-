# OpenClaw -- Model Aliases

> **TL;DR**
>
> Model alias = local name (`smart`, `fast`, `long`) tro toi exact model version (`claude-3-5-sonnet-20241022`). Agent code reference alias, harness resolve. Goal: (1) code doi model khong sua nhieu cho; (2) consistent alias across agent; (3) version bump qua config; (4) team agreement on what "smart" means. Pattern small but big lever for maintenance.

---

## 1. Config

```yaml
modelAliases:
    smart: claude-3-5-sonnet-20241022
    fast: claude-3-5-haiku-20241022
    long: claude-3-opus-20240229
    coder: claude-3-5-sonnet-20241022      # alias of alias OK
    creative: claude-3-5-opus-20241229
```

---

## 2. Usage

Agent / tool / config:

```typescript
api.chat({ model: "smart" });        # alias
```

Or direct:

```typescript
api.chat({ model: "claude-3-5-sonnet-20241022" });   # exact
```

Resolution: alias -> exact at runtime.

---

## 3. Per-agent override

```yaml
agent:
    id: customer-bot
    modelAliases:
        smart: claude-3-5-sonnet-20241022     # different per agent

    modelChain:
        primary:
            model: smart       # uses agent's smart
```

Each agent has own alias map. Default inherit from global.

---

## 4. Benefits

| Goal | How |
|------|-----|
| Version bump | Change alias mapping, redeploy. Agent code unchanged |
| Cost optimize | Map `fast` to cheaper model per agent profile |
| A/B test | Swap alias for half of users |
| Team agreement | "smart" = team consensus on what to use |

---

## 5. Anti-alias

OK to NOT use alias when:

- Pinning specific version (compliance, reproducibility)
- 1-off experiment

```yaml
agent:
    modelChain:
        primary:
            model: claude-3-5-sonnet-20241022      # exact, intentionally
```

---

## 6. Resolution

```
1. config has "smart"
2. lookup agent.modelAliases["smart"] -> "claude-3-5-sonnet-20241022"
3. lookup runtime by provider -> AnthropicRuntime
4. instantiate runtime with auth profile
5. runtime call API with model="claude-3-5-sonnet-20241022"
```

Resolution at session start, cached for session.

---

## 7. Tool spec impact

Tool list send to API: same regardless of model (tool spec is model-agnostic).

So alias swap mid-session in theory possible. But model behavior differ -> avoid mid-session swap.

---

## 8. Version bump strategy

```
Week 1: alias smart -> claude-3-5-sonnet-20240620
Week 2: New version released claude-3-5-sonnet-20241022
Week 3: Test internally with `smart-test -> claude-3-5-sonnet-20241022`
Week 4: Cutover -> alias smart -> claude-3-5-sonnet-20241022
```

Pinning version (no alias) -> manual bump.
Aliasing -> centralized bump.

---

## 9. Multi-provider alias

```yaml
modelAliases:
    smart-primary: claude-3-5-sonnet
    smart-fallback: gpt-4-turbo

agent:
    modelChain:
        primary:
            runtime: anthropic
            model: smart-primary
        fallback:
            - runtime: openai
              model: smart-fallback
```

Alias differ per runtime. Resolve per-runtime.

---

## 10. So sanh OH

OH typically no alias mechanism:

```python
engine = QueryEngine(model="claude-3-5-sonnet-20241022")
```

Bump = code change. Or wrap config:

```python
MODEL_ALIAS = {"smart": "claude-3-5-sonnet-20241022"}
engine = QueryEngine(model=MODEL_ALIAS["smart"])
```

DIY at app level.

---

## 11. Pattern phai theo

### PATTERN -- Alias for non-pinned

Default alias for changeable. Exact for compliance-pinned.

### PATTERN -- Per-agent override

Agent specialize.

### PATTERN -- Document alias semantic

```yaml
# smart = "best quality, accept high cost"
# fast = "low latency, lower quality OK"
# long = "needs > 100K context"
```

Team align meaning.

---

## 12. Anti-pattern

> WARNING -- Alias of alias of alias:
>
> Hard to trace what "smart" means. Limit 1 level indirection.

> WARNING -- Alias change without warning:
>
> Users assume `smart` is what they expect. Document changes.

> WARNING -- Production alias mid-session swap:
>
> Behavior change mid-conversation = confusing user. Stable per session.

---

## 13. Related

- [concept-model-vs-provider](./concept-model-vs-provider.md)
- [openclaw-runtime-architecture](./openclaw-runtime-architecture.md)
- [openclaw-auth-profiles](./openclaw-auth-profiles.md)

---

## Source pins

- `oc/docs/concepts/agent.md` -- modelAliases field
- `oc/docs/concepts/system-prompt.md` -- alias in resolver
