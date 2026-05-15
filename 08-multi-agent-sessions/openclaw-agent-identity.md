# OpenClaw -- Agent Identity

> **TL;DR**
>
> Agent identity = compose of (id, AGENTS.md, SOUL.md, prompt mode, model alias, auth profile, tools, workspace, bindings). All "permanent" across sessions for that agent. Stored in OC config per agent. Identity persistent qua daily reset, idle timeout -- chi prompt build moi.

---

## 1. Identity fields

```yaml
agent:
    id: customer-bot
    displayName: "Customer Support Bot"

    identity:
        files: [AGENTS.md, SOUL.md, IDENTITY.md]
        promptMode: full

    capabilities:
        modelChain:
            primary:
                model: smart
                runtime: anthropic
                authProfile: prod
        modelAliases:
            smart: claude-3-5-sonnet
            fast: claude-3-5-haiku

    tools:
        plugins: [customer-tools, knowledge-base]
        contracts:
            tools:
                required: [search_kb, lookup_account]
                optional: [send_email]
                denied: [delete_account]

    workspace:
        root: /workspaces/customer
        sandbox: enabled

    bindings:
        - channel: telegram
          peer: "@customer-bot"
        - channel: web
          peer: "customer-widget"

    sandbox:
        mode: docker
        scope: workspace
```

Many concerns -> 1 agent definition.

---

## 2. Identity vs Session

| Identity | Session |
|----------|---------|
| Permanent | Temporary (daily / idle reset) |
| Configured | Created on demand |
| Per agent | Per agent + peer + user |
| File-based | In memory + JSONL |

Edit identity (config) -> next session use updated.

---

## 3. Identity files merge

`identity.files` listed -> merged into system prompt sequence:

```
1. AGENTS.md content
2. SOUL.md content
3. IDENTITY.md content
```

Order matters (later overrides? prepends? OC convention: concat in order, top-level later cumulative).

---

## 4. Capabilities scope identity

`tools.contracts` = "what this agent CAN do".

`capabilities.modelChain` = "what model this agent uses".

`workspace.root` = "what data it owns".

Identity = persona + capability fence.

---

## 5. Test agent identity

```typescript
test("customer-bot has search_kb tool", () => {
    const agent = loadAgent("customer-bot");
    expect(agent.tools).toContain("search_kb");
    expect(agent.tools).not.toContain("delete_account");
});

test("customer-bot identity loads AGENTS.md", () => {
    const prompt = buildPromptFor(agent);
    expect(prompt).toContain(readFile("AGENTS.md"));
});
```

---

## 6. Identity drift over time

Iterate:
- Week 1: agent good at billing, bad at tech
- Week 2: edit AGENTS.md to include tech rules
- Week 3: tune SOUL.md tone

Each edit version-controlled. Identity evolve like code.

---

## 7. Multi-environment

```yaml
# config/agent-customer-bot.yaml
agent:
    id: customer-bot
    capabilities:
        modelChain:
            primary:
                authProfile: ${ENV}-anthropic   # prod-anthropic, staging-anthropic
```

Per-env override profile, model, ...

---

## 8. Identity as artifact

Treat agent config as code:

- Git version control
- PR review per change
- CI test (load, validate, smoke run)
- Snapshot test prompt

---

## 9. So sanh OH

OH no "identity" concept. Engine = 1 agent. Customize via:

```python
engine = QueryEngine(
    custom_prompt=...,
    tool_registry=...,
    model=...,
)
```

Equivalent to OC identity but inline in code. Less ceremony, less feature.

---

## 10. Pattern phai theo

### PATTERN -- Identity as config

Not code. Editable without redeploy.

### PATTERN -- Per-env override

Same identity, different auth/model per stage.

### PATTERN -- Snapshot test

Catch drift.

---

## 11. Anti-pattern

> WARNING -- Identity scattered:
>
> Some in code, some in config. Hard to audit.

> WARNING -- Identity coupled to channel:
>
> 1 identity per channel = redundant config. Bindings list channel.

> WARNING -- Identity changes silent:
>
> No PR, no snapshot. Bug introduced unnoticed.

---

## 12. Related

- [concept-multi-agent](./concept-multi-agent.md)
- [openclaw-agent-binding](./openclaw-agent-binding.md)
- [openclaw-session-lifecycle](./openclaw-session-lifecycle.md)
- [chapter 6 openclaw-bootstrap-files](../06-prompt-skills/openclaw-bootstrap-files.md)

---

## Source pins

- `oc/docs/concepts/agent.md`
- `oc/docs/concepts/multi-agent.md`
