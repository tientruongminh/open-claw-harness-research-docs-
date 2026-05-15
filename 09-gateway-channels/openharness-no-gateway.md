# OpenHarness Has No Gateway

> **TL;DR**
>
> OH = single-process library / CLI. No gateway, no daemon, no plugins. The user's process **is** the runtime. No multi-channel, no multi-tenant, no hot reload, no remote admin. Tradeoff: zero infrastructure, zero ops burden, but no production-scale multi-user deployment without DIY framework wrap.

---

## 1. OH process model

```
user types: openharness "do the thing"

   |
   v
+----------------------+
| openharness CLI proc |
|                      |
| - load config        |
| - new QueryEngine()  |
| - submit_message     |
| - print stream       |
| - exit               |
+----------------------+
```

Process owns everything. Exits when done.

---

## 2. Embed in app

```python
from openharness import QueryEngine

engine = QueryEngine(...)
response = await engine.submit_message("...")
```

App owns engine. App = quasi-gateway (handle channel, route, persist).

---

## 3. What OH lacks (vs OC)

| Feature | OH | OC |
|---------|----|----|
| Daemon process | No | Yes |
| Hot reload | No | Yes |
| Multi-channel | Manual | Built-in |
| Multi-tenant | Manual | Built-in |
| Plugin system | No | Yes |
| Admin CLI | No | Yes |
| Audit log per tenant | No | Yes |
| Cost roll-up | Single-user | Per-tenant |

---

## 4. DIY framework

Most OH deployments wrap in something:

```python
# api server example
from fastapi import FastAPI
from openharness import QueryEngine

app = FastAPI()

@app.post("/chat")
async def chat(req: ChatRequest):
    engine = get_engine_for_user(req.user_id)
    response_text = ""
    async for event in engine.submit_message_stream(req.text):
        if event.type == "text_delta":
            response_text += event.text
    return {"response": response_text}

def get_engine_for_user(user_id):
    if user_id not in engines:
        engines[user_id] = QueryEngine(
            session_id=user_id,
            ...,
        )
    return engines[user_id]
```

App becomes gateway. Owns:
- User -> session mapping
- Engine pooling
- Cost tracking
- Auth
- Audit

---

## 5. Pros of no-gateway model

| Pro | Why |
|-----|-----|
| Zero infra | No daemon to deploy / monitor |
| Simple debug | Single process, attach debugger |
| Easy embed | Drop in any Python app |
| No port / socket | No firewall config |
| Test friendly | Spin up engine, mock client, done |

---

## 6. Cons

| Con | Why |
|-----|-----|
| No hot reload | Code change -> restart app |
| Single-user typical | Multi-user requires custom orchestration |
| No multi-channel | Wire each channel yourself |
| Manual cost tracking | App-level instrumentation |
| Local-state-only | Process dies = active state gone (if not persisted) |

---

## 7. When OH suffices

| Use case | OH OK? |
|----------|--------|
| Single dev's terminal | Yes |
| CLI tool for ops | Yes |
| Embedded in app, 1 user / session | Yes |
| SaaS multi-tenant | DIY wrap |
| Multi-channel inbound | DIY wrap |
| Hot reload required | No |

---

## 8. When OC needed instead

- 100+ users on shared install
- 3+ channels (Telegram + Slack + Web)
- Plugin ecosystem (community add-ons)
- Hot reload (zero-downtime updates)
- Cost / audit by tenant
- Failover across providers

---

## 9. Hybrid: OH + Custom Gateway

Some teams:

```
+--------+
| Custom |   (FastAPI / Flask / Node)
| App    |
+----+---+
     |
     v   spawn / dispatch
+----+--------+
| OH engines  |   (one per user / session)
+-------------+
```

App = lightweight gateway. OH = engine.

Works for simple multi-tenant. But:
- Reinvent session management
- Reinvent admin
- Reinvent plugin loading

At some point, just use OC.

---

## 10. Pattern phai theo

### PATTERN -- OH for local / embedded

CLI, single-user, embed-in-tool.

### PATTERN -- OC for production multi-user

Anything customer-facing at scale.

### PATTERN -- DIY wrap consciously

If wrap OH, document what you're owning. Don't pretend it's a gateway.

---

## 11. Anti-pattern

> WARNING -- Deploy OH as web service for 100 users without wrap:
>
> 1 process, 1 thread, 1 LLM key, 1 audit file. Catastrophe.

> WARNING -- Wrap OH then call yourself a gateway:
>
> You're DIY'd. Document fully. Risk of OC mid-build pivot.

> WARNING -- Use OH for multi-channel:
>
> Each channel needs its own auth, lifecycle, format. OH not designed for it.

---

## 12. Related

- [concept-gateway](./concept-gateway.md)
- [chapter 2 openharness-tour](../02-overview/openharness-tour.md)
- [chapter 8 openclaw-session-lifecycle](../08-multi-agent-sessions/openclaw-session-lifecycle.md)

---

## Source pins

- `oh/README.md`
- `oh/src/QueryEngine.py`
