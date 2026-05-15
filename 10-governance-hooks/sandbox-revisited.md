# Sandbox Revisited

> **TL;DR**
>
> Sandbox = limit tool damage. Three levels: (1) **Path** -- guard sensitive dirs (~/.ssh, /etc); (2) **Process** -- run tool subprocess with restricted user / resource; (3) **Container** -- Docker / firecracker for tool exec. OC supports level 1-3. OH level 1 only. Choice: more isolation = more overhead + complexity. Match level to threat model. Don't use container in single-user dev. Don't skip container in multi-tenant prod.

---

## 1. Why sandbox

| Threat | Mitigated by |
|--------|-------------|
| Tool reads sensitive file | Path guard |
| Tool exec arbitrary command | Process isolation |
| Tool network exfil | Network sandbox / proxy |
| Tool consumes 100% CPU | cgroup limit |
| Tool spawns 1000 subprocesses | rlimit |
| Tool persists malware | Read-only FS / ephemeral container |

Different threats, different sandbox.

---

## 2. Level 1 -- Path guard (OH)

```python
SENSITIVE_PATH_PATTERNS = [
    r"~/.ssh/.*",
    r"~/.aws/.*",
    # ...
]

def check_path(path):
    abs_path = os.path.expanduser(os.path.abspath(path))
    for pattern in SENSITIVE_PATH_PATTERNS:
        if re.match(pattern, abs_path):
            raise PermissionDenied(f"sensitive: {abs_path}")
```

Cheap. In-process. No isolation. Bypass via:
- Symlink to sensitive file (resolved fully)
- Path canonicalization edge cases

Good for "polite dev environment."

---

## 3. Level 2 -- Process isolation (OC)

```python
result = subprocess.run(
    ["bash", "-c", user_command],
    user="sandbox_user",        # different OS user
    cwd="/tmp/sandbox",
    env={"PATH": "/usr/bin"},   # whitelist env
    preexec_fn=set_rlimit,      # ulimit CPU, memory, file descriptors
    timeout=60,                  # OS kill after 60s
)
```

OS-level. Stronger. Still shares kernel. Bypass via:
- Kernel vuln
- Shared FS access via /proc

Good for shared-server, trusted-ish workload.

---

## 4. Level 3 -- Container

```python
container = docker.run(
    image="sandbox:latest",
    command=user_command,
    network="none",          # no internet
    read_only=True,          # rootfs ro
    volumes={"/tmp/workdir": {"mode": "rw"}},
    cpu_quota=50000,         # 50% CPU
    mem_limit="512m",
    pids_limit=100,
    auto_remove=True,
)
```

Strong. Kernel namespace isolation. Bypass:
- Docker escape (rare, patched)
- Shared kernel (use firecracker for VM-level)

Production-grade. Worth complexity.

---

## 5. Network sandbox

```yaml
sandbox:
    network:
        mode: allowlist
        allow:
            - api.openai.com
            - api.anthropic.com
        deny: "*"
```

Tool can't connect to attacker server. Containers easy. Process-level via firewall rules.

---

## 6. Filesystem sandbox

```yaml
sandbox:
    fs:
        readonly:
            - /etc
            - /home/*/.ssh
        readwrite:
            - /tmp/workspace
            - /tmp/output
```

Tool can read system files but not modify. Write only to workspace.

OC enforces via process user permissions. Container enforces via volume mode.

---

## 7. Resource limits

```yaml
sandbox:
    limits:
        cpu_percent: 50
        memory_mb: 1024
        max_processes: 50
        max_open_files: 256
        timeout_seconds: 60
```

Tool can't:
- Fork bomb
- Memory hog
- File descriptor leak
- Run forever

cgroup (Linux). rlimit (POSIX).

---

## 8. Per-tool sandbox

```yaml
tools:
    bash:
        sandbox: container
        timeout: 30s
    read_file:
        sandbox: path_guard
        timeout: 5s
    fetch_url:
        sandbox: process
        timeout: 10s
        network: allow
```

Different tools, different threat. Match sandbox.

---

## 9. Sandbox per tenant

Even more isolated:

```yaml
sandbox:
    per_tenant: true   # separate container per tenant
```

Tenant A's tool exec can't see Tenant B's container. Costly (more containers) but strongest.

---

## 10. Sandbox vs Permission

Permission = "can call this tool?"

Sandbox = "what damage if it does?"

Both needed. Permission prevents call. Sandbox contains call.

---

## 11. Performance impact

| Sandbox | Overhead per call |
|---------|------------------|
| Path guard | <1ms |
| Process isolation | 10-50ms (fork) |
| Container (warm pool) | 50-200ms |
| Container (cold) | 1-3 seconds |
| Firecracker VM | 100-500ms |

Cache warm containers for hot tools. Cold for rare.

---

## 12. OC sandbox impl

```typescript
api.registerTool({
    name: "bash",
    handler: async ({args, ctx}) => {
        return await sandboxRunner.run({
            type: "container",
            image: "sandbox:latest",
            command: args.command,
            timeout: 30000,
            networkPolicy: "deny_all",
        });
    },
});
```

Tool delegates to sandboxRunner. Centralized policy.

---

## 13. OH sandbox impl

```python
def _check_path(path):
    for pattern in SENSITIVE_PATH_PATTERNS:
        if re.match(pattern, path):
            raise PermissionDenied(...)
```

Inline check in tool. No process isolation.

For OH usage (dev CLI), this fits.

---

## 14. Pattern phai theo

### PATTERN -- Match level to threat

Don't overengineer. Don't underengineer.

### PATTERN -- Layered

Permission + sandbox + audit.

### PATTERN -- Test sandbox escape

Red team. Try to bypass.

### PATTERN -- Update sandbox

Docker / kernel patches. Stay current.

---

## 15. Anti-pattern

> WARNING -- Sandbox in tool code:
>
> Mix concern. Sandbox infra. Tool business.

> WARNING -- Trust path guard alone in prod:
>
> Bypassable via symlink edge cases.

> WARNING -- Container without resource limit:
>
> Tool consumes 100% CPU. Container = process limit, not resource.

> WARNING -- Same container reused across tenants:
>
> State leak.

---

## 16. Related

- [permission-model](./permission-model.md)
- [chapter 4 sandbox-and-isolation](../04-tool-management/sandbox-and-isolation.md)
- [chapter 9 multi-tenant-routing](../09-gateway-channels/multi-tenant-routing.md)

---

## Source pins

- `oc/docs/security/sandbox.md`
- `oc/src/sandbox-runner.ts`
