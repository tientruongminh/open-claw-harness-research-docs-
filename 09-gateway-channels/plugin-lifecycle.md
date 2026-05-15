# Plugin Lifecycle (OC)

> **TL;DR**
>
> Plugin lifecycle: **install** (package added to gateway), **load** (process spawn at boot or hot reload), **handshake** (RPC capability negotiation), **register** (declare tools/runtimes/channels), **active** (handle calls), **drain** (graceful pause), **terminate** (process exit). Hot reload = drain + terminate + load fresh. Pattern allow zero-downtime update va isolated failure.

---

## 1. States

```
        +-----------+
        | INSTALLED |
        +-----+-----+
              |
            load
              |
              v
        +-----------+
        | LOADING   |   <- process spawning
        +-----+-----+
              |
          handshake
              |
              v
        +-----------+
        | ACTIVE    |
        +-----+-----+
              |
        drain (planned)
              |
              v
        +-----------+
        | DRAINED   |
        +-----+-----+
              |
          terminate
              |
              v
        +-----------+
        | TERMINATED|
        +-----------+
```

---

## 2. Install

```bash
openclaw plugin install ./my-plugin-package
# or
openclaw plugin install https://github.com/org/plugin.git
```

Gateway:
1. Verify manifest
2. Check compat (OC version, deps)
3. Copy to plugin dir
4. Register in catalog (not yet loaded)

Plugin **not running** yet.

---

## 3. Load

```bash
openclaw plugin load my-plugin
```

Gateway:
1. Read manifest
2. Spawn plugin process (subprocess.Popen or worker_threads)
3. Connect via JSON-RPC (stdin/stdout or socket)
4. Send handshake message

Plugin process now alive.

---

## 4. Handshake

```
Gateway -> Plugin:
  {"jsonrpc": "2.0", "method": "handshake", "params": {"version": "1.0", "features": [...]}}

Plugin -> Gateway:
  {"jsonrpc": "2.0", "result": {"version": "1.0", "capabilities": {...}}}
```

Negotiation:
- Protocol version match
- Capabilities advertised

Mismatch -> reject load.

---

## 5. Register

Plugin call api:

```typescript
api.registerTool({...});
api.registerRuntime("anthropic", AnthropicRuntime);
api.registerChannel("telegram", TelegramHandler);
api.registerHook("before_tool_call", myHook);
```

Gateway populate registry. Tool name globally unique check.

---

## 6. Active

Plugin handle calls:

```
Gateway: invokeTool({name: "read_file", args: {path: "x"}})
Plugin:   await read_file_handler(args)
Plugin:   return { content: "...", isError: false }
```

RPC roundtrip. Latency ~5-10ms.

---

## 7. Drain

Before reload / shutdown:

```bash
openclaw plugin drain my-plugin
```

Gateway:
1. Pause new dispatches to plugin
2. Wait in-flight calls to complete (timeout 30s)
3. Mark plugin "drained"

In-flight not killed. Drains gracefully.

---

## 8. Terminate

```bash
openclaw plugin terminate my-plugin
```

Gateway:
1. Drain if not yet
2. Send SIGTERM to plugin process
3. Wait 10s
4. SIGKILL if not exit

Plugin's `onShutdown` hook runs:

```typescript
api.onShutdown(async () => {
    await this.db.flush();
    await this.cache.persist();
});
```

Cleanup chance.

---

## 9. Hot reload

```bash
openclaw plugin reload my-plugin
```

= drain + terminate + load.

Total downtime ~5-30s per plugin (in-flight finish + spawn).

During: new dispatches queue. After: dispatch resumes.

Active session unaffected (just briefly slower).

---

## 10. Crash detection

Plugin crash (SIGSEGV, panic, etc.):

```python
proc.poll()  # returns non-None when dead
```

PluginHost monitor:

```python
async def supervise(plugin_id):
    proc = self.plugins[plugin_id].process
    while True:
        if proc.poll() is not None:
            logger.error(f"Plugin {plugin_id} crashed")
            await self.respawn(plugin_id)
            return
        await asyncio.sleep(1)
```

Auto-respawn for resilience.

---

## 11. Crash loop protection

If plugin crash repeatedly:

```python
class CrashLoopGuard:
    MAX_CRASHES_PER_HOUR = 5

    def should_respawn(self, plugin_id):
        crashes = self.recent_crashes[plugin_id]
        if len(crashes) >= self.MAX_CRASHES_PER_HOUR:
            return False  # give up, alert ops
        return True
```

5 crash / hour = stop. Page on-call.

---

## 12. Capability change requires reload

Plugin gain new feature:

```typescript
api.registerTool({...new tool...});
```

If done after handshake -> gateway needs reload to discover.

Trigger: plugin v1.0 -> v1.1 with new tools. Hot reload.

---

## 13. Pattern phai theo

### PATTERN -- Idempotent register

Reload -> re-register same tools. Don't error on duplicate.

### PATTERN -- Graceful shutdown

`onShutdown` hook for cleanup.

### PATTERN -- Crash supervise

Auto-respawn but bounded.

### PATTERN -- Version compat check

At handshake.

---

## 14. Anti-pattern

> WARNING -- Plugin run in gateway process:
>
> Crash = gateway down. Always separate.

> WARNING -- No graceful drain:
>
> Reload mid-tool-call -> client error.

> WARNING -- No crash loop guard:
>
> Bad plugin = 1000 respawns / hour, log spam, infinite churn.

---

## 15. Related

- [concept-gateway](./concept-gateway.md)
- [gateway-architecture](./gateway-architecture.md)
- [plugin-sdk-surfaces](./plugin-sdk-surfaces.md)
- [chapter 4 openclaw-tool-registration](../04-tool-management/openclaw-tool-registration.md)

---

## Source pins

- `oc/docs/plugins/sdk-overview.md`
- `oc/docs/plugins/lifecycle.md`
