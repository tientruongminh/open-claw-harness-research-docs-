# OpenClaw -- Memory Plugin Slots

> **TL;DR**
>
| **Slot** la 1 contract tap hop tool memory; **Plugin** la implementation cu the lap vao slot. OC dinh nghia 5 slot chinh: **memory-core** (search), **QMD** (queryable markdown), **Honcho** (third-party), **LanceDB** (vector), **Memory Wiki**. Slot pattern = swap memory backend khong sua agent code. Lap 1 plugin -> tools `memory_search`, `memory_add`, ... tu dong available.

---

## 1. Slot vs Plugin

| | Slot | Plugin |
|-|------|--------|
| Definition | Abstract contract | Concrete implementation |
| Example | "Vector search slot" | "LanceDB plugin lap vao slot" |
| Choose | 1 per agent | Plugin chua cai dat |
| Swap | Change config | Install different package |

---

## 2. 5 slot phong dau

### Slot 1: memory-core (default search)

Contract:

- `memory_search(query, limit)`
- `memory_add(content)`
- `memory_remove(id)`
- `memory_edit(id, content)`

Default plugin: built-in `memory-core` -- file-based + simple keyword.

### Slot 2: QMD (Queryable Markdown)

Contract:

- `memory_query(filter)` -- structured query
- `memory_list(prefix)` -- list slug

Default: built-in QMD -- markdown files voi YAML frontmatter.

### Slot 3: Semantic search

Contract:

- `memory_search_semantic(query, top_k)`
- `memory_index(content)`

Plugin: LanceDB (default), Qdrant, Honcho.

### Slot 4: Memory Wiki

Contract:

- `wiki_read(page)`
- `wiki_link_graph()`
- `wiki_search(query)`

Plugin: built-in Memory Wiki -- markdown + inter-link.

### Slot 5: Compaction summarizer

Contract:

- `compaction_summarize(messages)` -> summary text

Plugin: LLM-based default. Co the swap voi rule-based or different model.

---

## 3. Lap plugin

Plugin manifest:

```json
{
    "id": "lance-memory",
    "slots": ["semantic-search"],
    "tools": ["memory_search_semantic", "memory_index"],
    "config": {
        "dbPath": "~/.openclaw/lancedb"
    }
}
```

Gateway:

1. Load plugin -> verify slots fit
2. Register tools provided
3. Route memory_search call -> plugin handler

User config which plugin in agent manifest:

```yaml
agent:
    memory:
        slots:
            search: memory-core
            semantic-search: lance-memory
            summarizer: anthropic-summarizer
```

---

## 4. Multiple plugins same slot

Conflict resolution:

| Approach | Detail |
|----------|--------|
| Last wins | New plugin overrides |
| Explicit | Agent config picks one |
| Fail loud | Refuse to load |

OC: explicit, agent config required khi conflict.

---

## 5. Plugin lifecycle

```
1. Plugin install (npm install / package)
2. Plugin register slots qua manifest
3. Agent config -> assign slot -> plugin
4. Gateway boot:
   - load plugin process
   - call plugin.init()
   - aggregate tools
5. Runtime: tool call routes to right plugin
```

Hot swap:

```
6. User: /memory plugin install qdrant
7. Gateway: spawn new plugin process
8. Agent restart session (slot change requires fresh session)
```

---

## 6. Tradeoff -- 5 slot

| Slot | Pros | Cons |
|------|------|------|
| memory-core (file) | Simple, no dep | Slow with > 10K notes |
| QMD | Structured query | Markdown schema rigid |
| LanceDB | Fast semantic | Need embedding model |
| Honcho | Managed, multi-user | Cloud dep |
| Memory Wiki | Visual, linkable | Manual maintenance |

Most installs: memory-core + LanceDB. Wiki for analyst use.

---

## 7. OH so sanh

OH **khong** co slot architecture. Memory built-in -- file based + slug. Khong swap.

Tradeoff:

| | OH | OC |
|-|----|----|
| Setup | 0 (built-in) | Plugin config |
| Swap | Khong | Yes |
| Performance scale | Limited | Plug in fast backend |
| Onboarding | Easy | Steep |

OH chap nhan limit cho single-user. OC scale qua plugin.

---

## 8. Pattern phai theo

### PATTERN -- Default file-based

memory-core la default. Onboarding khong yeu cau extra setup.

### PATTERN -- Slot contract minimal

Slot dinh nghia ~3-5 tool. Khong over-define interface.

### PATTERN -- Plugin self-contained

Plugin tu lo lifecycle (DB connection, index build). Khong inject vao agent.

---

## 9. Anti-pattern

> WARNING -- Multiple plugin same slot, no config:
>
> Behavior unpredictable. Always explicit.

> WARNING -- Plugin viet trnh file system khac slot's:
>
> Vi du semantic-search plugin viet MEMORY.md -> conflict voi memory-core. Stay in own lane.

> WARNING -- Slot change mid-session:
>
> Mat data luc swap (different schemas). Always fresh session.

---

## 10. Related

- [openclaw-memory-md-vs-daily](./openclaw-memory-md-vs-daily.md) -- default memory
- [openclaw-dreams](./openclaw-dreams.md) -- consolidation
- [chapter 9 plugin-lifecycle](../09-gateway-channels/plugin-lifecycle.md)
- [chapter 11 minimal-harness](../11-rebuild-blueprint/minimal-harness-300-loc.md) -- skip slot

---

## Source pins

- `oc/docs/plugins/memory-plugins.md` -- slot architecture
- `oc/docs/concepts/memory.md` -- slot enumeration
