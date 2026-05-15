# MCP Adapter Pattern -- Bien MCP server thanh Tool

> **TL;DR**
>
> **MCP** (Model Context Protocol) la chuan **transport-level** cho phep agent ket noi voi server cung cap tool/resource. OpenHarness co `McpToolAdapter` (`oh/src/openharness/tools/mcp_adapter.py`) lam **wrapper**: 1 MCP tool -> 1 `BaseTool`. Tu do MCP tool xuat hien giong tool noi bo trong registry. OpenClaw co goi tuong duong cho plugin: plugin co the wrap MCP server -> expose tools. Pattern nay tach **discovery (MCP)** khoi **contract (BaseTool)** -- co the doi MCP server ma khong dung phai code agent.

---

## 1. MCP la gi?

MCP (Anthropic-led standard, ~2024) dinh nghia:

- **MCP Server**: process expose tools/resources qua JSON-RPC over stdio/HTTP
- **MCP Client**: agent harness consume server
- **Capabilities**: server declare gi minh co
- **Transport**: stdio, SSE, HTTP

Vi du MCP server pho bien: `mcp-server-github`, `mcp-server-postgres`, `mcp-server-filesystem`, `mcp-server-puppeteer`.

```
+----------+         +--------+         +-----------+
| Agent    | <-MCP-> | MCP    | <-API-> | External  |
| harness  | (JSON-  | server | (REST/  | service   |
|          |  RPC)   |        |  SDK)   |           |
+----------+         +--------+         +-----------+
```

---

## 2. Tai sao can adapter?

Agent harness da co `BaseTool` contract. MCP co contract khac (JSON-RPC `tools/list`, `tools/call`). Adapter convert giua 2 contract.

```
MCP server tool:
{
    "name": "create_issue",
    "description": "Create GitHub issue",
    "inputSchema": { "type": "object", ... }
}

McpToolAdapter wraps it ->

class _McpTool(BaseTool):
    name = "create_issue"
    description = "Create GitHub issue"
    input_model = pydantic_from_json_schema(...)

    async def execute(self, args, ctx):
        return await mcp_client.call_tool("create_issue", args.model_dump())
```

Adapter dong vai tro **proxy**.

---

## 3. `McpToolAdapter` trong OpenHarness

`oh/src/openharness/tools/mcp_adapter.py`:

```python
class McpToolAdapter(BaseTool):
    def __init__(self, mcp_client, tool_info):
        self.name = tool_info["name"]
        self.description = tool_info["description"]
        self.input_model = _dynamic_pydantic(tool_info["inputSchema"])
        self._client = mcp_client

    async def execute(self, args, ctx):
        try:
            result = await self._client.call_tool(
                self.name,
                args.model_dump(),
            )
            return ToolResult(output=str(result))
        except McpError as e:
            return ToolResult(output=str(e), is_error=True)
```

### Key insight

- `input_model` generate **dynamic** tu JSON Schema MCP -> Pydantic model
- `execute` la **passthrough** -- forward args, return result
- Error MCP -> ToolResult `is_error=True` (khong throw)

---

## 4. `McpManager`

`oh/src/openharness/mcp/manager.py`:

```python
class McpManager:
    def __init__(self):
        self.clients: dict[str, McpClient] = {}

    async def add_server(self, config: McpServerConfig):
        client = McpClient(config)
        await client.connect()
        self.clients[config.name] = client

    async def discover_tools(self) -> list[McpToolAdapter]:
        adapters = []
        for client in self.clients.values():
            tools = await client.list_tools()
            for t in tools:
                adapters.append(McpToolAdapter(client, t))
        return adapters
```

Luong:

```
1. Config MCP servers (e.g., ~/.openharness/mcp.json)
2. McpManager.add_server -> spawn process / connect
3. McpManager.discover_tools -> call tools/list per server
4. For each tool -> McpToolAdapter -> register vao ToolRegistry
```

---

## 5. Cau hinh

`~/.openharness/mcp.json`:

```json
{
    "servers": {
        "github": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-github"],
            "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
        },
        "postgres": {
            "command": "uvx",
            "args": ["mcp-server-postgres", "--db-url", "..."]
        }
    }
}
```

Spawn 2 process, ket noi qua stdio, expose tool MCP qua registry.

---

## 6. Naming collision

Neu 2 MCP server cung co tool `query`:

| Approach | Vi du | OH default |
|----------|-------|------------|
| Prefix server name | `github_query`, `postgres_query` | YES |
| Suffix server name | `query_github`, `query_postgres` | - |
| Raw name | `query` (1 server win) | - |

OpenHarness mac dinh **prefix server name**:

```python
adapter.name = f"{server_name}_{tool_info['name']}"
```

Tranh collision, model thay ro source.

---

## 7. Capabilities va metadata

MCP server co the declare:

- `tools` (cai chinh)
- `resources` (read-only blob)
- `prompts` (template prompt)

Adapter pattern hien tai (OH) chi handle `tools`. `resources` co the wrap thanh tool `get_resource`. `prompts` co the inject vao system prompt.

---

## 8. Lifecycle issues

### Server crash

Neu MCP server crash, tool call fail. `McpManager` co the:

- Auto-restart process
- Mark tool unavailable
- Return error gracefully

OpenHarness implement option (1) hoac (2) depending on config.

### Server slow

MCP server slow -> tool timeout. Tool wrapper enforce timeout:

```python
async def execute(self, args, ctx):
    try:
        result = await asyncio.wait_for(
            self._client.call_tool(...),
            timeout=30,
        )
    except asyncio.TimeoutError:
        return ToolResult(output="MCP timeout", is_error=True)
```

---

## 9. OpenClaw -- so sanh

OpenClaw KHONG co built-in MCP adapter (toi luc viet doc). Nhung pattern tuong duong:

- **Plugin la "MCP server" cua OC**: plugin process, RPC voi gateway
- Co the viet plugin **wrap MCP server**: plugin connect MCP, expose tools qua `api.registerTool`
- Result tuong duong, code structure khac

Plugin author can adapter layer rieng.

---

## 10. Pattern phai theo

### PATTERN -- Adapter chi proxy

Adapter KHONG them business logic. Chi convert format va forward.

### PATTERN -- Discovery 1 lan

Goi `discover_tools` luc startup, **khong** goi giua session (bust cache).

### PATTERN -- Graceful degradation

Khi MCP server down, return error result thay vi crash agent.

---

## 11. Anti-pattern

> WARNING -- Hard-code MCP tool name vao code agent:
>
> ```python
> result = await registry.get("github_create_issue").execute(...)  # BRITTLE
> ```
>
> Phu thuoc vao server name + tool name + prefix convention. Doi MCP server = code break. Hay de model decide qua tool calling.

> WARNING -- Adapter giu state:
>
> Adapter chi proxy. State (auth token, cache) thuoc ve MCP client, khong phai adapter.

> WARNING -- Khong validate MCP input schema:
>
> Neu MCP server tra schema invalid, adapter generate Pydantic model loi -> registry crash. Validate truoc khi wrap.

---

## 12. Khi nao dung MCP, khi nao tu viet tool?

| Truong hop | MCP | Tu viet |
|------------|-----|---------|
| Service co MCP server pho bien (GitHub, Postgres, ...) | YES | Khong can |
| Service la custom internal | Co the viet MCP server | OR viet BaseTool truc tiep |
| Tool can ctx noi bo (workspace, session) | Kho qua MCP | YES |
| Tool xai het thoi gian sec | Either | Either |
| Multi-tenant tool | MCP voi auth | Hoac BaseTool |

MCP cho **portability**. Tu viet cho **integration sau** voi harness.

---

## 13. Related

- [openharness-base-tool](./openharness-base-tool.md) -- contract adapter wrap
- [openharness-tool-registry](./openharness-tool-registry.md) -- noi adapter dang ky
- [openharness-43-builtin-survey](./openharness-43-builtin-survey.md) -- so sanh built-in vs MCP
- [glossary-core](../01-foundations/glossary-core.md) -- term MCP

---

## Source pins

- `oh/src/openharness/tools/mcp_adapter.py` -- McpToolAdapter
- `oh/src/openharness/mcp/manager.py` -- McpManager
- `oh/src/openharness/mcp/client.py` -- McpClient
- https://modelcontextprotocol.io -- MCP spec
