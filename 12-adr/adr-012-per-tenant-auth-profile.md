# ADR-012 -- Per-Tenant Auth Profile

## Status

Accepted (OC). Optional in OH.

## Context

Multi-tenant SaaS: each tenant has own LLM budget, API key, possibly different provider.

Options:

A. Shared API key (simple, no isolation)
B. Per-tenant key in DB (rotation needs DB write)
C. Per-tenant key in env var, named profile (env-managed)

## Decision

**Use named "auth profiles" with env-var references. Agent config references profile by name.**

```yaml
authProfiles:
    - name: acme-anthropic
      provider: anthropic
      apiKey: { env: ACME_ANTHROPIC_KEY }
      endpoint: { env: ACME_ANTHROPIC_ENDPOINT, default: "https://api.anthropic.com" }

agents:
    customer-bot:
        tenantId: tenant-acme
        authProfile: acme-anthropic
```

Profile resolved at session start. Includes API key, endpoint, optional headers.

## Consequences

### Positive

- Each tenant compromised key = blast radius 1 tenant
- Cost attribution per tenant clear
- Rotation: update env var + reload, no code change
- Auditable: log profile name (not key) when call made
- Multi-region: profile per region

### Negative

- More env vars to manage
- Init-time profile resolution (cost ~few ms)
- Profile config can drift if many tenants

### Mitigation

- Generate profile config from tenant DB at deploy
- Validate all profiles at startup

## Failover

Auth profile can chain:

```yaml
authProfiles:
    - name: prod-primary
      provider: anthropic
      apiKey: { env: ANTHROPIC_KEY }
    - name: prod-fallback
      provider: openai
      apiKey: { env: OPENAI_KEY }

agents:
    bot:
        authProfile: prod-primary
        failover: [prod-fallback]
```

When primary fails (rate limit, server error), runtime switches to fallback profile.

## Alternatives considered

- **Single shared key**: blast radius huge. Rejected.
- **Key in DB**: rotation needs DB UPDATE per change. Slower. Acceptable for some.
- **Vault per-secret**: more secure, more setup. Use for high-security tenants.

## Source pins

- `oc/src/auth/profile.ts`
- See [chapter 7 openclaw-auth-profiles](../07-models-providers/openclaw-auth-profiles.md)
