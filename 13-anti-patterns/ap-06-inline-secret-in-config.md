# AP-06 -- Inline Secret in Config / Git

**Severity**: Critical

## What

API key, password, or token written directly in config file or code, then committed to git.

```yaml
# config.yaml -- in git
anthropic_api_key: "sk-ant-xyz..."   # NEVER
```

```python
# api.py
ANTHROPIC_KEY = "sk-ant-xyz..."   # NEVER
```

## Why it's tempting

- "I'll commit it just for now"
- "It's a test key"
- "We'll rotate later"
- "Repo is private"

## What breaks

- Git history retains the secret forever (even after deletion)
- Public repo = world-readable secret = automatic abuse
- Private repo + GitHub breach (rare but happens) = exposed
- Audit / SOC2 fails
- Compliance: HIPAA / PCI-DSS = automatic violation
- Bots scrape GitHub for `sk-` patterns within minutes

## Real-world

GitHub scans every push. Public exposure = auto-disable. Anthropic CSM emails you.

Within hours: bot uses your key, spends $10K. You pay (until support reverses).

## Fix

Load from env var or secret manager:

```yaml
# config.yaml -- in git, value via ref
authProfiles:
    prod:
        apiKey: { env: ANTHROPIC_KEY }
```

```bash
# .env -- NOT in git, .gitignore
ANTHROPIC_KEY=sk-ant-xyz...
```

```python
import os
api_key = os.environ["ANTHROPIC_KEY"]
```

Or better, secret manager:

```yaml
authProfiles:
    prod:
        apiKey: { vault: "secret/prod/anthropic#api_key" }
```

```python
api_key = vault_client.read("secret/prod/anthropic")["api_key"]
```

## If already committed

1. Rotate the secret IMMEDIATELY (revoke + create new)
2. Remove from current code/config
3. Use `git filter-repo` to scrub history (recommend force-push)
4. Notify team to re-clone
5. Audit who has the old version
6. Post-mortem

## Pre-commit hook

```yaml
# .pre-commit-config.yaml
- repo: https://github.com/gitleaks/gitleaks
  hooks:
    - id: gitleaks
```

Detects secrets pre-commit. Blocks accidental push.

## Related ADR

- [ADR-012 per-tenant auth profile](../12-adr/adr-012-per-tenant-auth-profile.md)

## Source pins

- See [chapter 10 secret-and-credential-handling](../10-governance-hooks/secret-and-credential-handling.md)
