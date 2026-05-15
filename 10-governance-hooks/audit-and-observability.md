# Audit & Observability

> **TL;DR**
>
> Audit = "what happened?" record. Observability = "what's happening?" live insight. Both essential cho production. 3 signal types: **logs** (structured, searchable), **metrics** (numeric, aggregatable), **traces** (causal chain across turns). 4 audit events: user input, model call, tool call, memory mutation. Pattern enable debug, compliance, billing, abuse detection.

---

## 1. Three signals

### Logs

Structured JSON lines:

```json
{"ts": "...", "level": "INFO", "tenant": "acme", "user": "alice", "msg": "tool_call", "tool": "send_email"}
```

Searchable via Elasticsearch / Loki.

### Metrics

Numeric, aggregated:

```
counter:   tool_call_total{tool="send_email", success="true"} = 142
histogram: tool_duration_ms{tool="send_email"} = p50:50 p95:200 p99:1000
gauge:     active_sessions = 23
```

Prometheus / DataDog.

### Traces

Causal chain across events:

```
turn_span (sessionId, turnId)
├── model_call_span
│   └── tool_call_span (send_email)
│       └── http_request_span (to mailgun)
└── memory_write_span
```

OpenTelemetry. Visual in Jaeger / Tempo.

---

## 2. Four audit events

| Event | What captured |
|-------|---------------|
| User input | ts, user, tenant, channel, text |
| Model call | ts, model, tokens, cost, latency |
| Tool call | ts, tool, args, result.is_error, duration |
| Memory mutation | ts, file, before_size, after_size, op |

Every state change = audit row.

---

## 3. Audit log schema

```jsonl
{
  "ts": "2025-01-15T10:23:45Z",
  "session_id": "sess-abc",
  "tenant_id": "acme",
  "agent_id": "customer-bot",
  "user_id": "alice",
  "kind": "tool_call",
  "tool": "send_email",
  "args_redacted": {"to": "[REDACTED]", "subject": "Welcome"},
  "result_is_error": false,
  "duration_ms": 234,
  "cost_usd": 0.0001,
  "correlation_id": "req-xyz"
}
```

Redact sensitive args. Keep correlation_id for tracing.

---

## 4. Where to write audit

Production:

1. **Local file** (JSONL) -- immediate, durable
2. **Stream to log aggregator** (Fluentd / Vector -> ES / S3)
3. **Backup to S3** (long-term, GDPR retention)
4. **Index in DB** (for queries) -- optional

Don't skip step 1. Local file = source of truth.

---

## 5. Audit retention

```yaml
retention:
    hot: 30 days   # fast query
    warm: 90 days  # slower query
    cold: 7 years  # archive only (compliance)
```

GDPR / SOX / financial laws may require 7 years.

---

## 6. Audit integrity

Audit log = evidence. Tampering risk.

- Append-only file (chmod 0444 after rotate)
- Cryptographic hash chain (each entry's hash includes prev hash)
- Periodic backup to immutable storage (S3 with object lock)

For SOC2 audits.

---

## 7. Metrics dimensions

Tag carefully:

```
tool_call_total{
    tool="send_email",
    tenant="acme",
    agent="customer-bot",
    success="true"
}
```

Don't tag with user_id (cardinality explosion). Use logs for per-user.

---

## 8. Key metrics

```
agent.sessions.active{tenant, agent}
agent.tokens.input{model, tenant}
agent.tokens.output{model, tenant}
agent.cost_usd{model, tenant}
agent.tool_duration_ms{tool, success}
agent.tool_calls_total{tool, success}
agent.model_latency_ms{model}
agent.compactions_total{trigger}
agent.errors_total{type}
```

Dashboards + alerts on these.

---

## 9. Trace spans

```python
async def run_turn(...):
    with tracer.span("turn") as turn_span:
        turn_span.set_attribute("session_id", session_id)

        with tracer.span("model_call") as mc:
            mc.set_attribute("model", model)
            response = await llm.stream(...)
            mc.set_attribute("input_tokens", response.input_tokens)

        for tool_call in response.tool_uses:
            with tracer.span("tool_call") as tc:
                tc.set_attribute("tool", tool_call.name)
                result = await dispatch(tool_call)
                tc.set_attribute("error", result.is_error)
```

OTel spans nested = causal tree.

---

## 10. Alerts

Trigger on:

```yaml
alerts:
    high_error_rate:
        condition: "rate(tool_call_total{success='false'}[5m]) > 0.1"
        page: oncall

    cost_spike:
        condition: "sum(agent.cost_usd) / sum(agent.cost_usd offset 1h) > 5"
        page: oncall

    session_pile_up:
        condition: "agent.sessions.active > 1000"
        page: oncall

    p99_latency:
        condition: "p99(model.latency_ms) > 10000"
        warning: slack
```

Catch issues before customers complain.

---

## 11. Audit query examples

```sql
-- last 1h tool failures
SELECT * FROM audit
WHERE kind = 'tool_call' AND result_is_error = true
  AND ts > now() - INTERVAL '1 hour'
ORDER BY ts DESC LIMIT 100;

-- cost by tenant this month
SELECT tenant_id, SUM(cost_usd) AS total
FROM audit
WHERE ts >= date_trunc('month', now())
GROUP BY tenant_id
ORDER BY total DESC;

-- most-called tool
SELECT tool, COUNT(*) AS calls
FROM audit WHERE kind = 'tool_call' AND ts > now() - INTERVAL '1 day'
GROUP BY tool ORDER BY calls DESC;
```

Operational + product insights.

---

## 12. Observability dashboard

Recommended panels:

1. Active sessions (timeseries)
2. Tokens / cost (timeseries, per tenant)
3. Tool calls rate + success (bar)
4. p50/p95/p99 latency (timeseries)
5. Compactions / sec (counter)
6. Errors by type (table)
7. Slowest tools (table)
8. Top tenants by cost (table)

---

## 13. OC vs OH

OC builds in:
- Per-tenant audit
- Built-in audit format
- Prometheus exporter
- OTel hooks

OH = DIY:
- Use hooks to write audit
- Wire Prometheus yourself
- OTel via 3rd party lib

OC ready. OH flexible.

---

## 14. Pattern phai theo

### PATTERN -- Audit every state change

Tool, model, memory. No exception.

### PATTERN -- Redact PII

`to=alice@x.com` -> `to=[REDACTED]`. Hash separately if need.

### PATTERN -- Correlation ID across signals

Same ID in log + metric label + trace. Cross-reference.

### PATTERN -- Sample wisely

100% audit. Sample traces (1-5%). Metrics rolled up.

---

## 15. Anti-pattern

> WARNING -- Audit in critical path:
>
> Sync write to slow DB. Use async / buffered.

> WARNING -- Log args raw:
>
> User SSN in args -> in log. Redact.

> WARNING -- No retention policy:
>
> Disk fills. Audit lost.

> WARNING -- Metrics with user_id label:
>
> Cardinality explosion. Use logs.

---

## 16. Related

- [hook-surfaces](./hook-surfaces.md)
- [secret-and-credential-handling](./secret-and-credential-handling.md)
- [chapter 9 multi-tenant-routing](../09-gateway-channels/multi-tenant-routing.md)
- [chapter 9 admin-cli-and-runtime](../09-gateway-channels/admin-cli-and-runtime.md)

---

## Source pins

- `oc/docs/observability/audit.md`
- `oc/docs/observability/metrics.md`
