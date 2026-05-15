# Admin CLI & Runtime Ops (OC)

> **TL;DR**
>
> Gateway expose **admin CLI** (`openclaw <command>`) for runtime ops without restart: list/inspect agents, plugins, sessions; reload plugins; reset sessions; tail audit logs; switch model alias; force compact session. CLI talks to running gateway via local UDS socket. Pattern essential cho production debugging va day-2 operations.

---

## 1. CLI overview

```bash
openclaw --help

Usage: openclaw <command> [options]

Commands:
    agent       Manage agents
    plugin      Manage plugins
    session     Manage sessions
    audit       Query audit logs
    config      View / reload config
    tenant      Manage tenants
    model       Manage model aliases
    debug       Diagnostics
```

---

## 2. Agent commands

```bash
# List agents
openclaw agent list
openclaw agent list --tenant=acme

# Inspect agent config
openclaw agent show customer-bot

# Test prompt build
openclaw agent prompt-preview customer-bot

# Force agent reload (after config change)
openclaw agent reload customer-bot
```

---

## 3. Plugin commands

```bash
# List plugins + state
openclaw plugin list
# customer-tools  ACTIVE  v1.2  pid=12345
# anthropic       ACTIVE  v2.0  pid=12346
# telegram        ACTIVE  v1.0  pid=12347

# Reload plugin (drain + terminate + load)
openclaw plugin reload customer-tools

# Check capabilities
openclaw plugin capabilities anthropic

# View plugin log
openclaw plugin logs customer-tools --tail=100
```

---

## 4. Session commands

```bash
# List active sessions
openclaw session list
openclaw session list --agent=customer-bot

# Inspect session
openclaw session show sess-abc-123
# returns: id, agent, peer, user, msg_count, token_used, ...

# Force compact
openclaw session compact sess-abc-123

# Reset session
openclaw session reset sess-abc-123

# Show transcript
openclaw session transcript sess-abc-123 --since="1h"
```

---

## 5. Audit commands

```bash
# Tail audit log
openclaw audit tail --tenant=acme --agent=customer-bot

# Search
openclaw audit search --since="2025-01-01" --tool=bash --user=admin

# Aggregate cost
openclaw audit cost --tenant=acme --period=month

# Export
openclaw audit export --tenant=acme --format=csv > acme-audit.csv
```

---

## 6. Config commands

```bash
# View current config
openclaw config show

# Reload (SIGHUP)
openclaw config reload

# Validate before reload
openclaw config validate ./new-config.yaml

# Diff
openclaw config diff ./new-config.yaml
```

---

## 7. Tenant commands

```bash
openclaw tenant list
openclaw tenant create tenant-newcorp
openclaw tenant suspend tenant-acme
openclaw tenant delete tenant-acme --grace-days=30
openclaw tenant migrate tenant-acme --to-host=other-gateway
```

---

## 8. Model alias commands

```bash
# View aliases
openclaw model aliases

# Set alias
openclaw model alias-set fast claude-3-5-haiku-20241022

# Check failover chain
openclaw model failover-show smart-with-fallback
```

---

## 9. Debug commands

```bash
# Health check
openclaw debug health
# all 5 plugins ACTIVE, gateway uptime 14d, disk 20% used, ...

# Diagnostics
openclaw debug diagnostics > diag.txt

# Force compact memory
openclaw debug compact-memory acme/customer-bot

# Simulate inbound (testing)
openclaw debug inject --channel=web --user=alice --text="hello"
```

---

## 10. Implementation -- socket protocol

Gateway listen on UDS:

```python
class AdminServer:
    def __init__(self, gateway):
        self.gateway = gateway
        self.socket_path = "/var/run/openclaw/admin.sock"

    async def serve(self):
        server = await asyncio.start_unix_server(self.handle, path=self.socket_path)
        async with server:
            await server.serve_forever()

    async def handle(self, reader, writer):
        line = await reader.readline()
        request = json.loads(line)
        result = await self.dispatch(request.command, request.args)
        writer.write(json.dumps(result).encode() + b"\n")
```

CLI = thin client:

```python
def cli_send(command, args):
    with open_unix_socket("/var/run/openclaw/admin.sock") as sock:
        sock.sendall(json.dumps({"command": command, "args": args}).encode())
        return json.loads(sock.recv())
```

Authn via Unix socket file permission (root:openclaw group, mode 0660).

---

## 11. Pattern phai theo

### PATTERN -- Day-2 ops day-1

Ship admin CLI with v1.0. Operators rely on it.

### PATTERN -- Read-only by default

`agent list` safe. `agent reload` requires confirm or `--yes`.

### PATTERN -- Sane defaults

`audit tail` last 100 lines by default. Don't dump all.

### PATTERN -- JSON output option

`--format=json` for scripting.

---

## 12. Anti-pattern

> WARNING -- No admin CLI:
>
> Can't reload plugin, must restart whole gateway. Downtime.

> WARNING -- Admin CLI listens on public TCP:
>
> Anyone owns gateway. UDS only, or strong authn.

> WARNING -- Destructive without confirm:
>
> `openclaw tenant delete acme` -> immediate gone. Always grace + confirm.

---

## 13. Related

- [concept-gateway](./concept-gateway.md)
- [plugin-lifecycle](./plugin-lifecycle.md)
- [chapter 10 audit-and-observability](../10-governance-hooks/audit-and-observability.md)

---

## Source pins

- `oc/docs/cli/admin-reference.md`
- `oc/docs/architecture/admin-server.md`
