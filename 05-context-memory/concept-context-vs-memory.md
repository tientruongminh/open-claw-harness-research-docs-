# Context vs Memory -- Hai Khai Niem De Lan

> **TL;DR**
>
> **Context** = thu model **thay** trong 1 turn (system prompt + history snapshot + injection). **Memory** = thu **survive** qua nhieu turn / session. Hai lop nay rat de lan vi cung "trang thai" cua agent, nhung lifecycle khac han. Context la **build moi turn**, Memory la **persist va load**. Tach ro = code clean, debug duoc, scale duoc.

---

## 1. Dinh nghia chinh xac

| | Context | Memory |
|-|---------|--------|
| **Sống** | 1 turn (1 LLM call) | Nhieu turn / nhieu session |
| **Lưu o đâu** | RAM (string sap goi API) | File / DB / vector index |
| **Doi luc nao** | Moi turn (build moi) | Khi tool ghi memory hoac compaction |
| **Vai tro** | Input cho LLM | State / knowledge / personality |
| **Vi du** | "Today's user message + 5 last turns" | "User name = Alice, prefers Vietnamese" |
| **Token cost** | Counted moi request | Khong, only khi load vao context |

---

## 2. Vi sao de lan?

Vi:

- Ca hai deu la "trang thai cua agent"
- Context **load tu Memory** -> overlap
- Code 1 list `messages` nhin nhu memory nhung su dung nhu context
- Memory file co the dien vao context (bootstrap injection)

```
[Memory layer]
    MEMORY.md
    memory/2025-01-15.md
    session-001.jsonl
        |
        | load + filter
        v
[Context for this turn]
    system prompt + recent messages + MEMORY.md injection
```

Hai lop ket noi nhung **rieng biet ve trach nhiem**.

---

## 3. Vai vi du de phan biet

| Tinh huong | La Context hay Memory? |
|------------|------------------------|
| User vua nhan "hello" | Context (in current turn message list) |
| User noi ten minh la "Alice" 5 turn truoc | Context (van trong 5-message window) |
| User noi ten minh la "Alice" 100 turn truoc | Memory (qua window, can load tu MEMORY.md) |
| Agent vua call read_file tra "x.txt" | Context (tool result in current turn) |
| Workspace cwd | Context (system prompt injection) -- nhung **derive** tu file system la "Memory ngam" |
| Conversation history full JSONL | Memory (persist) -- subset cua no la Context |

---

## 4. Boundary giua hai lop

```
+---------------------------+
|  MEMORY (persistent)      |
|  - JSONL transcript       |
|  - MEMORY.md              |
|  - memory/*.md            |
|  - vector index           |
+---------------------------+
            |
            | load + filter + format
            v
+---------------------------+
|  CONTEXT (volatile, build moi turn) |
|  - system prompt          |
|  - recent message window  |
|  - bootstrap injection    |
|  - current user message   |
+---------------------------+
            |
            | feed
            v
        LLM call
```

---

## 5. Context = read-only view cua Memory

Quan trong: **Context khong sua Memory truc tiep**. Tool moi viet Memory.

```
LLM emit -> tool_use -> tool executes (writes Memory) -> tool_result -> next turn loads Memory anew
```

Khong bao gio "agent set memory" qua thinking. Phai qua tool call (vi du `memory_add`).

---

## 6. OpenClaw layered

`oc/docs/concepts/memory.md` chia 5 lop:

1. **Session transcript** -- `JSONL` per session
2. **MEMORY.md** -- core memory, bootstrap-injected
3. **Daily notes** -- `memory/YYYY-MM-DD.md`, tool-searchable
4. **Dreams** -- `DREAMS.md` background consolidation
5. **Memory plugins** -- semantic search, wiki

Lop 1, 2 vao **Context** bootstrap. Lop 3, 4, 5 chi vao Context qua **tool call** (`memory_search`, `memory_read`).

---

## 7. OpenHarness layered

OH tuong tu:

1. **`_messages` in-process** -- live transcript
2. **JSONL transcript** -- persist
3. **`MEMORY.md`** -- bootstrap-injected
4. **`memory/<slug>.md`** -- on-demand
5. **Auto-dream consolidation**

---

## 8. Pitfall pho bien

> WARNING -- Dien "memory" vao context moi turn:
>
> Bootstrap injection moi turn = 10K token vao prompt = ton tien. Lay vao bootstrap chi cai **critical**. Phan **niche** lay theo on-demand qua tool.

> WARNING -- Lap lai memory trong tool result + bootstrap:
>
> Memory file co 1 lan, nhung tool `memory_search` cung tra back -> duplication. Loop khong dedupe -> model confuse.

> WARNING -- Memory write trong middleware/hook:
>
> Vi pham nguyen tac. Memory write **chi qua tool**, audit-able.

---

## 9. Pattern phai theo

### PATTERN -- 1 source of truth

JSONL transcript la **canonical**. In-memory list la cache. Memory file la summary. Khong contradict.

### PATTERN -- Compute Context tu Memory

Moi turn: load Memory -> chon subset -> format thanh Context. Khong giu Context lau.

### PATTERN -- Memory write co flush

Sau tool memory_add -> fsync ngay. Khong cache.

---

## 10. Mental check

Tu hoi:
- "Cai nay dien vao prompt moi turn?" -> Context
- "Cai nay survive khi process restart?" -> Memory
- "Cai nay user explicit add?" -> Memory
- "Cai nay LLM emit?" -> Context (vao History -> Memory)

---

## 11. Related

- [five-layers-of-memory](./five-layers-of-memory.md) -- chi tiet 5 lop
- [openclaw-session-transcript](./openclaw-session-transcript.md) -- OC layer 1
- [openharness-messages-source-of-truth](./openharness-messages-source-of-truth.md) -- OH layer 1
- [bootstrap-injection-pattern](./bootstrap-injection-pattern.md) -- Memory -> Context
- [chapter 6 system-prompt-assembly](../06-prompt-skills/system-prompt-assembly.md) -- Context build

---

## Source pins

- `oc/docs/concepts/memory.md` -- 5 layer
- `oh/src/openharness/memory/manager.py`
- `oh/src/openharness/engine/query_engine.py:_messages`
