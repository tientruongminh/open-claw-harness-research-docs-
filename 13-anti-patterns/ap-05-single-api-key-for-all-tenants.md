# AP-05 -- Single API Key for All Tenants

**Severity**: High

## What

One Anthropic/OpenAI API key for the whole gateway. All tenants share it.

```python
ANTHROPIC_KEY = "sk-ant-xyz..."

class GatewayClient:
    def __init__(self):
        self.client = AsyncAnthropic(api_key=ANTHROPIC_KEY)
```

## Why it's tempting

- Easy: one env var
- No tenant routing logic for keys
- Single bill

## What breaks

- Single key compromised = all tenants exposed
- Rate limit hit by one tenant = all blocked
- Cost attribution impossible (one bill)
- Rotation: must restart everyone at once
- Anthropic limits per-key throughput; all tenants share

## Example failure

Tenant A runs a runaway script, spends 1M tokens in 1 hour. Provider rate-limits the key. Tenant B's chat hangs.

Rotation: Anthropic CSM says "rotate this key immediately." Single restart impacts 100% of users.

## Fix

Per-tenant API key, named auth profile:

```yaml
authProfiles:
    acme-anthropic:
        provider: anthropic
        apiKey: { env: ACME_ANTHROPIC_KEY }
    globex-anthropic:
        provider: anthropic
        apiKey: { env: GLOBEX_ANTHROPIC_KEY }

tenants:
    acme:
        authProfile: acme-anthropic
    globex:
        authProfile: globex-anthropic
```

- Compromised key = 1 tenant blast radius
- Rate limit isolated
- Cost attribution direct
- Rotation per tenant

## When OK

- Single-tenant SaaS (you control all use)
- Internal tool, only your team
- Dev / staging environments

For multi-tenant production: never.

## Migration path

```
1. Add per-tenant env var
2. Code reads from tenant-specific
3. Fallback to shared key if per-tenant missing (transition)
4. Migrate tenants 1 by 1
5. Remove shared key
```

## Related ADR

- [ADR-012 per-tenant auth profile](../12-adr/adr-012-per-tenant-auth-profile.md)

## Source pins

- See [chapter 7 openclaw-auth-profiles](../07-models-providers/openclaw-auth-profiles.md)
- See [chapter 10 secret-and-credential-handling](../10-governance-hooks/secret-and-credential-handling.md)
