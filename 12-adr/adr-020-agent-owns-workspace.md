# ADR-020 -- Agent Owns Workspace Directory

## Status

Accepted.

## Context

Agent operates on file system. Question: where?

Options:

A. Shared workspace for all agents (collisions)
B. Process CWD (depends on launch context)
C. Each agent has dedicated workspace (isolation)

## Decision

**Each agent has its own workspace directory. Tool operations resolve relative paths against workspace. No agent can write outside workspace by default.**

```yaml
agents:
    customer-bot:
        workspace: /var/data/agents/customer-bot/workspace
    research-bot:
        workspace: /var/data/agents/research-bot/workspace
```

`ToolExecutionContext.cwd = agent.workspace`.

`read_file("foo.txt")` -> resolves to `/var/data/agents/customer-bot/workspace/foo.txt`.

## Consequences

### Positive

- No cross-agent file pollution
- Clear ownership: agent's files
- Easy to GDPR-delete agent data (delete workspace dir)
- Workspace = clear scope for sandbox

### Negative

- Sharing data between agents requires deliberate copy
- Disk usage grows per agent
- Workspace permissions need setup

### Subdirectory layout

```
/var/data/agents/customer-bot/
├── workspace/           # tool ops
├── memory/             # MEMORY.md + slugs
├── sessions/           # JSONL transcripts
└── logs/               # audit, debug
```

Each subdir has its purpose. Workspace = tool scratch space.

### Multi-tenant nesting

```
/var/data/tenants/acme/agents/customer-bot/workspace/...
```

Tenant + agent separation.

## Alternatives considered

- **Shared workspace**: collision, security risk. Rejected.
- **Per-session workspace**: ephemeral, no learning across sessions. Some use cases OK.
- **No workspace (everything memory)**: not viable. Rejected.

## Path resolution

Absolute path: use as-is, subject to permission check.

Relative path: resolve against workspace.

`/tmp` and other "shared" paths: explicit allowlist via permission.

```python
def resolve_path(args_path, workspace):
    p = Path(args_path).expanduser()
    if p.is_absolute():
        if not is_permitted_absolute(p):
            raise PermissionDenied()
        return p
    return Path(workspace) / p
```

## Sub-agent workspace

Sub-agent inherits or gets own workspace:

```python
sub_workspace = parent_workspace / "sub-agents" / sub_id
```

Isolated from parent's main workspace. Files copied to parent on result return.

## Source pins

- `oc/src/agents/workspace.ts`
- See [chapter 8 openclaw-agent-identity](../08-multi-agent-sessions/openclaw-agent-identity.md)
