# Lessons & Pitfalls -- Gateway & Channels

> **TL;DR**
>
> Gateway = right answer cho production multi-tenant multi-channel. Plugins isolated process for crash safety. Hot reload requires drain. Channel = adapter, not business logic. Tenant ID validated every layer. Admin CLI day-1. OH no-gateway model OK cho local / embed but DIY wrap for production = reinvent, eventually adopt OC.

---

## 1. Top lessons

### LESSON 1 -- Gateway worth it for production

5+ user, 2+ channel, hot reload -> need gateway.

Solo dev / embed -> no.

### LESSON 2 -- Plugin in separate process

Crash = isolated. Worth the IPC cost (~5ms).

### LESSON 3 -- Hot reload requires drain

Don't kill in-flight. Drain + terminate + spawn.

### LESSON 4 -- Channel = thin adapter

Plugin: convert protocol <-> envelope. No business logic.

### LESSON 5 -- Tenant ID is data

Validate at every layer. Defense in depth.

### LESSON 6 -- Admin CLI day-1

Operators need to inspect, reload, debug. Don't bolt on later.

### LESSON 7 -- Capabilities published

Plugin advertise capabilities. Agent / gateway decide.

### LESSON 8 -- JSON-RPC over IPC

Standard, debuggable. Don't custom protocol.

### LESSON 9 -- Stateless gateway core

Gateway core = router. State on disk (sessions, audit). Restart safe.

### LESSON 10 -- Crash supervise bounded

Auto-respawn but limit 5/hour. Crash loop alert.

---

## 2. Top pitfalls

### PITFALL 1 -- Plugin in-process

Crash = gateway down. Fatal.

### PITFALL 2 -- No tenant filter

Cross-tenant data leak. Disaster.

### PITFALL 3 -- Hard-code channel quirks in agent

Agent should be channel-agnostic. Plugin handle quirk.

### PITFALL 4 -- Reload without drain

Mid-tool-call kill -> user-facing error.

### PITFALL 5 -- Admin API public TCP

Open admin = own gateway. UDS only or strong authn.

### PITFALL 6 -- DIY tenant for OH

OH single-user. Wrap in app, then realize all gateway features needed. Eventually OC anyway.

### PITFALL 7 -- Plugin caches without tenant key

Cache hit for wrong tenant = data leak.

### PITFALL 8 -- 1 plugin 10 surfaces

Hard to maintain. Split focused.

---

## 3. Self-audit checklist

### Gateway core

- [ ] Run as daemon (systemd / supervisord / k8s)
- [ ] Persist state to disk (sessions, audit)
- [ ] Listen on UDS for admin
- [ ] Plugins in separate processes
- [ ] Tenant ID validated every layer
- [ ] Audit log per tenant
- [ ] Cost track per tenant
- [ ] Hot reload graceful drain
- [ ] Crash supervise bounded
- [ ] Health endpoint

### Channel plugins

- [ ] Inbound auth check
- [ ] Outbound rate limit
- [ ] Capabilities advertised
- [ ] Stream batching (text_delta)
- [ ] Channel-specific format
- [ ] Webhook or polling configurable

### Tool plugins

- [ ] Manifest with surfaces
- [ ] Idempotent register
- [ ] Side effects declared
- [ ] onShutdown cleanup

---

## 4. Amoiq angle

Amoiq is multi-tenant SaaS-like. Gateway model fits.

| Current | Recommend |
|---------|-----------|
| Monolithic Python app | Adopt gateway separation |
| All tools in 1 process | Plugin process per domain (orders, customers, ...) |
| Channels in main app | Channel plugins |
| Tenant via header (good) | Validate at tool / memory layer too |
| Hot reload = redeploy | Plugin reload via admin CLI |

---

## 5. PR review questions

- "Does this change require gateway restart? Or hot reload?"
- "Did you add tenant filter to new layer?"
- "Plugin still runs in separate process after change?"
- "Channel quirk -- in plugin or agent?"
- "Admin command needed for ops?"

---

## 6. Decision tree

```
Multi-channel + multi-tenant + 5+ users?
  YES -> Gateway model (OC-style)
  NO  -> ?
        Embedded in 1 app, 1 user?
          YES -> OH-style direct embed
          NO -> evaluate hybrid (DIY wrap + plan migration)
```

---

## 7. Related

- [concept-gateway](./concept-gateway.md)
- [gateway-architecture](./gateway-architecture.md)
- [channel-plugins](./channel-plugins.md)
- [plugin-lifecycle](./plugin-lifecycle.md)
- [openharness-no-gateway](./openharness-no-gateway.md)
- [chapter 11 amoiq-gateway-blueprint](../11-rebuild-blueprint/amoiq-gateway-blueprint.md)
