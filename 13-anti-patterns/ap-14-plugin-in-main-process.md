# AP-14 -- Plugin Code in Main Process

**Severity**: High

## What

Plugin (tool, channel, runtime) loaded as Python module / Node require -- in same process as gateway.

```python
# main.py
from plugins import customer_tools_plugin
customer_tools_plugin.register(api)   # WRONG: in same process
```

## Why it's tempting

- Simpler: no IPC
- Faster: direct function calls
- Easier debug: single process to trace
- "Plugins are trusted"

## What breaks

- Plugin crash (segfault, panic) = gateway crash
- Plugin memory leak = gateway OOM
- Plugin hang (infinite loop) = gateway frozen
- Plugin reads gateway internal state (private/_messages)
- Hot reload requires gateway restart (downtime)
- Different language not possible

## Example failure

Customer tools plugin has a bug. Hits infinite loop. Gateway hangs. All tenants down. Restart gateway = lose all sessions.

vs. separate process: kill misbehaving plugin, gateway untouched.

## Fix

Run each plugin in own OS process. Communicate via JSON-RPC over stdin/stdout (or local socket).

```python
class PluginHost:
    async def load_plugin(self, manifest):
        proc = subprocess.Popen(
            [manifest.entrypoint],
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
        )
        self.plugins[manifest.id] = PluginProcess(proc=proc)
    
    async def invoke_tool(self, plugin_id, tool_name, args):
        plugin = self.plugins[plugin_id]
        return await plugin.rpc.call("invoke_tool", {
            "name": tool_name,
            "args": args,
        })
```

Cost: ~5ms per call (IPC). Acceptable.

## Crash supervise

```python
async def supervise(plugin_id):
    proc = self.plugins[plugin_id].process
    while True:
        if proc.poll() is not None:
            logger.error(f"plugin {plugin_id} crashed (code {proc.returncode})")
            await self.respawn(plugin_id)
            return
        await asyncio.sleep(1)
```

Auto-recover. Bounded retry (5 crashes/hour limit).

## When in-process OK

- Small system, single tenant
- Dev / test only
- 5-10 stable tools, never updated
- OH-style single-user

For production multi-tenant: always separate.

## Migration

In-process to out-of-process:

1. Define RPC interface
2. Wrap plugins with thin RPC server
3. Replace `import plugin` with RPC client
4. Plugin -> own subprocess
5. Test, migrate

Effort: ~1 week per plugin. Worth it for >2 customers.

## Related ADR

- [ADR-015 plugin separate process](../12-adr/adr-015-plugin-separate-process.md)

## Source pins

- See [chapter 9 plugin-lifecycle](../09-gateway-channels/plugin-lifecycle.md)
