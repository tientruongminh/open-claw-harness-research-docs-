# Secret & Credential Handling

> **TL;DR**
>
> Secrets (API keys, tokens, passwords) must: (1) never be in config files / git, (2) never logged, (3) loaded via env var or secret manager, (4) rotated periodically, (5) scoped per tenant / agent, (6) cleared from memory after use when possible. Both OC and OH source secrets from env via reference (`{env: ANTHROPIC_API_KEY}`). Beyond loading, runtime must redact secrets from logs, audit, error messages.

---

## 1. Where secrets appear

| Surface | Secret type |
|---------|------------|
| LLM API call | `Authorization: Bearer <key>` |
| Tool external API | Various OAuth / API key |
| Database connection | Username / password |
| Webhook signing | Shared secret |
| Channel adapters | Bot tokens (Telegram, Slack, ...) |

Multiple secrets per deployment.

---

## 2. Sources

### Bad

```yaml
# config.yaml committed to git
anthropic_api_key: "sk-abc123..."   # NEVER
```

### OK

```yaml
authProfiles:
    - name: prod
      apiKey: { env: ANTHROPIC_API_KEY }
```

Env var ref. Value at runtime.

### Better

```yaml
authProfiles:
    - name: prod
      apiKey: { vault: "secret/llm/prod#api_key" }
```

External secret manager (HashiCorp Vault, AWS Secrets Manager, K8s Secret).

---

## 3. Loading secrets

```python
import os

def resolve_secret(ref):
    if isinstance(ref, str):
        return ref   # literal (only for tests)
    if "env" in ref:
        v = os.environ.get(ref["env"])
        if not v:
            raise ValueError(f"Missing env: {ref['env']}")
        return v
    if "vault" in ref:
        return vault_client.read(ref["vault"])
    raise ValueError(f"Unknown secret source: {ref}")
```

Fail fast on missing.

---

## 4. Redaction in logs

```python
SECRET_KEYS = {"api_key", "password", "token", "secret", "authorization"}

def redact_args(args: dict) -> dict:
    return {
        k: ("[REDACTED]" if k.lower() in SECRET_KEYS else v)
        for k, v in args.items()
    }
```

Apply before logging tool args, model args, etc.

---

## 5. Redaction depth

Args can be nested:

```python
def redact_deep(obj):
    if isinstance(obj, dict):
        return {
            k: ("[REDACTED]" if _is_secret_key(k) else redact_deep(v))
            for k, v in obj.items()
        }
    if isinstance(obj, list):
        return [redact_deep(x) for x in obj]
    if isinstance(obj, str) and _looks_like_secret(obj):
        return "[REDACTED]"
    return obj

def _looks_like_secret(s):
    # heuristic: long random-looking string
    return len(s) > 32 and not s.isdigit() and s.isalnum()
```

Walk all nested. Catch by key name + value pattern.

---

## 6. Error messages

```python
try:
    result = requests.post(url, headers={"Authorization": f"Bearer {key}"})
except Exception as e:
    logger.error(f"API call failed: {e}")   # exception may include url + headers!
```

Many HTTP libraries include headers in exception. Redact before log.

```python
def safe_str(exc):
    msg = str(exc)
    for s in known_secrets:
        msg = msg.replace(s, "[REDACTED]")
    return msg
```

---

## 7. Memory clearing

Python doesn't give explicit secret memory clearing (GC at unknown time). But:

- Avoid keeping secret in long-lived global
- Pass through, don't cache
- Use `secrets.token_hex` for short-lived tokens

For paranoid: `ctypes` to zero memory, but rarely worth it.

---

## 8. Secret rotation

Periodically (90 days standard):

```bash
1. Generate new secret (e.g., Anthropic console)
2. Update env var on deployment
3. Restart / hot-reload
4. Revoke old secret
```

OC auth profiles support load-time read. Hot reload triggers new value.

OH = restart process.

---

## 9. Per-tenant secret

Each tenant has own LLM key:

```yaml
authProfiles:
    - name: acme-anthropic
      tenantId: tenant-acme
      apiKey: { env: ACME_ANTHROPIC_KEY }
    - name: globex-anthropic
      tenantId: tenant-globex
      apiKey: { env: GLOBEX_ANTHROPIC_KEY }
```

Tenant compromised -> only own key revoked. Other tenants safe.

---

## 10. Audit secret access

```
ts: ...
event: "secret_access"
secret_ref: "authProfile.prod.apiKey"
accessor: "AnthropicRuntime"
session_id: "..."
```

Don't log value. Log access.

Detect anomalous secret reads.

---

## 11. Secret in agent prompt?

```python
system_prompt = f"""
You have access to the API key {API_KEY}.   # NEVER
Use it for...
"""
```

Bad: model can leak in response. Even chain-of-thought.

OK: tool encapsulates secret:

```python
class CallApiTool(BaseTool):
    def __init__(self):
        self._api_key = get_secret("API_KEY")

    async def execute(self, args, ctx):
        # use self._api_key, never expose
        return ToolResult(output="...")
```

Tool internal. Not in prompt.

---

## 12. Channel adapter secrets

Telegram bot token, Slack signing secret. Same pattern:

```yaml
plugins:
    telegram:
        botToken: { env: TELEGRAM_BOT_TOKEN }
    slack:
        signingSecret: { env: SLACK_SIGNING_SECRET }
```

Plugin reads. Never logs.

---

## 13. Test secrets

```python
# unit tests
TEST_API_KEY = "test-key-do-not-use"

# integration tests with mock
mock_anthropic = Mock()
mock_anthropic.messages.create.return_value = mock_response
```

Don't use real keys in test. Mock LLM.

---

## 14. Compliance

| Cert | Requirement |
|------|------------|
| PCI-DSS | No card data in any system, even logs |
| HIPAA | PHI encrypted at rest + transit, audit |
| GDPR | Personal data process consent, delete on request |
| SOC2 | Access control, audit, encryption |

Secret handling = critical for all.

---

## 15. Pattern phai theo

### PATTERN -- Env var or vault, never inline

Config files committable. No secrets in git.

### PATTERN -- Redact at all log points

Before write. Defense.

### PATTERN -- Per-tenant scoping

Blast radius = 1 tenant max.

### PATTERN -- Rotate on schedule

Automated reminder + process.

### PATTERN -- Audit access

Detect anomaly.

---

## 16. Anti-pattern

> WARNING -- Print secret in dev / log:
>
> `print(f"Using key: {key}")` -> Git history forever. Don't.

> WARNING -- Secret in env name in error:
>
> Better: `print("Failed to load secret")` without name.

> WARNING -- Single global key:
>
> 1 leak = all tenants compromised.

> WARNING -- No rotation:
>
> Stolen key still works 5 years later.

> WARNING -- Inject secret into system prompt:
>
> Model can echo. Use tool encapsulation.

---

## 17. Related

- [audit-and-observability](./audit-and-observability.md)
- [chapter 7 openclaw-auth-profiles](../07-models-providers/openclaw-auth-profiles.md)
- [chapter 9 multi-tenant-routing](../09-gateway-channels/multi-tenant-routing.md)

---

## Source pins

- `oc/docs/security/secrets.md`
- `oh/src/auth.py`
