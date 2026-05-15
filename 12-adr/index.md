# ADR Index

> **TL;DR**
>
> 20 ADRs covering key architectural decisions in a harness. Each follows the format: Context, Decision, Consequences. Reference these when justifying design choices, reviewing PRs, or building your own harness. Pin to OC/OH source where applicable.

---

## ADR list

| ID | Title | Status |
|----|-------|--------|
| [001](./adr-001-pydantic-for-tool-args.md) | Pydantic for tool argument validation | Accepted |
| [002](./adr-002-toolresult-vs-exception.md) | ToolResult return vs exception throw | Accepted |
| [003](./adr-003-messages-source-of-truth.md) | `_messages` as in-process source of truth | Accepted |
| [004](./adr-004-jsonl-append-only.md) | Append-only JSONL transcript persistence | Accepted |
| [005](./adr-005-sanitize-at-api-boundary.md) | Sanitize messages at API boundary | Accepted |
| [006](./adr-006-reactive-vs-proactive-compaction.md) | Reactive vs proactive compaction | Mixed (both used) |
| [007](./adr-007-bootstrap-memory-md.md) | Bootstrap MEMORY.md injection | Accepted |
| [008](./adr-008-pure-prompt-builder.md) | Pure function for prompt assembly | Accepted |
| [009](./adr-009-stable-vs-volatile-prompt.md) | Stable head / volatile tail prompt layout | Accepted |
| [010](./adr-010-skill-pointer-not-content.md) | Skill metadata in prompt, content on-demand | Accepted |
| [011](./adr-011-provider-abstraction.md) | Runtime interface for provider abstraction | Accepted |
| [012](./adr-012-per-tenant-auth-profile.md) | Per-tenant auth profile | Accepted |
| [013](./adr-013-failover-chain.md) | Configurable failover chain | Accepted (OC) |
| [014](./adr-014-channel-as-plugin.md) | Channel as plugin | Accepted (OC) |
| [015](./adr-015-plugin-separate-process.md) | Plugin in separate process | Accepted (OC) |
| [016](./adr-016-default-deny-permission.md) | Default deny in permission model | Accepted |
| [017](./adr-017-hook-for-cross-cutting.md) | Hook system for cross-cutting concerns | Accepted |
| [018](./adr-018-tool-output-is-data.md) | Tool output treated as data, not instruction | Accepted |
| [019](./adr-019-max-turns-hard-cap.md) | Max turns hard cap | Accepted |
| [020](./adr-020-agent-owns-workspace.md) | Single agent owns its workspace directory | Accepted |

---

## How to use ADRs

- Read before adding a major feature
- Cite when reviewing PRs
- Update status when superseded
- Add new ADR for new decision (don't edit old, supersede)

---

## ADR format

Each ADR:

1. **Context** -- what problem / situation
2. **Decision** -- what we chose
3. **Consequences** -- positive + negative outcomes
4. **Alternatives considered** -- rejected options + why
5. **Status** -- Accepted / Superseded / Deprecated
