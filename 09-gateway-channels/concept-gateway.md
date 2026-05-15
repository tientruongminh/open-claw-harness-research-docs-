# Concept -- Gateway (OC Only)

> **TL;DR**
>
> Gateway = daemon process trung tam cua OC: aggregate plugins, route inbound message to agent, route outbound assistant reply to channel, manage sessions, provide control plane (admin commands). Khac OH (CLI in-process), OC's gateway = service binary. Khong gateway = OH model: app embed engine. Pattern phu hop khi: multi-tenant, multi-channel, hot reload plugin, audit-grade observability.

---

## 1. So do

```
+----------+    +----------+    +----------+
| Telegram |    | Slack    |    | Web      |
|  bot     |    | workspace|    |  widget  |
+----------+    +----------+    +----------+
       \           |           /
        v          v          v
        +-------------------+
        |     GATEWAY       |
        |   (daemon proc)   |
        |                   |
        |   - routing       |
        |   - sessions      |
        |   - plugins       |
        |   - admin CLI     |
        +-------------------+
                |
                v
         +---------------+
         | Agents (loop) |
         +---------------+
                |
                v
         +---------------+
         | LLM providers |
         +---------------+
```

Gateway center, channels edge.

---

## 2. Responsibilities

| Concern | Detail |
|---------|--------|
| Routing | Incoming message -> agent based on binding |
| Session mgmt | Create / resume / reset per binding |
| Plugin loading | Load + hot reload plugins (tool, channel, memory) |
| Auth gating | Verify tenant / user / API key |
| Audit | Log all turns, tool calls, costs |
| Control plane | Admin commands (`/reset`, `/upgrade`, ...) |
| Failover orchestration | Decide which runtime to use |

---

## 3. Daemon vs library

OH: library, embed in app.

```python
from openharness import QueryEngine
engine = QueryEngine(...)
```

OC: daemon, app talks via RPC / API.

```
openclawd start
# in another terminal:
openclaw chat --agent customer-bot "hello"
```

Daemon model good for:
- Multi-process clients
- Centralized state
- Hot reload
- Long-running session

Library model good for:
- Embedded use
- Direct API access
- Single-process

---

## 4. Process model

```
openclawd
  - main process
  - listens on socket (UDS or TCP)
  - manages plugin processes
  - manages sessions
```

Plugin run as separate process (or thread). RPC via JSON-RPC over socket.

---

## 5. Configuration

```yaml
# openclaw.yaml
gateway:
    bindAddress: unix:///var/run/openclawd.sock
    logLevel: info
    audit:
        enabled: true
        path: /var/log/openclaw/audit.jsonl

plugins:
    - id: anthropic-runtime
    - id: telegram-channel
    - id: customer-tools

agents:
    - id: customer-bot
      ...
```

Loaded on start. Hot reload via SIGHUP or admin command.

---

## 6. Plugin types

OC has 4 plugin types:

| Type | Provides |
|------|----------|
| Runtime | Model provider (Anthropic, OpenAI, ...) |
| Tool | Agent tools |
| Channel | Inbound / outbound transport (Telegram, Slack, ...) |
| Memory | Memory backend (LanceDB, Honcho, ...) |

Plugins register at boot.

---

## 7. Inbound flow

```
1. Channel plugin receives message (Telegram webhook, Slack event)
2. Plugin converts to MessageEnvelope (standard format)
3. Plugin sends to gateway via RPC
4. Gateway look up binding -> agent
5. Gateway load / resume session
6. Gateway runs loop (in-process agent runtime)
7. Loop emits assistant response stream
8. Gateway forwards stream to channel plugin
9. Channel plugin sends to user (Telegram, Slack)
```

---

## 8. Outbound flow

Same chain backward. Stream events: text_delta, tool_use, tool_result, message_complete.

Channel adapt to its protocol:
- Telegram: batch deltas, send chunks
- Slack: send block kit
- Web: SSE stream

---

## 9. Auth & multi-tenancy

```yaml
gateway:
    tenancy:
        mode: multi
        identifyBy: header.X-Tenant-ID

agents:
    - id: customer-bot
      tenantId: tenant-123
```

Gateway extract tenant from request -> filter agents -> route.

Cross-tenant request rejected.

---

## 10. Admin CLI

```bash
openclaw status                  # show agents, sessions, plugins
openclaw plugin install xxxx     # add plugin
openclaw plugin reload xxxx      # hot reload
openclaw agent restart yyy       # restart agent
openclaw session list            # show active sessions
openclaw session reset zzz       # force reset
```

Day-to-day ops via CLI.

---

## 11. Failure semantics

| Failure | Recovery |
|---------|----------|
| Plugin crash | Auto restart, mark tools unavail briefly |
| Gateway crash | Restart, reload sessions from JSONL |
| Channel disconnect | Plugin reconnect logic |
| Session corruption | Validate on load, trim orphan |

Gateway as a process must be **resilient**.

---

## 12. Pattern phai theo

### PATTERN -- Plugin isolated

Different process. Crash != gateway crash.

### PATTERN -- Stateless gateway core

State in sessions (file). Restart gateway -> reload.

### PATTERN -- Audit everything

Multi-tenant compliance.

### PATTERN -- Hot reload plugins

No downtime for code update.

---

## 13. Anti-pattern

> WARNING -- Plugin in same process:
>
> Crash takes gateway. Hot reload not real.

> WARNING -- Singleton state in memory:
>
> Restart loses everything. Persist.

> WARNING -- No tenant separation:
>
> Cross-tenant leak.

---

## 14. Related

- [gateway-architecture](./gateway-architecture.md)
- [channel-plugins](./channel-plugins.md)
- [plugin-lifecycle](./plugin-lifecycle.md)
- [multi-tenant-routing](./multi-tenant-routing.md)
- [chapter 8 openclaw-agent-binding](../08-multi-agent-sessions/openclaw-agent-binding.md)

---

## Source pins

- `oc/docs/architecture/gateway.md`
- `oc/docs/concepts/multi-agent.md`
