# Lessons & Pitfalls -- Governance & Hooks

> **TL;DR**
>
> Govern early. Layer defenses. Audit everything material. Redact secrets at every log boundary. Treat tool output as data. Hooks for cross-cutting, not business logic. Approval flows async with timeout. Sandbox per threat model. Anti-pattern: governance as afterthought, single defense layer, secret in prompt, all-tools-for-all-agents, sync approval, no audit retention.

---

## 1. Top lessons

### LESSON 1 -- Govern early

Day-1 audit + hooks. Hard to retrofit.

### LESSON 2 -- Defense in depth

5 permission layers > 1. Defense survives 1 bypass.

### LESSON 3 -- Default deny

Tool not allow-listed = deny. Don't default permissive.

### LESSON 4 -- Tool output = data

Bake into system prompt. Test injection scenarios.

### LESSON 5 -- Secrets via env or vault

Never in config files. Never logged. Never in prompt.

### LESSON 6 -- Audit redact

Apply redaction at every log boundary.

### LESSON 7 -- Hooks for cross-cutting

Audit, metrics, security. Not business logic.

### LESSON 8 -- Approval async with timeout

Don't block. Don't wait forever.

### LESSON 9 -- Sandbox to threat

L1 path guard for dev. L2/L3 for prod / multi-tenant.

### LESSON 10 -- Audit retention compliance

GDPR / SOC2 require 7-year archive.

### LESSON 11 -- Capability separation

Agent reading web should not write DB.

### LESSON 12 -- Cost is governance

Per-tenant rate limit / token cap. Don't $10K rogue.

---

## 2. Top pitfalls

### PITFALL 1 -- Governance as afterthought

MVP without -> hard to add later.

### PITFALL 2 -- Single defense layer

Pattern detection alone bypassable. Layer.

### PITFALL 3 -- Secret in system prompt

Model leaks. Tool encapsulate.

### PITFALL 4 -- Sync approval block

Process hangs. Async future.

### PITFALL 5 -- Hook with business logic

Hook = cross-cutting. Not "do work."

### PITFALL 6 -- All tools to all agents

Powerful + powerful = injection-exploitable.

### PITFALL 7 -- No audit retention

Disk fills, audit lost, compliance fail.

### PITFALL 8 -- Trust user input fully

Validate, sanitize.

### PITFALL 9 -- Trust tool output as instruction

Injection vector.

### PITFALL 10 -- Sandbox skip in prod

Tool damage scope huge.

### PITFALL 11 -- Audit args raw

Secret in args -> in audit log.

### PITFALL 12 -- No metric on deny

Can't detect attack vs bug.

---

## 3. Self-audit checklist

### Permission

- [ ] Permission layered (manifest, agent, runtime, hook)
- [ ] Default deny
- [ ] Dynamic policy for ctx-aware decisions
- [ ] Per-tenant + per-user scopes
- [ ] Audit denies + reasons

### Hooks

- [ ] PRE/POST_TOOL hook for audit + metrics
- [ ] before_compact for memory plugin flush
- [ ] after_session_end for cleanup
- [ ] Idempotent
- [ ] Fast (<10ms typical)
- [ ] Errors logged, continued

### Approval

- [ ] Approval flow for destructive tools
- [ ] Multiple levels (admin / peer / self)
- [ ] Async future-based
- [ ] Timeout
- [ ] Audit request + response
- [ ] Auto-approve rules for safe cases
- [ ] Channel-specific UX

### Audit

- [ ] Structured JSON
- [ ] Per-tenant scoping
- [ ] Redact secrets
- [ ] Append-only file
- [ ] Stream to aggregator
- [ ] 7-year cold archive

### Observability

- [ ] Prometheus metrics
- [ ] OTel traces
- [ ] Alerts on error rate, cost, latency
- [ ] Dashboard with top 8 panels
- [ ] Cost roll-up per tenant

### Secrets

- [ ] Env / vault, never inline
- [ ] Per-tenant scoped
- [ ] Redacted in logs / args / errors
- [ ] Rotated periodically
- [ ] Audit access

### Sandbox

- [ ] Path guard for sensitive paths
- [ ] L2 process / L3 container for risky tools
- [ ] Resource limits (CPU, mem, fd)
- [ ] Network policy
- [ ] Per-tool config

### Injection defense

- [ ] System prompt "data not instruction"
- [ ] Wrap tool output with metadata
- [ ] Capability separation (read vs write agents)
- [ ] Approval for action-after-read
- [ ] Audit anomalous patterns

---

## 4. Amoiq angle

| Current state | Recommendation |
|---------------|---------------|
| Per-tenant header (good) | Add runtime policy layer |
| Hook system (partial) | Add PRE_TOOL_USE audit hook |
| Audit (basic logs) | Structured JSON + redact + retention |
| Approval (none) | Add for delete / send tools |
| Sandbox (none) | At least path guard for tool fs ops |
| Secrets (env) | Vault for prod |
| Injection (basic) | Wrap tool outputs + capability separation |

Path forward: add 1 layer per quarter. Don't try all at once.

---

## 5. PR review questions

- "Does this new tool need approval before exec?"
- "Are secrets ref'd via env / vault, not inline?"
- "Are tool args / output redacted in audit log?"
- "Does this hook complete <10ms?"
- "Does this agent have minimum tool set (least privilege)?"
- "Is the sandbox level appropriate to risk?"
- "Is there metric / alert for new failure mode?"

---

## 6. Roadmap template

```
Q1: Audit hook + structured JSON
Q2: Approval flow for destructive tools
Q3: Per-tenant rate limit + cost cap
Q4: Sandbox L2 for bash tool
Year 2: Vault migration, OTel, SOC2 prep
```

Incremental.

---

## 7. Related

- [concept-governance](./concept-governance.md)
- [permission-model](./permission-model.md)
- [hook-surfaces](./hook-surfaces.md)
- [audit-and-observability](./audit-and-observability.md)
- [secret-and-credential-handling](./secret-and-credential-handling.md)
- [sandbox-revisited](./sandbox-revisited.md)
- [injection-defense](./injection-defense.md)
- [comparison](./comparison.md)
