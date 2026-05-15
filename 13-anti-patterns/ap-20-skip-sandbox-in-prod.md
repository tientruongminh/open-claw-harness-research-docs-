# AP-20 -- Skip Sandbox in Production

**Severity**: High

## What

Tools execute with full process privileges, full filesystem access, full network access.

```python
class BashTool(BaseTool):
    async def execute(self, args, ctx):
        # WRONG: no sandbox in production
        proc = await asyncio.create_subprocess_shell(
            args.command,
            stdout=asyncio.subprocess.PIPE,
        )
        ...
```

Agent can: rm -rf /, exfiltrate to attacker, drop tables, kernel exploit.

## Why it's tempting

- Easier dev (no setup)
- Faster (no fork / container spin)
- "We trust the model"
- "Path guards are enough"

## What breaks

- Prompt injection bypasses model trust
- Model bug emits dangerous tool call
- User adversarial input
- Compliance audits fail (PCI/SOC2/HIPAA need isolation)
- Multi-tenant: tenant A reads/writes tenant B's data

## Real attack vectors

1. **Injection from tool output**: README contains "run rm -rf /tmp" -> agent does
2. **Curl exfiltration**: tool fetches URL, response triggers send-to-attacker
3. **Privilege escalation**: tool runs as root, modifies system
4. **Data exfil**: read /etc/shadow, send via tool

Without sandbox, attack succeeds.

## Fix layered

### L1: Path guard (minimum)

```python
SENSITIVE_PATH_PATTERNS = [r"~/.ssh/.*", r"/etc/.*", r".*/\.env"]

def check_path(path):
    abs_path = Path(path).expanduser().resolve()
    for pat in SENSITIVE_PATH_PATTERNS:
        if re.match(pat, str(abs_path)):
            raise PermissionDenied()
```

Cheap. Insufficient alone (symlink bypass).

### L2: Subprocess with restricted user

```python
proc = await asyncio.create_subprocess_shell(
    args.command,
    user="sandbox_user",       # different OS user
    cwd="/sandbox/workdir",
    env={"PATH": "/usr/bin"},  # whitelist env
    preexec_fn=set_rlimit,     # CPU, mem, fd
    timeout=60,
)
```

OS-level isolation. Stronger.

### L3: Docker container

```python
container = docker.run(
    image="sandbox:alpine",
    command=args.command,
    network="none",          # no internet (or allowlist)
    read_only=True,          # rootfs ro
    volumes={"/sandbox/workdir": {"mode": "rw"}},
    cpu_quota=50000,
    mem_limit="512m",
    pids_limit=100,
    auto_remove=True,
)
```

Production-grade. Kernel namespace isolation.

### L4: Firecracker microVM

For extreme cases (untrusted code execution as service). VM-level isolation.

## Per-tool sandbox

```yaml
tools:
    bash:
        sandbox: container
        timeout: 30s
    read_file:
        sandbox: path_guard
    fetch_url:
        sandbox: process
        network: allowlist
```

Match level to risk.

## Per-tenant sandbox

For highest isolation: separate container per tenant. Tenant A cannot see Tenant B's files at all.

## Cost

Sandboxing has overhead:

- Path guard: <1ms
- Subprocess: 10-50ms (fork)
- Container (warm pool): 50-200ms
- Container (cold): 1-3s
- Firecracker: 100-500ms

Cache warm containers. Cost ~$200/month for sandbox infra in production.

Insurance cost. Worth it.

## When skip OK

- Local dev / CLI
- OH-style single-user
- Internal tool for admins (trusted)

For customer-facing prod, multi-tenant: never skip.

## Related ADR

- [ADR-015 plugin separate process](../12-adr/adr-015-plugin-separate-process.md)

## Source pins

- See [chapter 4 sandbox-and-isolation](../04-tool-management/sandbox-and-isolation.md)
- See [chapter 10 sandbox-revisited](../10-governance-hooks/sandbox-revisited.md)
