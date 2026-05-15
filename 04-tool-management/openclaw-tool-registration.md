# OpenClaw -- Tool Registration via Plugin SDK

> **TL;DR**
>
> OpenClaw dang ky tool qua **plugin SDK**: `api.registerTool({ name, description, inputSchema, handler, optional })`. Tool sinh ra **trong plugin process**, gateway aggregate vao tool list. Schema dung **TypeBox** (typed runtime). Tool optional cho phep plugin offer tool ma agent chua chac dung -- gateway decide qua manifest `contracts.tools`. Khac OpenHarness o cho: tool **khong nam trong core**, ma trong plugin -- co the swap/disable runtime.

---

## 1. Cay so do toan canh

```
+--------------+         +------------+         +-------+
| Plugin proc  | <-RPC-> | Gateway    | <-API-> | Model |
| api.register |         | aggregate  |         |       |
|     Tool     |         | tools[]    |         |       |
+--------------+         +------------+         +-------+
```

Plugin dang ky tool, gateway giu danh sach, model goi qua gateway -> plugin handler -> result.

Khac voi OpenHarness: o OH, tool nam **cung process** voi loop. O OC, tool nam **process khac** voi loop, giao tiep RPC.

---

## 2. API `registerTool`

`oc/docs/plugins/agent-tools.md:18-50`:

```typescript
api.registerTool({
    name: "read_file",
    description: "Read a file from disk.",
    inputSchema: Type.Object({
        path: Type.String(),
        encoding: Type.Optional(Type.String({ default: "utf-8" })),
    }),
    handler: async ({ args, ctx }) => {
        const data = await fs.readFile(args.path, args.encoding);
        return { content: data };
    },
    optional: false,
});
```

### Field

| Field | Bat buoc | Mo ta |
|-------|----------|-------|
| `name` | Yes | Unique trong plugin, ket hop voi `plugin.id` -> global unique |
| `description` | Yes | Model-readable |
| `inputSchema` | Yes | TypeBox schema, runtime-validated |
| `handler` | Yes | Async function, nhan `{ args, ctx }`, return `{ content }` |
| `optional` | No | Default false. True = plugin offer, agent decide qua manifest |

---

## 3. TypeBox vs Pydantic

| | OpenHarness | OpenClaw |
|-|-------------|----------|
| Schema lib | Pydantic | TypeBox |
| Runtime check | YES | YES |
| To JSON Schema | `model_json_schema()` | `Type.Strict(schema)` |
| Code gen | Tu Pydantic | Tu TypeBox |

Tuong duong ve nang luc. Khac ngon ngu host.

---

## 4. Optional tool

`oc/docs/plugins/agent-tools.md:60-90`:

```typescript
api.registerTool({
    name: "delete_file",
    optional: true,  // plugin offer, agent decide
    ...
});
```

Trong agent manifest:

```yaml
contracts:
  tools:
    required:
      - read_file
      - write_file
    optional:
      - delete_file  # opt-in
```

Gateway chi binh tool nay vao agent neu manifest explicit list.

Vi sao? Plugin co the offer tool **nguy hiem** -- agent muon thi opt-in, mac dinh khong co.

---

## 5. Handler context

`ctx` chua:

```typescript
ctx = {
    sessionId: string,
    userId: string,
    agentId: string,
    workspace: { root: string },
    permissions: { ... },
    abortSignal: AbortSignal,
    log: Logger,
}
```

So sanh `ToolExecutionContext` OpenHarness: o OC, ctx co **identity** (userId, agentId, sessionId), o OH chi co `cwd` + `metadata`.

Vi sao? OpenClaw multi-tenant/multi-channel. Tool can biet user nao goi de log/audit. OpenHarness single-user.

---

## 6. Handler return

```typescript
return {
    content: "Tool output text",
    metadata: { fileSize: 1234 },
    isError: false,
};
```

Tuong duong `ToolResult` OpenHarness. Khac:

| | OH | OC |
|-|----|----|
| Field | `output` | `content` |
| Error flag | `is_error` | `isError` |
| Metadata | dict | dict |
| Immutable | Yes (dataclass frozen) | No (plain object) |

---

## 7. Plugin manifest -- `contracts.tools`

`oc/docs/plugins/sdk-overview.md`:

```json
{
    "plugin": "filesystem-tools",
    "tools": ["read_file", "write_file", "delete_file"],
    "contracts": {
        "tools": {
            "filesystem-tools": ["read_file", "write_file"]
        }
    }
}
```

Manifest declare: plugin nay cung cap nhung tool nao, agent nao dung tool nao.

Khac OH dict in-memory: o OC, manifest la **data**, co the doi runtime bang admin tool.

---

## 8. Tool registration lifecycle

```
1. Plugin starts -> connect to gateway via RPC
2. Plugin calls api.registerTool for each tool
3. Gateway adds to internal map: { pluginId.toolName -> handler }
4. Agent loop starts session
5. Gateway resolve manifest -> filter tools agent can dung
6. Agent loop call tool -> RPC to plugin -> handler -> result
```

### Hot reload

Khi plugin restart:

1. Gateway detect disconnect -> mark tool unavailable
2. Plugin reconnect -> re-register tools
3. Gateway update

Trong khi plugin offline, tool goi -> error "tool unavailable, retry later".

OH khong co cho nay -- 1 process, restart engine = mat session.

---

## 9. So sanh side-by-side

| Khia canh | OpenHarness | OpenClaw |
|-----------|-------------|----------|
| Schema lib | Pydantic | TypeBox |
| Process | Same | Plugin (RPC) |
| Hot reload | No | Yes |
| Ctx | cwd + metadata | sessionId, userId, agentId, workspace |
| Return | `ToolResult` frozen | `{ content, metadata, isError }` plain |
| Optional tool | Khong khai niem | Co (manifest opt-in) |
| Naming | snake_case | snake_case (convention) |

---

## 10. Pattern phai theo

### PATTERN -- Idempotent handler

Handler **phai idempotent** voi same args. Vi RPC co the retry (network flaky).

```typescript
// GOOD
handler: async ({ args }) => {
    const exists = await fs.exists(args.path);
    if (exists) return { content: "Already exists" };
    await fs.writeFile(args.path, args.content);
    return { content: "Created" };
};
```

### PATTERN -- Honor abortSignal

```typescript
handler: async ({ args, ctx }) => {
    const result = await someLongOp({ signal: ctx.abortSignal });
    return { content: result };
};
```

Khi user cancel turn, gateway raise abort signal -> handler graceful exit.

---

## 11. Anti-pattern

> WARNING -- Plugin handler giu state qua nhieu call:
>
> ```typescript
> let cache = {};  // ANTI-PATTERN
> api.registerTool({ name: "x", handler: async () => cache[...] });
> ```
>
> Plugin co the restart bat ky luc nao. State volatile -- dung context hoac persist file.

> WARNING -- Tao tool moi runtime:
>
> ```typescript
> handler: async ({ args }) => {
>     api.registerTool({ name: "dynamic_tool", ... });  // KHONG
> };
> ```
>
> Tool schema phai stable cho prompt cache. Khong dang ky giua session.

---

## 12. Related

- [concept-tool-as-contract](./concept-tool-as-contract.md) -- contract chung
- [openharness-tool-registry](./openharness-tool-registry.md) -- doi chieu OH
- [openclaw-trusted-policy](./openclaw-trusted-policy.md) -- gating
- [openclaw-tool-side-effects](./openclaw-tool-side-effects.md) -- side effect handling
- [chapter 9 gateway](../09-gateway-channels/gateway-tool-routing.md) -- RPC chi tiet

---

## Source pins

- `oc/docs/plugins/agent-tools.md:18-90` -- registerTool API
- `oc/docs/plugins/sdk-overview.md` -- plugin manifest
- `oc/docs/plugins/hooks.md` -- before_tool_call surface
