# ADR-016 -- Default Deny in Permission Model

## Status

Accepted.

## Context

When new tool added or new agent created, what's the default permission?

A. Default allow: agent can use any tool. Risk: leak by accident.
B. Default deny: agent allowlist only. Risk: agent missing tool, harder to develop.

## Decision

**Default deny. Every (agent, tool) pair requires explicit allow.**

```yaml
agents:
    customer-bot:
        contracts:
            tools:
                required: [search_customer, send_email]
                optional: [refund_order]
                # everything else implicitly denied
```

Tool registered in plugin -> available globally. Agent contracts opt-in.

## Consequences

### Positive

- Adding tool doesn't grant to all agents
- Forces author to think: who needs this?
- Security audit easier (allowlist visible)
- Least-privilege principle

### Negative

- Friction: new agent needs config
- Easy to forget tool, fail at runtime
- Test agent vs prod agent often differ -> issues

### Mitigation

- Templates for common agent types ("readonly-research-bot", "destructive-admin-bot")
- Lint rule: if agent has no tools, warn
- Audit log: log denied tool calls, helpful for dev

## Alternatives considered

- **Default allow**: simple. Risk: send_email leaks to research agent. Rejected.
- **Default by tool category (read vs write)**: still risky. Rejected.

## OH simpler

OH uses 3 modes (DEFAULT, PLAN, FULL_AUTO). No per-tool allowlist.

For multi-tenant prod: too coarse. Add allowlist via wrapper.

For dev CLI: 3 modes sufficient.

## Approval flow integration

For tools that requireApproval:

```yaml
contracts:
    tools:
        required: [refund_order]
        approval:
            refund_order:
                level: admin
                message: "Refund ${amount}?"
```

Tool allowed but always need approval. Layered.

## Source pins

- `oc/src/agents/contracts.ts`
- See [chapter 10 permission-model](../10-governance-hooks/permission-model.md)
