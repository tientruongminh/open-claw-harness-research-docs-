# Conventions

> **TL;DR**
>
> Mọi note trong vault phải tuân thủ checklist 8 mục: TL;DR, body, source pin, citation density, code snippet rule, ASCII-only diagram, cross-link format, related. Note nào thiếu = note **hỏng**, cần fix trước khi merge. Kèm template ở [note-template](./note-template.md) để copy-paste khởi tạo note mới.

---

## 1. File & folder naming

| Quy ước | Ví dụ |
|---------|-------|
| Folder chương: `NN-<topic-slug>/` | `03-agent-loop/` |
| Note slug: `<noun-phrase>.md`, kebab-case | `concept-the-loop.md` |
| Prefix `concept-` | Note giới thiệu khái niệm 1 chương |
| Prefix `openclaw-` / `openharness-` | Note kỹ thuật theo hệ |
| Suffix `-comparison.md` | Note so sánh |
| Suffix `-lessons.md` | Note bài học |
| ADR: `adr-NNN-<slug>.md` | `adr-001-loop-per-process.md` |
| Anti-pattern: `ap-NN-<slug>.md` | `ap-01-manager-of-managers.md` |
| Files KHÔNG có dấu cách, KHÔNG underscore (trừ trong code ref) |

---

## 2. Cấu trúc bắt buộc của mỗi note

Mọi note BẮT BUỘC có 8 thành phần. Thiếu = lỗi.

```
1. H1 title           (tên note, ngắn, không số thứ tự)
2. TL;DR block        (3-5 dòng, in quote)
3. Section H2 chính   (1-N sections)
4. ASCII diagram nếu khái niệm cần
5. Critical excerpt   (chỉ nếu cần source verify — không bắt buộc)
6. Lessons / pitfalls (nếu note technical)
7. Related            (danh sách link)
8. Source pins        (cuối note, list path:line đã cite)
```

### Mẫu TL;DR

````markdown
> **TL;DR**
>
> 3-5 dòng cô đọng. Một câu nêu đối tượng, một câu nêu thực chất, một câu nêu hệ quả. Không có "blah blah". Đọc TL;DR đủ biết note nói gì.
````

### Mẫu Related

```markdown
## Related

- [note-slug](../path.md) — mô tả 1 dòng tại sao link
- [note-slug](../path.md) — ...
```

---

## 3. Source pin format

Trích dẫn nguồn dùng định dạng:

```
oc/<relative-path>:<line>     (cho OpenClaw)
oh/<relative-path>:<line>     (cho OpenHarness)
```

### Khi cite

- **Cuối note**: list mọi source pin dưới section `Source pins`.
- **Trong narrative**: inline khi claim cần verify, e.g.

```markdown
OpenHarness dùng `BaseTool` ABC làm hợp đồng (`oh/src/openharness/tools/base.py:35-90`).
```

- **Không over-cite**: trung bình 1 source pin / 5-10 dòng narrative. Quá ít = thiếu verify. Quá nhiều = noise.

### Khi không cần cite

- Knowledge chung (e.g. "ReAct paper 2022").
- Suy diễn từ nhiều claim đã cite trước đó trong note.
- Định nghĩa từ điển (cite glossary thay vì source code).

---

## 4. Code snippet rule

3 mức code:

### Mức 1 — Inline pseudo-code

Khi minh hoạ concept, dùng pseudo-code ngắn (5-20 dòng), language-neutral hoặc giống language gốc nhưng giản lược:

````markdown
```python
class BaseTool:
    name: str
    description: str
    
    async def execute(self, args, ctx) -> ToolResult:
        ...  # mỗi tool override
```
````

→ **Không** đầu file cite line range. Đây là minh hoạ.

### Mức 2 — Critical excerpt

Khi cần verify nguyên văn (e.g. ABC class signature, hook decision semantic, error pattern list), dùng:

````markdown
### Critical excerpt

> `oh/src/openharness/tools/base.py:35-57`

```python
class BaseTool(ABC):
    name: str
    description: str
    input_model: type[BaseModel]
    is_read_only: bool = False

    @abstractmethod
    async def execute(
        self, arguments: BaseModel, context: ToolExecutionContext
    ) -> ToolResult: ...

    def to_api_schema(self) -> dict[str, Any]: ...
```
````

→ **CÓ** cite line range ở đầu. Đoạn nguyên văn, không sửa.

### Mức 3 — Buildable code

Trong note `11-rebuild-blueprint/minimal-harness-300-loc.md` và `extension-*.md`, code phải **chạy được**. Cite chính xác imports, chú thích đoạn nào lấy ý từ source nào.

### Quy tắc chung

- Code block phải có language tag (`python`, `typescript`, `bash`, `json`).
- Không indent code block (always start at column 0).
- Không bao code block bằng parentheses.

---

## 5. Diagram

### Ưu tiên ASCII

```
+-------+      +-------+
|   A   |----->|   B   |
+-------+      +-------+
```

Lý do:

- Render ở **mọi nơi** (GitHub, Obsidian, plain text).
- Không cần plugin.
- Diff được trong git.

### Khi cần Mermaid

Chỉ dùng khi diagram quá phức tạp cho ASCII (state machine 10+ node, sequence 5+ lane). Đặt cuối note, label rõ.

````markdown
```mermaid
sequenceDiagram
    User->>Channel: message
    Channel->>Loop: IntakeEvent
    Loop->>Model: completion
    Model-->>Loop: tool_call
    Loop->>Tool: execute
    Tool-->>Loop: ToolResult
```
````

### Không dùng

- Image embed (binary, không diff được, render khác nhau giữa platform).
- LaTeX block (Obsidian render khác GitHub).

---

## 6. Cross-link format

### Internal vault link

Markdown chuẩn, **relative path**:

```markdown
[concept-the-loop](../03-agent-loop/concept-the-loop.md)
```

KHÔNG dùng wikilink `[[name]]` (gãy trên GitHub web view).

### Anchor

Khi cần link tới section:

```markdown
[seven-walls — Wall 4 Memory](./mental-model-the-seven-walls.md#5-wall-4--memory)
```

Lưu ý: anchor GitHub khác Obsidian cho ký tự đặc biệt. Test trước khi commit.

### External link

```markdown
[ReAct paper](https://arxiv.org/abs/2210.03629)
```

Vault này hạn chế external link để giữ self-contained.

---

## 7. Decision / Pattern / Anti-pattern callout

### Pattern (positive)

```markdown
✅ **Pattern: Tool là code, không phải data.**

Lý do: name immutable + schema typed + permission outside tool → an toàn + cache stable.
```

### Anti-pattern (negative)

```markdown
⚠️ **Anti-pattern: Manager-of-managers.**

Triệu chứng: BaseAgent → ChatAgent → ToolAgent → RetryAgent. Để gọi 1 tool đi qua 8 file.
Hệ quả: debug = đọc 50 file log.
```

### Decision table

```markdown
| Khi nào | Chọn |
|---------|------|
| Cần ID precise (UUID, hash) trong history | preserve (KHÔNG mask) |
| Cần giữ context tổng thể nhưng cắt độ dài | compaction (KHÔNG pruning) |
```

---

## 8. Citation density rule

| Mức density | Khuyến nghị |
|-------------|-------------|
| < 1 cite / 20 dòng | THIẾU verify, reader không kiểm tra được |
| 1 cite / 5-10 dòng | **CHUẨN** |
| > 1 cite / 3 dòng | NOISE, reader bỏ qua |

Khi cảm thấy "đoạn này không có cite" → 2 lựa chọn:

1. Thêm cite (nếu claim cần verify).
2. Đổi sang "concept" / "inference" — không cần cite.

---

## 9. Tiếng Việt vs English

### Narrative tiếng Việt

Body chính tiếng Việt tự nhiên. Mục đích vault là dạy + tra cứu nhanh, tiếng Việt hợp với reader chính.

### Tech term inline English

KHÔNG dịch các từ này (giữ nguyên):

- harness, agent, tool, channel, session, transcript, prompt, hook, callback
- workspace, sandbox, plugin, manifest, contract
- compaction, pruning, dreaming, bootstrap
- provider, model, runtime, auth profile, fallback, cooldown
- read-only, allowlist, denylist, permission mode

### Câu ví dụ

> OpenClaw đăng ký tool qua `api.registerTool(...)`, mỗi plugin **có thể** có nhiều tool. Sau khi register, harness đẩy schema tool vào prompt cache để model nhìn thấy.

→ "đăng ký", "có thể" tiếng Việt; "tool", "plugin", "schema", "cache" giữ nguyên English.

---

## 10. Last verified (optional)

Note nào sensitive về source (e.g. cite line range cụ thể) có thể thêm dòng cuối:

```markdown
*Last verified: 2026-05-16 against oh@main, oc@main (no commit hash captured)*
```

Nếu không có → reader hiểu source pin có thể drift theo thời gian.

---

## 11. Checklist trước khi commit note

```
[ ] H1 title rõ, không số thứ tự
[ ] TL;DR 3-5 dòng
[ ] Body có section H2 logic
[ ] ASCII diagram nếu cần (concept note BẮT BUỘC có 1)
[ ] Source pin density 1/5-10 dòng (ở phần technical)
[ ] Critical excerpt (nếu có) cite line range chính xác
[ ] Code block có language tag
[ ] Cross-link Markdown chuẩn (./path.md)
[ ] Related section ở cuối
[ ] Source pins section ở cuối
[ ] Spell-check (Việt + Anh)
```

---

## 12. Khi cần update note đã merge

- Source code thay đổi → cập nhật line range, ghi note `*Updated YYYY-MM-DD*`.
- Concept thay đổi → tạo note mới `<slug>-v2.md`, deprecate cũ.
- Sai logic → fix in-place, ghi changelog ở cuối.

---

## Related

- [note-template](./note-template.md) — template để copy
- [glossary-core](./glossary-core.md) — vocab
- [INDEX](../INDEX.md) — overall map
