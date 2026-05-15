# OpenClaw -- Auth Profiles

> **TL;DR**
>
> Auth profile = **named credentials bundle**: api_key/secret/endpoint/region/org cho 1 provider. Agent reference auth profile by name (vd `prod-anthropic`), khong hard-code credentials. Tach -> multi-tenant safe (per-user profile), failover ban-cau (chain profile), secret rotation easy (replace profile content, agents unchanged).

---

## 1. Structure

```yaml
authProfiles:
    prod-anthropic:
        provider: anthropic
        api_key: ${ANTHROPIC_PROD_KEY}      # env var ref
        endpoint: https://api.anthropic.com

    prod-bedrock:
        provider: bedrock
        access_key_id: ${AWS_ACCESS_KEY_ID}
        secret_access_key: ${AWS_SECRET_ACCESS_KEY}
        region: us-east-1

    user-${USER_ID}:
        provider: anthropic
        api_key: ${USER_KEY}                # late-binding per session

    codex-local:
        provider: codex
        endpoint: http://localhost:8000
        # no key needed for local
```

---

## 2. Resolve at session start

```yaml
agent:
    id: customer-bot
    authProfile: prod-anthropic     # static
```

Or per-session:

```yaml
agent:
    id: customer-bot
    authProfile: "user-${sessionUserId}"   # dynamic
```

Gateway resolve `${sessionUserId}` -> look up profile -> use credentials.

---

## 3. Per-user benefits

| Benefit | Detail |
|---------|--------|
| Quota isolation | Each user's API key has own rate limit |
| Cost attribution | Per-user billing |
| Privacy | User's prompt not in shared aggregate |
| Sub-tenant isolation | Org's key used for their employees |
| BYOK (bring-your-own-key) | User provides key, OC stores reference |

---

## 4. Secret rotation

Old way: hard-coded key in code -> rotation = redeploy.

Auth profile way:

```yaml
prod-anthropic:
    api_key: ${ANTHROPIC_PROD_KEY}     # env, not file content
```

Rotate: change env var, restart -> agents unchanged.

Or version profiles:

```yaml
prod-anthropic-v1: ...
prod-anthropic-v2: ...   # new key

agent:
    authProfile: prod-anthropic-v2     # cutover
```

Old profile retained for replay / audit.

---

## 5. Failover chain reference profile

```yaml
agent:
    modelChain:
        primary:
            runtime: anthropic
            authProfile: prod-anthropic
            model: claude-3-5-sonnet
        fallback:
            - runtime: bedrock
              authProfile: prod-bedrock        # different profile
              model: anthropic.claude-3-5-sonnet
            - runtime: openai
              authProfile: prod-openai
              model: gpt-4-turbo
```

Each fallback has own auth (independent rate limit, key).

---

## 6. Env-driven config

Profiles use env vars for secret:

```bash
export ANTHROPIC_PROD_KEY=sk-ant-...
export AWS_ACCESS_KEY_ID=...
```

Gateway start -> load config -> substitute env -> hold in memory.

**Never** write keys to disk in plain. Use secret manager (AWS Secrets, Vault) -> envs from manager.

---

## 7. Profile metadata

Beyond credentials:

```yaml
prod-anthropic:
    provider: anthropic
    api_key: ${KEY}
    endpoint: https://api.anthropic.com
    timeout: 30s
    maxRetries: 3
    rateLimit:
        rpm: 100        # requests per minute cap
        tpm: 50000      # tokens per minute cap
```

Tune behavior per profile. Different user -> different limits.

---

## 8. Multi-region

```yaml
prod-anthropic-us:
    provider: anthropic
    api_key: ${KEY}
    endpoint: https://api.anthropic.com    # US default

prod-anthropic-eu:
    provider: anthropic
    api_key: ${KEY}
    endpoint: https://api-eu.anthropic.com  # EU region (if available)
```

Per-user / per-tenant region for compliance.

---

## 9. Logging / audit

Profile name in log:

```
[req-123] agent=customer-bot profile=prod-anthropic model=claude-3-5-sonnet
```

Helps diagnose:
- Which profile fail
- Which profile incur cost
- Quota usage per profile

---

## 10. So sanh OH

OH typically env var direct:

```bash
export ANTHROPIC_API_KEY=...
```

Code:

```python
client = AsyncAnthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
```

1 profile implicit. No multi-profile / multi-tenant built-in.

User wants multi-tenant -> wrap manually.

---

## 11. Pattern phai theo

### PATTERN -- Named profiles

Reference by name in agent config. Easy swap.

### PATTERN -- Env for secret

Never inline key. Env or secret manager.

### PATTERN -- Per-user (when multi-tenant)

Quota / privacy isolation.

### PATTERN -- Version profiles

Cutover smooth without downtime.

---

## 12. Anti-pattern

> WARNING -- Key in config file (no env):
>
> Leak risk via git or backup.

> WARNING -- Single profile multi-tenant:
>
> 1 user's burst quota = block everyone.

> WARNING -- Sticky profile assignment:
>
> User assigned profile A at signup. Forever stuck even after profile A deprecated. Use late-binding.

> WARNING -- Hot reload profile mid-session:
>
> Session uses key v1; you change to v2 mid-call -> partial state. Drain sessions first.

---

## 13. Related

- [concept-model-vs-provider](./concept-model-vs-provider.md)
- [openclaw-runtime-architecture](./openclaw-runtime-architecture.md)
- [openclaw-model-failover](./openclaw-model-failover.md)
- [chapter 9 multi-tenant-gateway](../09-gateway-channels/multi-tenant-routing.md)
- [chapter 10 audit-and-observability](../10-governance-hooks/audit-and-observability.md)

---

## Source pins

- `oc/docs/concepts/agent-runtimes.md` -- auth profile section
- `oc/docs/concepts/agent.md` -- agent.authProfile field
