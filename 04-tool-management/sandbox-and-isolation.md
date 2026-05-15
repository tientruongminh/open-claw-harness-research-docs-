# Sandbox & Isolation -- Cach OpenClaw va OpenHarness Co Lap Tool

> **TL;DR**
>
> Tool co the lam moi thu: doc file, shell, network, ghi disk. **Sandbox** la cach harness gioi han **scope thiet hai**. OpenClaw co he sandbox phu thuoc cau hinh agent (`sandbox.mode`, `sandbox.scope`, optional Docker backend). OpenHarness chi co **path-level guard** (`SENSITIVE_PATH_PATTERNS`) + permission mode -- khong sandbox process. Hai cach tiep can phan anh philosophy: OC production-ready, OH simple-by-design.

---

## 1. Tai sao can sandbox?

LLM co the bi prompt injection. Tool co bug. User accidentally trigger destructive command. Sandbox la **failsafe** cuoi cung:

- Han che path tool co the doc/ghi
- Han che command shell duoc chay
- Han che network access
- Han che resource (CPU, RAM, time)

Khong co sandbox = 1 tool malicious = ca system compromised.

---

## 2. OpenClaw sandbox

### Cau hinh

`oc/docs/concepts/agent.md`:

```yaml
agent:
    id: customer-bot
    sandbox:
        mode: docker        # process | docker | none
        scope: workspace    # workspace | home | system
        readOnlyPaths: [/etc, /usr]
        deniedPaths: [~/.ssh, ~/.aws]
        network: limited    # full | limited | none
        cpuLimit: 2
        memLimit: 2GB
        timeLimit: 300s
```

### Mode

| Mode | Mo ta | Use case |
|------|-------|----------|
| `process` | Fork process, drop privileges, chroot-like | Single-user, low-overhead |
| `docker` | Spawn container per session | Multi-tenant, hard isolation |
| `none` | No sandbox (development only) | Local debug |

### Scope

| Scope | Tool nhin thay |
|-------|----------------|
| `workspace` | Chi thu muc workspace + subtree |
| `home` | Toan `~/` user nhung khong root |
| `system` | All (chi cho admin agent) |

Scope ket hop `readOnlyPaths` + `deniedPaths` cho rule chi tiet.

### Docker backend

```
Gateway --spawn--> Container (per session)
                   - Mount workspace /workspace
                   - Mount config /config (read-only)
                   - Network policy
                   - cgroup limit
```

Tool chay trong container. Container chet khi session end. Damage chi pham vi container.

---

## 3. OpenHarness sandbox

### Path patterns

`oh/src/openharness/permissions/checker.py`:

```python
SENSITIVE_PATH_PATTERNS = [
    r"~/.ssh/.*",
    r"~/.aws/.*",
    r"~/.gnupg/.*",
    r"/etc/.*",
    r"/var/log/.*",
    r"/proc/.*",
    r"/sys/.*",
    r".*/\.env(\.|$)",
    r".*/credentials.*",
    r".*/secret.*",
    # ~ 20 patterns
]
```

PermissionChecker check path args truoc khi tool chay. Match -> block.

### Permission modes

`oh/src/openharness/permissions/modes.py`:

| Mode | Mo ta |
|------|-------|
| `DEFAULT` | Hoi user xac nhan cho mutating tool |
| `PLAN` | Read-only mode, deny all mutating |
| `FULL_AUTO` | Auto-approve, chi check SENSITIVE_PATH |

### Bash command pattern

```python
COMMAND_DENY_PATTERNS = [
    r"^rm\s+-rf\s+/",
    r"^sudo\s+",
    r"^dd\s+if=",
    r":(){:|:&};:",  # fork bomb
    # ~ 10 patterns
]
```

Bash tool wrap them check truoc khi exec.

### Khong co process sandbox

OpenHarness chay **cung process** voi user. Khong fork container, khong drop privileges. Tat ca dua vao **logic check** truoc khi tool execute.

Tradeoff:

- (+) Simple, no infrastructure
- (-) Tool malicious co the bypass (bug in checker)
- (-) Khong an toan multi-tenant

---

## 4. So sanh

| Khia canh | OpenHarness | OpenClaw |
|-----------|-------------|----------|
| Process isolation | None | Process / Docker |
| Path control | Pattern matching | scope + readOnly + denied |
| Network | None (tool tu manage) | Sandbox policy |
| Resource limit | None | cpuLimit, memLimit, timeLimit |
| Multi-tenant safe | Limited (single user) | Yes (Docker per session) |
| Setup overhead | 0 | Docker daemon, image build |

---

## 5. Defense layers

Sandbox la layer cuoi. Truoc no co:

```
1. Tool design (input_model validate)
2. Allow/deny tool list (config)
3. Permission mode / trustedToolPolicy
4. before_tool_call hook (per-call)
5. Sandbox (process / path / resource)
```

Khong nen rely chi 1 layer. **Defense in depth**.

---

## 6. Pattern thuc tien

### PATTERN -- Read-only mode cho exploratory

User chua quen agent -> dat `PLAN` mode -> agent chi doc, khong sua. Sau khi tin -> doi `DEFAULT`.

### PATTERN -- Workspace scope mac dinh

Tool default chi thay workspace dir. Muon access ngoai -> explicit config.

### PATTERN -- Audit log

Log moi block decision:

```python
logger.warning(
    "Blocked tool=%s args=%s reason=%s",
    tool.name, args, reason,
)
```

Forensics khi co incident.

---

## 7. Anti-pattern

> WARNING -- Sandbox la "viec con cua infra team":
>
> Khong. Tool developer phai biet ranh gioi sandbox. Tool can ghi `/etc` thi thiet ke phai khac.

> WARNING -- Pattern matching path khong robust:
>
> ```
> deny: ~/.ssh/.*
> attack: ~/.ssh//keys -> co the bypass regex
> ```
>
> Phai normalize path (resolve symlink, normalize `/`) truoc match.

> WARNING -- Sandbox tat de "debug":
>
> Tat 1 lan -> quen on -> production run sandbox=none. **Khong** tat trong code. Tat qua flag env, log warning.

---

## 8. OpenHarness vs OpenClaw -- triet ly

### OH: "trust the user"

OpenHarness gia dinh user run **local** + **alone**. Sandbox heavy = friction. Path pattern + permission mode = enough.

### OC: "trust no one"

OpenClaw chay multi-tenant + multi-channel. User co the la external. Sandbox heavy = required.

---

## 9. Khi nao upgrade sandbox?

| Truong hop | OH default | Can upgrade? |
|------------|------------|--------------|
| Local dev solo | OK | Khong |
| Local dev with sensitive data | OK | Them path block |
| Shared CI/CD | OK chi voi PLAN mode | Yes -- container |
| Production multi-user | KHONG | Phai container + per-user FS |
| Cloud SaaS | KHONG | Phai full OC-style |

OH co the dung khi solo. Multi-user -> chuyen sang OC pattern hoac wrap container ngoai.

---

## 10. Related

- [openclaw-trusted-policy](./openclaw-trusted-policy.md) -- gate layer
- [chapter 10 permission-modes](../10-governance-hooks/permission-modes.md) -- mode OH detail
- [chapter 10 sensitive-paths](../10-governance-hooks/sensitive-paths.md) -- path patterns
- [glossary-config-keys](../01-foundations/glossary-config-keys.md) -- key sandbox

---

## Source pins

- `oc/docs/concepts/agent.md` -- sandbox config
- `oh/src/openharness/permissions/checker.py` -- SENSITIVE_PATH_PATTERNS, COMMAND_DENY_PATTERNS
- `oh/src/openharness/permissions/modes.py` -- PermissionMode
