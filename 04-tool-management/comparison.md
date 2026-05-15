# Tool Management -- OpenClaw vs OpenHarness Comparison

> **TL;DR**
>
> Hai he co cung **invariant** -- tool la code, schema la contract, permission o ngoai -- nhung **implementation** khac nhau theo target user va process model. OpenClaw: plugin-process, RPC, 3-tier permission, manifest-declared side effects, hot reload. OpenHarness: in-process, async function, Pydantic, permission mode + path patterns, eager registry. Bang nay so sanh ngang 12 chieu de quyet dinh **lay y tuong nao** cho he ban tu build.

---

## 1. Bang so sanh 12 chieu

| Chieu | OpenHarness | OpenClaw |
|-------|-------------|----------|
| **Tool location** | Same process as loop | Plugin process, RPC to gateway |
| **Schema lib** | Pydantic 2 | TypeBox |
| **Registry type** | In-memory dict | Aggregated map o gateway, sub-registry per plugin |
| **Default tools** | 43 built-in shipped | None (plugin provides) |
| **Discovery** | `create_default_tool_registry` eager | Plugin connect via RPC, register on startup |
| **Permission layers** | 1 (PermissionChecker + path pattern) | 3+ (plugin manifest, agent manifest, policy hook) |
| **Approval flow** | Interactive prompt o CLI | `requireApproval` event xuong channel |
| **Side effect track** | Binary `is_read_only` | Multi-tag taxonomy `["fs:write", "db:delete"]` |
| **Hot reload** | No | Yes (plugin restart) |
| **Sandbox** | Path patterns | Process / Docker, scope+limits |
| **Tool result** | `ToolResult` frozen dataclass | `{ content, metadata, isError }` plain object |
| **MCP support** | Built-in `McpToolAdapter` | Plugin can wrap MCP |

---

## 2. Architecture diagram

### OpenHarness

```
+---------------------+
|  QueryEngine        |
|  (loop in process)  |
+---------------------+
         |
         | dict lookup
         v
+---------------------+
|  ToolRegistry       |
|  (in-memory dict)   |
+---------------------+
         |
         | invoke async fn
         v
+---------------------+
|  Tool instance      |
|  (BaseTool subclass)|
+---------------------+
```

1 process. Tool la code python. Direct function call.

### OpenClaw

```
+---------------------+         +-------+
|  Gateway (TS)       |         | LLM   |
|  - Aggregate tools  |<-API-->|       |
|  - Loop owner       |         +-------+
+---------------------+
         |
         | RPC (JSON-RPC)
         v
+---------------------+    +---------------------+
|  Plugin process 1   |    |  Plugin process N   |
|  - register tools   |    |  - register tools   |
|  - handler exec     |    |  - handler exec     |
+---------------------+    +---------------------+
```

N+1 process. Tool handler in plugin. RPC cho moi call.

---

## 3. Tradeoff sau hon

### Process boundary

**OH (same process)**:
- (+) Fast (no IPC)
- (+) Simple (no serialization)
- (-) Tool crash = engine crash
- (-) Khong hot reload
- (-) Khong sandbox by default

**OC (separate plugin)**:
- (+) Isolation (plugin crash != gateway crash)
- (+) Hot reload
- (+) Easy sandbox (different container)
- (-) Latency (RPC overhead ~5-10ms)
- (-) Serialization complexity

Verdict:
- Build solo / dev tool -> OH style
- Build multi-tenant / multi-channel -> OC style

### Schema lib

**Pydantic**:
- (+) Python idiomatic
- (+) Rich validation (validator decorators)
- (+) Wide ecosystem
- (-) Khong type tinh, runtime check only (Python nature)

**TypeBox**:
- (+) Schema + Type cung muc (TypeScript)
- (+) JSON Schema native
- (+) Compile-time check
- (-) Smaller ecosystem

Both adequate. Choice = host language.

### Tool count strategy

**OH "batteries-included"**:
- 43 tool out-of-box
- User: pip install -> co tat ca
- Onboarding fast
- Khoa cung -- doi `bash` impl phai fork

**OC "plugin-first"**:
- 0 tool core
- User: install plugin theo nhu cau
- Customizable cao
- Onboarding slow (must understand plugin model)

---

## 4. Khi nao "phai" theo cach OC?

| Yeu cau | Force OC pattern |
|---------|------------------|
| Multi-tenant (user khac nhau) | YES |
| Multi-channel (web + slack + ...) | YES |
| Plugin marketplace | YES |
| Hot reload tool ma khong restart | YES |
| Sandbox tool runtime | YES |
| Audit fine-grain | Strong yes |

Neu CHECK -> phai theo plugin model, RPC, tagged side effects.

---

## 5. Khi nao "phai" theo cach OH?

| Yeu cau | Force OH pattern |
|---------|------------------|
| 1 user, 1 process | YES |
| Tool can goi nhau noi bo (shared lib) | Easier voi OH |
| Khong infrastructure team | YES |
| Latency critical (<10ms) | YES |
| Local dev / CLI tool | YES |

---

## 6. Hybrid pattern -- borrow tu both

| Lay tu OH | Lay tu OC |
|-----------|-----------|
| BaseTool ABC contract | Tagged side effects |
| ToolResult frozen | requireApproval event |
| Pydantic input_model | Manifest opt-in optional tool |
| `is_read_only` method | Hot reload optional |
| in-process default tool | Plugin process for risky tool |

Build:
- Core tool (read_file, bash) in-process voi OH-style
- Risky tool (delete, network) in plugin voi OC-style isolation

---

## 7. Schema differences

### OH

```python
class ReadFileInput(BaseModel):
    path: str = Field(description="...", min_length=1)
    encoding: str = "utf-8"
```

`model_json_schema()` -> JSON Schema. Anthropic compat.

### OC

```typescript
const inputSchema = Type.Object({
    path: Type.String({ minLength: 1, description: "..." }),
    encoding: Type.Optional(Type.String({ default: "utf-8" })),
});
```

TypeBox -> JSON Schema. Cung Anthropic compat.

Schema **bytes ket qua** giong nhau cho Anthropic. Different DX, same wire format.

---

## 8. Result differences

### OH

```python
@dataclass(frozen=True)
class ToolResult:
    output: str
    is_error: bool = False
    metadata: dict = field(default_factory=dict)
```

Immutable. Type-checked. Test-friendly.

### OC

```typescript
return {
    content: "...",
    metadata: { ... },
    isError: false,
};
```

Plain object. Mutable. JavaScript norm.

---

## 9. Permission differences

### OH

```python
class PermissionChecker:
    def check(self, tool, args) -> CheckResult:
        if not args.path: return CheckResult.deny("missing path")
        if any(re.match(p, args.path) for p in SENSITIVE_PATH_PATTERNS):
            return CheckResult.deny("sensitive path")
        if tool.name in DENIED_TOOLS:
            return CheckResult.deny("denied")
        return CheckResult.allow()
```

1 checker, 3 mode. Path patterns hard-coded.

### OC

```typescript
// 4 layers in sequence
1. plugin manifest tools.allow/deny
2. agent manifest contracts.tools.required/optional/denied
3. registerTrustedToolPolicy callback
4. before_tool_call hook -> can require approval
```

Layered defense.

---

## 10. Sequence diagram -- 1 tool call

### OH

```
Loop --> Registry: get("read_file")
Registry --> Loop: ReadFileTool instance
Loop --> Pydantic: validate args
Pydantic --> Loop: ReadFileInput obj
Loop --> Checker: check(tool, args)
Checker --> Loop: allow
Loop --> Hook executor: PRE_TOOL_USE
HookExecutor --> Loop: Continue
Loop --> Tool: execute(args, ctx)
Tool --> Loop: ToolResult(output=...)
Loop --> Hook executor: POST_TOOL_USE
Loop --> History: append tool_result
```

Sync trong process. ~10ms.

### OC

```
Loop (gateway) --> ToolMap: lookup
ToolMap --> Loop: {pluginId, handlerId}
Loop --> TypeBox: validate args
TypeBox --> Loop: valid
Loop --> PolicyStack: evaluate(tool, args, ctx)
PolicyStack --> Loop: allow
Loop --> HookStack: before_tool_call
HookStack --> Loop: continue (or requireApproval)
Loop --RPC--> Plugin: invokeHandler(args)
Plugin --> Plugin: handler runs
Plugin --RPC--> Loop: { content, isError }
Loop --> HookStack: after_tool_call
Loop --> Channel: stream tool_use_complete event
Loop --> History: persist
```

Async cross process. ~20-50ms (RPC).

---

## 11. Test setup khac biet

### OH

```python
async def test_my_tool():
    tool = MyTool()
    result = await tool.execute(MyInput(...), FakeCtx())
    assert result.output == "..."
```

Truc tiep, fast.

### OC

```typescript
test("my plugin tool", async () => {
    const plugin = await spawnPlugin("./plugins/my-plugin");
    const result = await plugin.invokeTool("my_tool", { ... });
    assert.equal(result.content, "...");
    await plugin.shutdown();
});
```

Spin plugin process, slower, voi flake risk.

---

## 12. Mapping Amoiq -> OH/OC

Amoiq la **server backend** (Python, FastAPI, multi-tenant) -- so sanh:

| Amoiq | OH closer | OC closer |
|-------|-----------|-----------|
| Language Python | OH (Python) | -- |
| Multi-tenant | -- | OC |
| Tool in same process | OH | -- |
| Tool in plugin / separate | -- | OC |
| Audit critical | -- | OC |
| Cost critical | OH (no RPC) | -- |

**Verdict**: Amoiq hybrid: dung Python (OH ecosystem) + tenant isolation + audit tagging (OC patterns).

---

## 13. Related

- [concept-tool-as-contract](./concept-tool-as-contract.md) -- contract chung
- [openharness-base-tool](./openharness-base-tool.md) -- OH detail
- [openclaw-tool-registration](./openclaw-tool-registration.md) -- OC detail
- [openharness-tool-registry](./openharness-tool-registry.md) -- OH registry
- [openclaw-trusted-policy](./openclaw-trusted-policy.md) -- OC permission
- [side-by-side](../02-overview/side-by-side.md) -- so sanh overview

---

## Source pins

- `oh/src/openharness/tools/base.py` -- OH classes
- `oh/src/openharness/tools/__init__.py` -- OH registration
- `oc/docs/plugins/agent-tools.md` -- OC API
- `oc/docs/plugins/sdk-overview.md` -- OC architecture
