# Anti-Pattern Index

> **TL;DR**
>
> 20 anti-patterns to avoid when building or evolving an agent harness. Each documents: what it is, why it's tempting, what breaks, the fix. Read before committing. Reference in PR reviews. Cross-link to ADRs for the "right way."

---

## Anti-pattern list

| # | Name | Severity |
|---|------|----------|
| [AP-01](./ap-01-mutable-shared-state-in-tools.md) | Mutable shared state in tools | High |
| [AP-02](./ap-02-tool-throws-to-loop.md) | Tool throws exception to loop | High |
| [AP-03](./ap-03-tool-returns-non-string.md) | Tool returns non-string output | Medium |
| [AP-04](./ap-04-permission-in-tool-code.md) | Permission check inside tool code | Medium |
| [AP-05](./ap-05-single-api-key-for-all-tenants.md) | Single API key for all tenants | High |
| [AP-06](./ap-06-inline-secret-in-config.md) | Inline secret in config / git | Critical |
| [AP-07](./ap-07-bootstrap-unbounded.md) | Bootstrap injection unbounded | High |
| [AP-08](./ap-08-time-in-stable-prompt-head.md) | Time / date in stable prompt head | Medium |
| [AP-09](./ap-09-tool-name-changes.md) | Tool name / description changes mid-deployment | High |
| [AP-10](./ap-10-no-max-turns-cap.md) | No max-turns cap | Critical |
| [AP-11](./ap-11-pair-invariant-broken.md) | Tool_use / tool_result pair broken | Critical |
| [AP-12](./ap-12-sync-approval-blocks-loop.md) | Synchronous approval blocks loop | High |
| [AP-13](./ap-13-hook-with-business-logic.md) | Hook with business logic | Medium |
| [AP-14](./ap-14-plugin-in-main-process.md) | Plugin code in main process | High |
| [AP-15](./ap-15-default-allow-permission.md) | Default allow permission | High |
| [AP-16](./ap-16-trust-tool-output-as-instruction.md) | Trust tool output as instruction | Critical |
| [AP-17](./ap-17-cross-tenant-shared-session.md) | Cross-tenant shared session | Critical |
| [AP-18](./ap-18-compaction-without-pair-safety.md) | Compaction without pair safety | Critical |
| [AP-19](./ap-19-no-audit-retention.md) | No audit retention policy | Medium |
| [AP-20](./ap-20-skip-sandbox-in-prod.md) | Skip sandbox in production | High |

---

## Severity legend

- **Critical**: Security, data loss, multi-tenant leak risk
- **High**: Reliability, cost overrun, hard-to-fix issue
- **Medium**: Maintenance burden, performance hit

---

## How to use

- Before coding: scan list for relevant
- During PR review: check for these
- In post-mortem: confirm anti-pattern caused incident
- New team member onboarding: read all

---

## Anti-pattern template

Each follows:

1. **What** -- the anti-pattern named
2. **Why it's tempting** -- looks reasonable
3. **What breaks** -- failure mode
4. **Example** -- concrete code
5. **Fix** -- alternative pattern
6. **Related ADR** -- the right approach
