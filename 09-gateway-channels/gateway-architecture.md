# Gateway Architecture (OC)

> **TL;DR**
>
> Gateway internal: 4 layer -- (1) **Transport**: socket listener (Unix domain or TCP); (2) **Plugin host**: spawn plugin process, RPC; (3) **Session manager**: lifecycle, JSONL persist; (4) **Agent runtime**: loop, prompt build, LLM call. Each layer isolated, communicate via well-defined interface. Plugin process in **separate** OS process -- crash isolation. Pattern modular, testable, scalable.

---

## 1. Layer overview

```
+----------------------------------+
| Transport Layer                  |
|  - socket listener               |
|  - admin CLI handler             |
|  - HTTP API (optional)           |
+----------------------------------+
                |
                v
+----------------------------------+
| Plugin Host Layer                |
|  - plugin process spawner        |
|  - RPC dispatcher                |
|  - capability registry           |
+----------------------------------+
                |
                v
+----------------------------------+
| Session Manager Layer            |
|  - session lookup (by binding)   |
|  - JSONL transcript I/O          |
|  - session lifecycle             |
+----------------------------------+
                |
                v
+----------------------------------+
| Agent Runtime Layer              |
|  - loop                          |
|  - prompt assembly               |
|  - tool dispatch                 |
|  - LLM call                      |
+----------------------------------+
```

---

## 2. Transport Layer

Accept inbound:

- **Unix domain socket**: local IPC, secure (file permission)
- **TCP**: network (rare, prefer UDS)
- **HTTP API**: admin / monitoring

Marshals messages to internal format.

Multi-protocol support via plugin (channel plugins listen on their own).

---

## 3. Plugin Host Layer

Manage plugins:

```python
class PluginHost:
    plugins: dict[str, PluginProcess]

    def load_plugin(self, manifest):
        # spawn process
        proc = subprocess.Popen([manifest.entrypoint, ...])
        # connect via RPC
        rpc = RpcClient(proc.stdin, proc.stdout)
        await rpc.handshake()
        self.plugins[manifest.id] = PluginProcess(proc, rpc)

    def reload_plugin(self, plugin_id):
        self.plugins[plugin_id].terminate()
        self.load_plugin(self.manifests[plugin_id])

    def dispatch_rpc(self, plugin_id, method, args):
        return self.plugins[plugin_id].rpc.call(method, args)
```

Plugin = own process. RPC over stdin/stdout (or socket).

---

## 4. Session Manager Layer

```python
class SessionManager:
    def get_or_create(self, agent_id, peer, user_id) -> Session:
        key = (agent_id, peer, user_id)
        existing = self.find_active(key)
        if existing and not existing.expired:
            return existing
        return self.create_new(key)

    def find_active(self, key):
        # search by key in active map
        ...

    def reset_session(self, session_id):
        ...

    def daily_cron(self):
        # reset all sessions at 4AM
        ...
```

Session indexed by binding key. JSONL persist per session.

---

## 5. Agent Runtime Layer

```python
class AgentRuntime:
    def __init__(self, agent_config, session, plugin_host):
        self.agent = agent_config
        self.session = session
        self.plugins = plugin_host

    async def run_turn(self, user_message):
        prompt = build_prompt(self.agent, self.session)
        runtime_plugin = self.plugins.get(self.agent.runtime_plugin)
        async for event in runtime_plugin.stream(prompt, tools, ...):
            yield event

            if event.type == "tool_use_complete":
                tool_result = await self.dispatch_tool(event.tool_use)
                yield tool_result
```

Loop owned here. Plugins consulted for runtime (LLM) and tools.

---

## 6. Communication between layers

| From -> To | Protocol |
|-----------|----------|
| Transport -> Plugin host | Internal function call |
| Plugin host -> Plugin proc | JSON-RPC over IPC |
| Session manager -> Agent runtime | Direct call |
| Agent runtime -> Plugin host | RPC for tool / runtime |

Cross-layer = clean interface. Cross-plugin = same RPC.

---

## 7. State boundaries

| State | Owner | Persistence |
|-------|-------|-------------|
| Active sessions | SessionManager | RAM + JSONL mirror |
| Plugin registry | PluginHost | Config file |
| Agent config | AgentRuntime | Config file |
| Plugin internal state | Plugin proc | Plugin's own |

Gateway core stateless on disk. State delegated.

---

## 8. Fault tolerance

| Failure | Action |
|---------|--------|
| Plugin crash | PluginHost detects (RPC error), restarts |
| RPC timeout | Cancel, return error to caller |
| Disk full (JSONL write fail) | Halt session, alert |
| Bad config reload | Roll back, keep old config |

Each layer fail-soft. Gateway core resilient.

---

## 9. Hot reload

```bash
openclaw plugin reload customer-tools
```

PluginHost:
1. Pause new dispatches to plugin
2. Drain in-flight RPC
3. Terminate plugin process
4. Spawn fresh
5. Re-register
6. Resume dispatches

Active sessions unaffected (queued briefly).

---

## 10. Scaling

Single gateway process = single host. Scale:

- Horizontal: multiple gateway behind LB, sticky session by binding key
- Vertical: bigger box, more plugins

State (JSONL) on shared FS (NFS) for horizontal sharing.

---

## 11. Observability

Gateway emit:

- Logs (structured JSON, level info/warn/error)
- Metrics (Prometheus: request rate, session count, tool exec time)
- Traces (OTel: per-turn span tree)
- Audit (per-turn JSONL with cost, tool calls)

---

## 12. Pattern phai theo

### PATTERN -- Layer separation

Each does 1 thing. Test independently.

### PATTERN -- Plugin in separate process

Crash isolation.

### PATTERN -- Stateless core

Persist state to disk. Restart-able.

### PATTERN -- Observability built-in

Day-1 logging + metrics.

---

## 13. Anti-pattern

> WARNING -- Layer cross-call:
>
> Transport directly hit AgentRuntime, bypass session manager. Inconsistency.

> WARNING -- Plugin in-process:
>
> Crash = gateway crash.

> WARNING -- Global state in gateway:
>
> Restart lose. Persist.

---

## 14. Related

- [concept-gateway](./concept-gateway.md)
- [channel-plugins](./channel-plugins.md)
- [plugin-lifecycle](./plugin-lifecycle.md)

---

## Source pins

- `oc/docs/architecture/gateway.md`
- `oc/docs/architecture/plugin-sdk.md`
