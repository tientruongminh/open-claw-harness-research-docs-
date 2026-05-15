# Comparison -- Governance & Hooks

> **TL;DR**
>
> Both share **layered governance** philosophy nhung implementation diverge: OC = enterprise-grade (5 permission layers, 8 hook surfaces, plugin-isolated, multi-tenant audit, approval flows built-in, sandboxing options L1-L3); OH = developer-friendly (3 permission modes, 6 hook events, in-process, path guards only, manual audit). OC for production multi-tenant. OH for CLI / dev. Hybrid possible via DIY.

---

## 1. Side-by-side

| Aspect | OpenClaw | OpenHarness |
|--------|----------|-------------|
| Permission layers | 5 (manifest, agent, runtime, approval, hook) | 2 (mode + path guard) |
| Permission granularity | Per-call dynamic | Per-tool category |
| Permission decision shape | allow/deny/mutate/approve | allow/deny only |
| Hook events | 8 | 6 |
| Hook isolation | Plugin process | In-process |
| Hook signature | `(event) -> decision` | `(event, payload) -> dict\|None` |
| Approval flow | Built-in, multi-channel | Terminal prompt only |
| Approval levels | self / peer / admin / OOB | Single (terminal y/n) |
| Sandbox | L1 (path) + L2 (process) + L3 (container) | L1 (path) only |
| Per-tenant | Built-in | Manual |
| Audit format | Structured, built-in | DIY via hook |
| Secret loading | Vault / env / file | Env only |
| Secret rotation | Hot-reload | Restart |
| Injection defense | Layered + capabilities filter | Prompt warning only |

---

## 2. Architecture diagram

OC:

```
Inbound -> Channel plugin
              |
              v
        +------------------+
        | Gateway          |
        |                  |
        |  +-Permission L1 (manifest)
        |  +-Permission L2 (agent contracts)
        |  +-Permission L3 (runtime policy)
        |  +-Approval flow
        |  +-Audit
        +------------------+
              |
              v
        Tool plugin (separate proc)
              |
              v
        Sandbox L2/L3
```

OH:

```
Inbound (CLI / app call)
        |
        v
    QueryEngine
        |
        v
    Permission Manager
       (mode + path guard)
        |
        v
    Tool (in-process)
```

---

## 3. Permission walkthrough

OC processes:

```
1. User msg via channel
2. Channel plugin -> Gateway
3. Hook: on_message_received  -> can mutate / deny
4. Loop -> model call
5. Model returns tool_use
6. Permission L1 (manifest) check
7. Permission L2 (agent contracts) check
8. Permission L3 (runtime policy) - all policies eval
9. If requireApproval -> approval flow -> wait
10. Hook: before_tool_call -> last veto
11. Sandbox sets up isolation
12. Tool exec
13. Hook: after_tool_call -> audit / metrics
14. Sandbox cleanup
15. Result back to loop
```

OH processes:

```
1. User msg to engine.submit_message()
2. Hook: USER_PROMPT_SUBMIT
3. Loop -> model call
4. Model returns tool_use
5. Permission mode check (DEFAULT / PLAN / FULL_AUTO)
6. Path guard check
7. If write/exec + DEFAULT mode -> ask user (terminal)
8. Hook: PRE_TOOL_USE -> can deny
9. Tool exec
10. Hook: POST_TOOL_USE -> audit
11. Result back to loop
```

OC = 15 steps. OH = 11 steps. OC more checkpoints.

---

## 4. Hook events compared

| Stage | OC event | OH event |
|-------|----------|----------|
| User msg arrive | on_message_received | USER_PROMPT_SUBMIT |
| Before model | before_model_call | (none) |
| After model | after_model_call | (none) |
| Before tool | before_tool_call | PRE_TOOL_USE |
| After tool | after_tool_call | POST_TOOL_USE |
| Before send out | before_message_send | (none) |
| Before compact | before_compaction | PRE_COMPACT |
| Notification | (none) | NOTIFICATION |
| Session end | after_session_end | STOP |

OC has model + send hooks. OH doesn't. OH has NOTIFICATION.

---

## 5. Approval flow compared

OC approval:

- Multiple levels (self / peer / admin)
- Multi-channel (Slack / Telegram / web)
- Async (futures, timeout)
- Audit both request + response
- Auto-approve rules
- Delegate fallback

OH approval:

- Terminal prompt only (y/n/always/never)
- Sync block
- Session-scoped `always`/`never`
- Programmatic override (`auto_approve_tools`)

OC = production. OH = dev CLI.

---

## 6. Audit compared

OC:

- Built-in structured audit
- Per-tenant log file / table
- Cost tracking + roll-up
- Metrics exporter (Prometheus)
- OTel trace integration
- Retention policy

OH:

- Manual via hooks (`POST_TOOL_USE`, `STOP`)
- JSONL by default
- No tenant scoping
- No built-in metrics
- DIY OTel

---

## 7. Sandbox compared

OC:

- L1 path guard
- L2 process isolation (user, rlimit)
- L3 container (Docker / firecracker)
- Network sandbox
- Per-tool configuration

OH:

- L1 path guard only
- Trust the OS
- Trust the user

---

## 8. Where they overlap

Both:

- Treat tool output as data (injection defense in prompt)
- Permission separate from tool code
- Hook system for cross-cutting
- Secret via env var
- Approval mechanism (different UX)

---

## 9. Hybrid pattern

Use OC for:

- Multi-tenant prod gateway
- Approval / audit infrastructure
- Sandbox L2-L3

Use OH-style for:

- Tool internal logic (simpler)
- CLI test harness
- Dev environment

Don't need OC for everything.

---

## 10. Migration: OH -> OC

If outgrow OH:

1. Adopt OC plugin SDK
2. Wrap existing OH tools as OC tools
3. Move secrets to vault
4. Add audit hook plugin
5. Add approval flow
6. Add multi-tenant
7. Add sandbox

Incremental. Each step independent value.

---

## 11. Pattern phai theo

### PATTERN -- Audit + metrics day-1

Don't bolt on later. Hooks ready from start.

### PATTERN -- Permission layered

Match OC's 5 layers or at least 3.

### PATTERN -- Sandbox match threat

Don't over / underengineer.

### PATTERN -- Approval async

Don't block process.

---

## 12. Anti-pattern

> WARNING -- Skip governance for MVP:
>
> Hard to retrofit. Bake in audit + hooks from day 1.

> WARNING -- OH for multi-tenant prod:
>
> Audit / sandbox missing. DIY = reinvent OC.

> WARNING -- OC for dev CLI:
>
> Overkill. Use OH or thin wrap.

---

## 13. Related

- [concept-governance](./concept-governance.md)
- [permission-model](./permission-model.md)
- [hook-surfaces](./hook-surfaces.md)
- [audit-and-observability](./audit-and-observability.md)
- [lessons-and-pitfalls](./lessons-and-pitfalls.md)
