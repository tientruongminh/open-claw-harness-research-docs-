# AP-15 -- Default Allow Permission

**Severity**: High

## What

When new agent or new tool added, default behavior is "allow." Must opt-out to deny.

```yaml
# config.yaml
agents:
    research-bot:
        # no contracts -> implicit "all tools allowed"
```

Tool `delete_database` added globally -> research-bot can call it. Surprise.

## Why it's tempting

- Easy onboarding for new agents
- Less config friction
- "Add tools later if needed"

## What breaks

- Tool sprawl: adding tool grants to all agents
- Research-bot gets `send_email`, accidentally emails customers
- Read-only agent gets `delete_*`, deletes by mistake
- Security audit fails (can't trace least-privilege)
- Injection attacks amplify (capabilities cascade)

## Example failure

Engineer adds `delete_user_data` tool for admin use. Forgets to gate. Research-bot (no contracts) can invoke. Prompt injection in research data tricks it -> deletes user.

## Fix

Default deny. Explicit allow list per agent:

```yaml
agents:
    research-bot:
        contracts:
            tools:
                required: [search_web, read_file, summarize_text]
                # everything else implicitly denied
    
    admin-bot:
        contracts:
            tools:
                required: [search_users, deactivate_user]
                approval:
                    deactivate_user:
                        level: admin
                        message: "Deactivate user ${user_id}?"
```

New tool added: no agent automatically gets it. Must opt-in.

## Tooling support

Linter:

```python
def validate_agent_config(agent):
    if not agent.contracts.tools.required:
        warn(f"agent {agent.id} has no tool contracts -- denying all tools")
        # default to []
```

Audit:

```bash
$ openclaw agent inspect research-bot
Tools available:
  - search_web (required)
  - read_file (required)
  - summarize_text (required)
Tools globally registered: 50
Tools allowed: 3 (6%)
```

Visibility into surface area.

## When OK

- Trusted development environment
- Single-agent CLI (use OH mode flags instead)
- Internal admin tool with vetted users

Multi-tenant prod: always default deny.

## Templates

Common agent types:

```yaml
templates:
    readonly-bot:
        contracts:
            tools:
                required: [search_*, read_*, list_*]
    
    research-bot:
        extends: readonly-bot
        contracts:
            tools:
                required: [search_web]
    
    admin-bot:
        contracts:
            tools:
                required: [all destructive ops]
                approval: { each: required }
```

New agent picks template. Default deny per template.

## Related ADR

- [ADR-016 default deny permission](../12-adr/adr-016-default-deny-permission.md)

## Source pins

- See [chapter 10 permission-model](../10-governance-hooks/permission-model.md)
- See [chapter 4 openclaw-trusted-policy](../04-tool-management/openclaw-trusted-policy.md)
