# Concept -- Governance

> **TL;DR**
>
> Governance = control plane bao quanh agent runtime. Includes: **permissions** (what tool can be called), **approval flows** (human-in-loop for high-risk), **audit** (record what happened), **observability** (live metrics), **secret handling** (don't log keys), **injection defense** (don't execute tool output as instruction). Governance protect 3 things: users (privacy / safety), business (compliance / cost), system (security / integrity).

---

## 1. Three protectees

### USERS

- Don't leak their data to another user
- Don't send personal info to LLM if not consented
- Don't execute action they didn't approve

### BUSINESS

- Don't violate GDPR / HIPAA / SOC2
- Don't spend $10K/day on rogue tool call
- Don't expose API keys to logs

### SYSTEM

- Don't allow tool to write `/etc/`
- Don't run arbitrary `rm -rf`
- Don't be hijacked via prompt injection

---

## 2. Layers of governance

```
+---------------------------+
| Layer 5: Audit            |   record everything
+---------------------------+
| Layer 4: Approval         |   user confirm risky
+---------------------------+
| Layer 3: Runtime policy   |   reject by ctx + args
+---------------------------+
| Layer 2: Agent config     |   per-agent allow list
+---------------------------+
| Layer 1: Plugin manifest  |   global allow list
+---------------------------+
```

Defense in depth. Bypass 1 layer, still 4 more.

---

## 3. What needs governance

| Surface | Risk | Govern by |
|---------|------|-----------|
| Tool call | Side effect (write, send, delete) | Policy + approval + audit |
| LLM call | Cost, sensitive prompt | Rate limit + auth profile + audit |
| Memory write | Data persistence | Permission + audit |
| File read | Sensitive paths | Path guard + audit |
| External request | Data exfil, prompt injection | Allowlist + content scan |

---

## 4. Governance vs Security

Security = prevent attack. Governance = control behavior + record.

Overlap large. Governance includes security + compliance + cost + audit.

---

## 5. OC vs OH posture

| Aspect | OC | OH |
|--------|----|-----|
| Permission layers | 5 (manifest + agent + runtime + approval + hook) | 2 (path guard + permission mode) |
| Hook surfaces | 8 | 2 (PRE / POST tool) |
| Audit | Built-in, per-tenant | Manual / DIY |
| Secret rotation | Auth profile env-ref | DIY |
| Approval UI | Built-in (CLI + channel-specific) | DIY |

OC = enterprise governance. OH = developer trust + minimal guard.

---

## 6. Cost dimension

Governance includes cost:

- Per-tenant rate limit
- Per-agent token cap
- Per-tool exec timeout
- Per-session max turn

Without -> 1 bad prompt = $1000.

---

## 7. Trust boundary

Where to draw the trust line:

| Trust level | Examples |
|-------------|----------|
| Untrusted | Internet, user input, tool output (URLs) |
| Semi-trusted | Authenticated user input, MCP servers |
| Trusted | Gateway config, plugin manifest, code |
| Highly trusted | Auth profile secrets, OS itself |

Data crossing trust boundary -> sanitize.

---

## 8. Compliance map

| Compliance | Implication |
|------------|-------------|
| GDPR | Right to delete tenant data; data residency; consent log |
| HIPAA | Audit access to PHI; encrypt in transit + rest |
| SOC2 | Audit log integrity; access control; incident response |
| PCI-DSS | No card data in logs; isolate PCI scope |

Governance enable compliance.

---

## 9. Pattern phai theo

### PATTERN -- Defense in depth

Multi-layer. 1 bypass != game over.

### PATTERN -- Default deny

Tool not in allow list -> deny. Don't default allow.

### PATTERN -- Audit everything material

Tool call, model call, memory change, config reload.

### PATTERN -- Secrets out of band

Env var, vault. Never config file or log.

---

## 10. Anti-pattern

> WARNING -- "Trust the model":
>
> Model can be hijacked. Don't let it bypass governance.

> WARNING -- All-or-nothing permission:
>
> Either tool allowed or not. Granular: allow `read` but not `write`.

> WARNING -- Govern at code review only:
>
> Code review can miss. Runtime layer too.

---

## 11. Related

- [permission-model](./permission-model.md)
- [openharness-permission-modes](./openharness-permission-modes.md)
- [hook-surfaces](./hook-surfaces.md)
- [audit-and-observability](./audit-and-observability.md)
- [chapter 4 openclaw-trusted-policy](../04-tool-management/openclaw-trusted-policy.md)
