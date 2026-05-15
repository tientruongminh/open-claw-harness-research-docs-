# OpenHarness -- `ToolRegistry`

> **TL;DR**
>
> `ToolRegistry` (`oh/src/openharness/tools/base.py:60-100`) la mot **in-memory dict** map `name -> BaseTool`. 4 method cong khai: `register`, `get`, `list_tools`, `to_api_schema`. Tools dang ky **1 lan luc startup** (eager), lookup O(1) trong loop. Duplicate name silent override (anti-pattern -- nen wrap voi `safe_register`). Schema generation dynamic: moi turn loop goi `registry.to_api_schema()` de gan vao API request. Registry KHONG biet ve permission, hook, hay sandbox -- nhung lop do o ngoai.

---

## 1. Day du source

`oh/src/openharness/tools/base.py:60-100`:

```python
class ToolRegistry:
    """In-memory mapping of tool name to BaseTool instance."""

    def __init__(self):
        self._tools: dict[str, BaseTool] = {}

    def register(self, tool: BaseTool) -> None:
        self._tools[tool.name] = tool

    def get(self, name: str) -> BaseTool | None:
        return self._tools.get(name)

    def list_tools(self) -> list[BaseTool]:
        return list(self._tools.values())

    def to_api_schema(self) -> list[dict]:
        return [t.to_api_schema() for t in self._tools.values()]
```

Khoang 20 LOC. Co tinh **gon co y** -- registry chi lam 4 viec, khong hon.

---

## 2. Lifecycle

### Khoi tao

```python
from openharness.tools import create_default_tool_registry

registry = create_default_tool_registry(
    mcp_manager=mcp_mgr,  # optional
)
```

`create_default_tool_registry` (`oh/src/openharness/tools/__init__.py`) dang ky **43 built-in tool** + optional MCP adapter tools. Day la "factory" duy nhat de tao registry.

### Mo rong

```python
registry.register(MyCustomTool())
registry.register(AnotherTool(config=cfg))
```

Co the goi `register` bao nhieu lan tuy y. Khong co `unregister` -- thiet ke co chu y: tool stable trong suot session de prompt cache khong vo.

### Truyen vao engine

```python
engine = QueryEngine(
    tool_registry=registry,
    ...
)
```

`QueryEngine` giu reference, khong copy. Nen sau khi engine khoi tao, **khong sua registry nua**.

---

## 3. Schema generation

Moi turn, loop goi:

```python
tools_schema = context.tool_registry.to_api_schema()
api_response = await api_client.messages.create(
    model=...,
    messages=...,
    tools=tools_schema,  # array of dict
    ...
)
```

Schema cho **Anthropic API format**:

```json
[
  {
    "name": "read_file",
    "description": "Read a file from disk.",
    "input_schema": {
      "type": "object",
      "properties": {
        "path": {"type": "string"}
      },
      "required": ["path"]
    }
  },
  ...
]
```

Anthropic API validate schema khi nhan request. Neu model emit `tool_use` voi args khong match schema -> Pydantic se raise validation error o tang `_execute_tool_call`.

### Prompt cache implication

Tool schema nam o **stable head** cua prompt -- xem [prompt-cache-impact](./prompt-cache-impact.md). Add/remove tool giua session = **bust cache** = mat tien.

Quy tac: dang ky tools 1 lan, khong thay doi runtime.

---

## 4. Lookup trong loop

`run_query._execute_tool_call` (`oh/src/openharness/engine/query.py`):

```python
tool = context.tool_registry.get(tool_call.name)
if tool is None:
    return ToolResultBlock(
        tool_use_id=tool_call.id,
        content=f"Unknown tool: {tool_call.name}",
        is_error=True,
    )
```

Notice: **khong throw**. Tra ve ToolResultBlock `is_error=True` -- giu loop chay tiep, cho model self-correct.

Lookup O(1) (dict hash). Voi 43-50 tool, latency cuc ki khong dang ke.

---

## 5. `to_api_schema` chi tiet

```python
def to_api_schema(self):
    return [t.to_api_schema() for t in self._tools.values()]
```

`BaseTool.to_api_schema` (`oh/src/openharness/tools/base.py:35-57`):

```python
def to_api_schema(self):
    return {
        "name": self.name,
        "description": self.description,
        "input_schema": self.input_model.model_json_schema(),
    }
```

Pydantic auto-generate JSON Schema tu `input_model`. Khong can viet schema thu cong.

### Loi thuong gap

| Loi | Nguyen nhan | Fix |
|-----|-------------|-----|
| Model goi tool sai args | Description thieu vi du | Them example vao docstring |
| API tu choi schema | Pydantic ra co optional o sai cho | Set `default=None` thuc te |
| Model lap di lap lai tool | description khong ro return shape | Mo ta truoc va sau output |

---

## 6. `tool_search` meta-tool

Khi co `>50` tool, model khong nho het. `tool_search` (`oh/src/openharness/tools/tool_search_tool.py`) la **meta-tool** -- nhan query, return subset match.

Cach hoat dong:

```
User: "I need to read a config file"
Model: tool_search(query="read config file")
tool_search: returns [read_file, read_yaml, glob, ...]
Model: read_file(path="config.yaml")
```

Pattern nay tach **registry full** (luon tinh schema) khoi **prompt visible** (model nhin gi). Tuong duong "RAG cho tools".

---

## 7. Duplicate name -- anti-pattern

```python
registry.register(MyTool())   # name="bash"
registry.register(OtherTool())  # name="bash" -- OVERWRITES silently
```

OpenHarness khong warn, khong error. Tool thu hai chiem cho.

**Fix**: wrap register:

```python
def safe_register(registry, tool):
    if registry.get(tool.name) is not None:
        raise ValueError(f"Tool name conflict: {tool.name}")
    registry.register(tool)
```

Nen co linter/CI check ten tool unique trong toan codebase.

---

## 8. So sanh OpenClaw

| Khia canh | OpenHarness | OpenClaw |
|-----------|-------------|----------|
| Topology | Flat dict | Sub-registry per plugin, aggregate o gateway |
| Where | In-process | Gateway daemon |
| Tu dong load | `create_default_tool_registry` 1 lan | Plugin loader scan `plugins/` dir |
| Tool name namespace | Global | Per agent (binding qua manifest) |
| Hot reload | Khong | Plugin reload runtime |

OpenClaw phuc tap hon vi muc tieu sandbox plugin va multi-agent isolation. OpenHarness chap nhan flat vi 1 process.

---

## 9. Test registry

```python
def test_registry_register_get():
    r = ToolRegistry()
    t = MyTool()
    r.register(t)
    assert r.get(t.name) is t
    assert r.get("nonexistent") is None

def test_registry_schema_shape():
    r = ToolRegistry()
    r.register(MyTool())
    schemas = r.to_api_schema()
    assert isinstance(schemas, list)
    assert all("name" in s for s in schemas)
```

Test KHONG can mock LLM hay anything -- registry self-contained.

---

## 10. Anti-pattern

> WARNING -- Khong inject `tool_registry` vao tool execute:
>
> ```python
> # ANTI-PATTERN
> async def execute(self, args, ctx):
>     other = ctx.tool_registry.get("read_file")  # KHONG CO
>     return await other.execute(...)
> ```
>
> Tool khong duoc goi tool khac. Neu can chuoi nhieu tool -> dung sub-agent pattern (xem [sub-agent-coordinator](../08-multi-agent-sessions/sub-agent-coordinator.md)).

> WARNING -- Khong add/remove tool sau khi turn da bat dau:
>
> Schema cache se mismatch giua API request va model output -> validation error.

---

## 11. ADR lien quan

Quyet dinh dung **dict in-memory** thay vi DB:

- Simpler -- khong can migration
- Faster -- khong network call
- Stable -- tools la code, deploy theo binary
- Tradeoff -- khong hot-swap tool runtime (OK voi OH, khong OK voi OC plugin model)

Xem [ADR-04-tool-registry-as-dict](../12-design-decisions/adr-04-tool-registry-as-dict.md).

---

## 12. Related

- [concept-tool-as-contract](./concept-tool-as-contract.md) -- contract chung
- [openharness-base-tool](./openharness-base-tool.md) -- BaseTool ABC
- [openharness-43-builtin-survey](./openharness-43-builtin-survey.md) -- inventory 43 tool
- [openclaw-tool-registration](./openclaw-tool-registration.md) -- so sanh OC
- [tool-search-meta-tool](./tool-search-meta-tool.md) -- meta-tool
- [prompt-cache-impact](./prompt-cache-impact.md) -- vi sao stable matter

---

## Source pins

- `oh/src/openharness/tools/base.py:60-100` -- ToolRegistry class
- `oh/src/openharness/tools/base.py:35-57` -- BaseTool.to_api_schema
- `oh/src/openharness/tools/__init__.py` -- create_default_tool_registry
- `oh/src/openharness/tools/tool_search_tool.py` -- tool_search meta
- `oh/src/openharness/engine/query.py` -- _execute_tool_call lookup
