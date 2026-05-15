# `tool_search` Meta-Tool -- RAG cho Tools

> **TL;DR**
>
> Khi co `>50 tool`, system prompt nang den muc cham va tokens phi pham. **`tool_search`** la meta-tool: nhan query, tra ve subset tool match theo intent. Model goi `tool_search("read config file")` -> nhan back `[read_file, read_yaml, glob]`. Pattern nay tach **registry full** (always loaded) khoi **prompt visible** (chi default + on-demand). Tuong tu RAG: registry = corpus, query = retrieval, tool emit = generation.

---

## 1. Tai sao can?

### Van de scale tool count

| So tool | Token system prompt | Cache hit | Time-to-first-token |
|---------|--------------------|-----------|--------------------|
| 5 | ~1K | OK | Nhanh |
| 20 | ~3K | OK | OK |
| 50 | ~8K | Cham hon | OK voi cache |
| 100 | ~16K | Cham | Cham |
| 200+ | ~32K | RAT cham | Khong work |

>50 tool = system prompt qua nang. Model phai parse all tool spec moi turn -> lang phi.

### Hon nua

- Model **forgets** tool xa cuoi list (recency bias)
- Description trung lap gay confuse
- Tool ngu nguyen voi context khong duoc dung

---

## 2. Pattern -- 2 tier visibility

```
ToolRegistry (full)
+-----------+-----------+-----------+
| read_file | bash      | grep      |
| ...       | ...       | ...       |
+-----------+-----------+-----------+
   (200 tools)

         |
         | "default expose"
         v

Prompt visible (subset)
+-----------+-----------+
| tool_search | basic 5 |
+-----------+-----------+
   (6 tools always visible)

         |
         | model: tool_search("...")
         v

Search result (on-demand)
+-----------+-----------+
| match tool 1, 2, 3    |
+-----------+-----------+
   (returned in tool_result content)
```

Sau khi `tool_search`, model thay tool moi va co the goi.

---

## 3. Implementation OpenHarness

`oh/src/openharness/tools/tool_search_tool.py`:

```python
class ToolSearchInput(BaseModel):
    query: str = Field(description="Natural language description of needed tool")
    limit: int = 5

class ToolSearchTool(BaseTool):
    name = "tool_search"
    description = "Search available tools by intent"
    input_model = ToolSearchInput

    def __init__(self, registry):
        self._registry = registry

    async def execute(self, args, ctx):
        results = self._search(args.query, args.limit)
        return ToolResult(output=self._format(results))

    def _search(self, query, limit):
        # Simple keyword match -- can upgrade to embedding similarity
        tools = self._registry.list_tools()
        scored = [(t, self._score(t, query)) for t in tools]
        scored.sort(key=lambda x: x[1], reverse=True)
        return [t for t, s in scored[:limit] if s > 0]
```

### Scoring

Co the la:

- Keyword match (substring trong name/description)
- TF-IDF tren tool description corpus
- Embedding similarity (heavyweight nhung accurate hon)

OH dung **keyword match** mac dinh -- simple, fast, no extra dep.

---

## 4. Format result cho model

Tool_search return text co structure cho model parse:

```
Found 3 tools matching "read config file":

1. read_file
   - Read a file from disk
   - Args: path (str), encoding (str, default utf-8)

2. read_yaml
   - Read and parse YAML file
   - Args: path (str)

3. glob
   - Find files matching pattern
   - Args: pattern (str), root (str)

To use, call the tool directly. If none match, refine your query.
```

Model thay format nay -> hieu cach goi tool tiep theo.

---

## 5. Default expose set

Cau hinh tool nao visible mac dinh:

```python
DEFAULT_EXPOSED = [
    "tool_search",    # always
    "read_file",      # most common
    "bash",
    "grep",
    "glob",
    "todo_write",
]
```

Tool khac in registry nhung **khong** trong API schema gui tu turn 1. Chi xuat hien khi model search ra va goi.

> Note: OH hien tai mac dinh expose **all tool** vi co <50 tool. Pattern `tool_search` la **upgrade path** khi grow >50.

---

## 6. OpenClaw -- approach khac

OpenClaw cung co the implement pattern nay nhung qua **plugin tool**:

```typescript
api.registerTool({
    name: "tool_search",
    handler: async ({ args, ctx }) => {
        const allTools = ctx.gateway.listToolsForAgent(ctx.agentId);
        const matches = scoreAndFilter(allTools, args.query, args.limit);
        return { content: formatResults(matches) };
    },
});
```

Tao plugin "meta-tools" expose `tool_search`. Agent manifest opt-in.

---

## 7. Tradeoff

| Pros | Cons |
|------|------|
| Giam token system prompt | Them turn (search truoc, dung sau) |
| Model focus tool ung dung | Model co the khong tim ra tool |
| Scale ve 100s tool | Search quality matter (keyword vs embedding) |
| Cache hit on stable default set | Cache thay doi neu add/remove default |

Worth khi **>50 tool** hoac model behavior thay doi xau khi list lon.

---

## 8. Embedding upgrade

```python
class ToolSearchToolEmbedding(BaseTool):
    def __init__(self, registry, embedder):
        self._registry = registry
        self._embedder = embedder
        self._index = self._build_index()

    def _build_index(self):
        return {
            t.name: self._embedder.embed(f"{t.name}: {t.description}")
            for t in self._registry.list_tools()
        }

    async def execute(self, args, ctx):
        query_vec = await self._embedder.embed(args.query)
        scored = [
            (name, cosine(query_vec, vec))
            for name, vec in self._index.items()
        ]
        ...
```

Quality cao hon, latency va cost cao hon. Tradeoff.

---

## 9. Pattern phai theo

### PATTERN -- Lazy expose for niche tool

Tool dung 1 lan / session (`bench_run`, `db_migrate`) -> khong expose default. Chi `tool_search` ra duoc.

### PATTERN -- Tool name & description verbose

Vi search dua tren text -> tool description phai chua tu khoa thuong dung:

```python
description = "Read file from disk. Useful for: opening text file, reading config, loading code, inspecting log"
```

Tang chance match.

### PATTERN -- Log search miss

Khi tool_search return rong, log query. Sau co the train better keyword set hoac add alias.

---

## 10. Anti-pattern

> WARNING -- Default expose 50 tool, them tool_search:
>
> Khong giup gi. Tool_search co y nghia khi default expose **giam**.

> WARNING -- Search return tat ca tool:
>
> Defeat purpose. Limit ket qua (5-10).

> WARNING -- Tool_search la tool destroy cache:
>
> Result content khac moi turn (tuy query) -> tool_result content thay doi -> nhung **OK** vi tool_result o cuoi history, khong phai stable head.

---

## 11. Khi nao implement

| Trang thai | Implement tool_search? |
|------------|------------------------|
| 5-20 tool | KHONG can |
| 20-50 tool | Optional, monitor latency |
| 50-100 tool | NEN |
| 100+ tool | BAT BUOC + embedding |

---

## 12. Related

- [openharness-tool-registry](./openharness-tool-registry.md) -- registry support
- [openharness-43-builtin-survey](./openharness-43-builtin-survey.md) -- 43 built-in
- [prompt-cache-impact](./prompt-cache-impact.md) -- vi sao stable matter
- [chapter 5 rag-pattern](../05-context-memory/rag-pattern-vs-injection.md) -- RAG general

---

## Source pins

- `oh/src/openharness/tools/tool_search_tool.py` -- implementation OH
- `oh/src/openharness/tools/__init__.py` -- register default
