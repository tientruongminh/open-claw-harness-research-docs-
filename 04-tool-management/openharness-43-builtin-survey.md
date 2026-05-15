# OpenHarness -- Survey 43 built-in tools

> **TL;DR**
>
> OpenHarness ship voi **~43 built-in tool** chia 11 nhom: File (7), Shell (1), Search (3), Web (2), Media (2), Skill (3), Workflow (3), Async/Multi-agent (4), Cron (2), MCP (dynamic), Interactive (3). Tat ca dang ky qua `create_default_tool_registry` (`oh/src/openharness/tools/__init__.py`). Doc bang nay de biet **harness sẵn co gi** truoc khi tu viet tool moi.

---

## 1. Vi sao "ship batteries-included"?

Triet ly OpenHarness: **muon thay agent lam viec ngay**. Khong bat user phai viet `read_file` tu dau. Tools nay la "engineering harness" core -- cover ~80% nhu cau coding agent.

> "OpenHarness ships with batteries: file editing, shell, search, web, skills, sub-agents. Configure permission, get a working agent."
> -- `oh/README.md`

---

## 2. Bang day du 43 tool

### File tools (7)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `read_file` | Doc file noi dung, ho tro line range | YES |
| `write_file` | Ghi file, overwrite | NO |
| `edit_file` | Old/new string replace 1 lan | NO |
| `multi_edit` | Batch edit, atomic | NO |
| `glob` | Tim file theo pattern | YES |
| `ls` | List dir | YES |
| `delete_file` | Xoa file | NO |

### Shell tools (1)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `bash` | Run shell command, capture output | Conditional (xem `is_read_only` override) |

`bash.is_read_only` check command: `ls`, `cat`, `grep`... = read-only. `rm`, `mv`... = mutating.

### Search tools (3)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `grep` | Ripgrep wrapper, regex | YES |
| `glob` | File pattern match | YES |
| `code_search` | Semantic + keyword over indexed code | YES |

### Web tools (2)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `web_search` | Search engine query | YES |
| `web_fetch` | Fetch URL, return markdown | YES |

### Media tools (2)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `read_image` | Multimodal image read | YES |
| `read_pdf` | PDF -> text | YES |

### Skill tools (3)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `skill_list` | List skill co san | YES |
| `skill_read` | Doc skill detail | YES |
| `skill_invoke` | Goi skill | Conditional |

### Workflow tools (3)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `todo_write` | CRUD todo list | NO |
| `notebook_edit` | Edit Jupyter notebook | NO |
| `tool_search` | Meta-tool tim tool theo intent | YES |

### Async / Multi-agent (4)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `spawn_agent` | Tao sub-agent task | NO |
| `await_agent` | Cho sub-agent done | YES |
| `agent_status` | Check status | YES |
| `swarm_coordinate` | Coordinator goi swarm | NO |

### Cron / Schedule (2)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `cron_schedule` | Dat lich job | NO |
| `cron_list` | List jobs | YES |

### MCP (dynamic)

MCP adapter tao tool runtime tu MCP server. So luong tuy server -- xem [mcp-adapter-pattern](./mcp-adapter-pattern.md).

### Interactive (3)

| Tool | Mo ta | Read-only |
|------|-------|-----------|
| `ask_user` | Hoi user open-ended | NO |
| `ask_question` | Multiple choice | NO |
| `confirm` | Y/N confirm | NO |

---

## 3. Phan loai theo Pareto

### Top 5 dung 80% truong hop

1. `read_file`
2. `bash`
3. `edit_file`
4. `grep`
5. `glob`

Day la "essential" -- bat ki coding agent nao cung can.

### Top 5 dung 15% truong hop

6. `write_file`
7. `web_search`
8. `web_fetch`
9. `todo_write`
10. `multi_edit`

### Specialized (5%)

Skill, async, cron, multimodal -- chi 1 so workflow can.

---

## 4. Naming convention

OpenHarness theo style **snake_case verb_noun**:

| OK | Khong OK |
|----|----------|
| `read_file` | `ReadFile` |
| `web_search` | `webSearchTool` |
| `bash` | `runBashCommand` |

Vi sao? Model train tren snake_case (Python ecosystem). Ten cang gan voi function name cang de model recall.

---

## 5. Read-only mapping

| % | Sl |
|---|----|
| Hoan toan read-only | 23 |
| Conditional (depends on args) | 5 |
| Mutating | 15 |

Read-only bypass `before_tool_call` confirm trong `DEFAULT` mode -> ben hon. Xem [permission-modes](../10-governance-hooks/permission-modes.md).

---

## 6. So sanh voi OpenClaw

OpenClaw KHONG co built-in tool sẵn -- chi co tool framework va vai utility (`memory_search`, `confirm_action`). Tat ca tool functional do **plugin** dang ky qua `api.registerTool`.

Triet ly khac:

| | OpenHarness | OpenClaw |
|-|-------------|----------|
| Tool source | Core ships them | Plugin ships them |
| Replacement | Khong de doi `bash` | Co the swap plugin |
| Onboarding | Pip install -> co tat ca | Cai plugin -> co them |
| Customization | Subclass / new tool | Plugin manifest |

---

## 7. Khi nao tu viet tool moi?

Truoc khi viet, check 3 thu:

1. Da co built-in chua? (search bang nay)
2. Co MCP server lam viec do khong? (vi du: postgres, github, slack)
3. Co skill thay the duoc khong? (workflow-level, khong can code)

Neu deu khong -> viet tool moi. Xem [openharness-base-tool](./openharness-base-tool.md) cho contract.

---

## 8. Tool composition pattern

Tools nho composable hon tool to:

```
GOOD: read_file + edit_file + glob -- moi tool 1 viec
BAD: file_manager(operation="read"|"write"|"edit"|"list"|"glob") -- 1 tool lam tat ca
```

Vi sao? Model goi tool theo intent. Tool to -> args phuc tap -> de sai. Tool nho -> ten/desc ro -> model chinh xac hon.

---

## 9. Anti-pattern

> WARNING -- Khong tao tool wrap nhieu tool khac:
>
> ```python
> class DoEverythingTool:
>     async def execute(self, args, ctx):
>         if args.action == "read": ...
>         elif args.action == "write": ...
> ```
>
> Khong de model hieu. Tach.

> WARNING -- Khong dat ten tool trung suffix:
>
> `read_file_safe`, `read_file_v2`, `read_file_new` -- model confused. Pick 1, deprecate cu.

---

## 10. Related

- [openharness-base-tool](./openharness-base-tool.md) -- contract de viet tool moi
- [openharness-tool-registry](./openharness-tool-registry.md) -- noi 43 tool dang ky
- [mcp-adapter-pattern](./mcp-adapter-pattern.md) -- tool tu MCP
- [glossary-tools](../01-foundations/glossary-tools.md) -- inventory tom tat
- [tool-search-meta-tool](./tool-search-meta-tool.md) -- meta tool

---

## Source pins

- `oh/src/openharness/tools/__init__.py` -- create_default_tool_registry, register 43 tool
- `oh/src/openharness/tools/*.py` -- file rieng moi tool
- `oh/src/openharness/tools/tool_search_tool.py` -- tool_search
- `oh/README.md` -- "batteries-included" claim
