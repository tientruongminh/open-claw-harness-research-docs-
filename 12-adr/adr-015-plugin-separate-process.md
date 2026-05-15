# ADR-015 -- Plugin in Separate Process

## Status

Accepted (OC).

## Context

Plugins (tools, channels, runtimes, memory backends) extend gateway. Failure modes:

- Plugin crashes (segfault, panic, unhandled exception)
- Plugin hangs (infinite loop)
- Plugin leaks memory
- Plugin reads sensitive gateway state

Options:

A. Plugin in main process (fast, shared memory)
B. Plugin in worker thread (slow GIL in Python)
C. Plugin in separate process (slow IPC, isolated)
D. Plugin in container (slower, very isolated)

## Decision

**Each plugin runs in its own OS process. Communication via JSON-RPC over stdin/stdout.**

```python
class PluginHost:
    async def load_plugin(self, manifest):
        proc = subprocess.Popen([manifest.entrypoint])
        rpc = RpcClient(proc.stdin, proc.stdout)
        await rpc.handshake()
        self.plugins[manifest.id] = PluginProcess(proc, rpc)
```

## Consequences

### Positive

- Plugin crash = gateway unaffected
- Memory leak = bounded
- Hot reload = clean (kill + spawn)
- Resource limits per plugin (rlimit, cgroup)
- Plugin can be different language (Python, Node, Rust)

### Negative

- IPC cost ~5ms per call
- More memory (each plugin = own heap)
- Debugging harder (separate proc)
- Need plugin SDK / RPC layer

### Performance

For high-throughput: tools called 10x/turn x 5ms = 50ms overhead. Acceptable.

For 1000x/turn: aggregate to batch RPC. Optimization later.

### Crash supervise

```python
async def supervise(plugin_id):
    while True:
        if proc.poll() is not None:
            logger.error(f"plugin {plugin_id} crashed")
            await self.respawn(plugin_id)
            return
        await asyncio.sleep(1)
```

Auto-respawn on crash.

Bounded: 5 crash/hour limit. Then alert ops.

## Alternatives considered

- **In-process**: crash = gateway down. Rejected for prod.
- **Worker thread**: Python GIL limits, plus still in-process for crash. Rejected.
- **Container per plugin**: 10x slower spawn. Overkill. Rejected for plugins (use for sandbox).

## When this is overkill

- Single-process dev (use OH-style instead)
- Tiny tool set (5-10), trusted code
- Embedded harness (FastAPI app with tools)

For these, in-process tools OK. Plugin model = production scale.

## Source pins

- `oc/src/plugins/host.ts`
- `oc/src/plugins/lifecycle.ts`
- See [chapter 9 plugin-lifecycle](../09-gateway-channels/plugin-lifecycle.md)
