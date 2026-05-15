# How to Read This Vault

> **TL;DR**
>
> Vault này có ~150 note nhỏ thay vì 15 file dài. Có **7 audience persona** với reading path tương ứng, và **4 path theo thời gian** (30 phút → 1 tuần). Dùng [INDEX.md](../INDEX.md) làm cổng vào, đọc theo persona phù hợp, dwell chỗ cần và skim chỗ phụ. Không có ai bắt đọc tuần tự 14 chương.

---

## 1. Bảy persona — bạn là ai?

### A. Future-you tra cứu khi build/cải tiến Amoiq

**Mục tiêu**: Bạn đang sửa Amoiq, muốn biết "OpenClaw làm việc X thế nào?"

**Path**:

```
1. INDEX.md (3 phút)
2. 02-overview/side-by-side.md (10 phút)
3. Đi thẳng tới chương quan tâm
4. Đọc note "comparison.md" cuối chương để tóm
5. Mở 12-design-decisions để biết "tại sao OC làm vậy"
```

**Tip**: Cài Obsidian, mở folder này làm vault → search nhanh, graph view thấy được liên kết.

### B. Team member onboarding

**Mục tiêu**: Bạn vừa join team Amoiq/Amilogy, cần hiểu pattern team đang vay từ đâu.

**Path**:

```
1. INDEX.md
2. 01-foundations/* (tất cả 8 note, ~45 phút)
3. 02-overview/* (5 note one-pager)
4. 03-agent-loop/concept-the-loop + comparison
5. 04-tool-management/concept-tool-as-contract + comparison
6. 13-anti-patterns/* (skim, đọc kỹ vài cái "team từng dính")
```

Thời gian: nửa ngày để có vốn từ chung với team.

### C. Kỹ sư community tò mò

**Mục tiêu**: Bạn search GitHub gặp repo này, muốn biết "đáng đọc không?".

**Path**:

```
1. INDEX.md
2. 02-overview/philosophical-differences (tại sao 2 hệ chọn khác)
3. Pick 1 chương bạn quan tâm nhất, đọc concept + comparison
4. Skip phần còn lại nếu không cuốn
```

Khuyến nghị bắt đầu: nếu thích **architecture** → [philosophical-differences](../02-overview/philosophical-differences.md). Nếu thích **code** → [openharness-tour](../02-overview/openharness-tour.md).

### D. Researcher / AI student

**Mục tiêu**: Bạn nghiên cứu agent architecture cho paper / thesis / blog.

**Path**:

```
1. 01-foundations/what-is-a-harness
2. 02-overview/shared-principles (7-10 nguyên tắc chung)
3. 03-agent-loop/* (đọc đủ, 15 note)
4. 04-tool-management/* (đủ)
5. 05-context-memory/* (đủ)
6. 12-design-decisions/* (đọc 20 ADR)
7. 13-anti-patterns/* (đọc 20 cấm địa)
```

Thời gian: 1-2 ngày. Đầu ra: bạn có **vocab + framework đánh giá** mọi harness khác.

### E. Reviewer code/PR

**Mục tiêu**: Bạn review PR của teammate, cần đối chiếu pattern.

**Path**:

```
1. Search vault theo từ khoá trong PR
2. Đọc note pattern tương ứng
3. Check 13-anti-patterns có cấm địa nào dính không
4. Comment PR với link tới note (giúp team đồng bộ vocab)
```

Tip: Khi review, có thể paste link vault note vào PR comment.

### F. New hire onboarding (1 ngày)

**Mục tiêu**: Đọc 1 ngày, hiểu kiến trúc tổng thể đủ để nói chuyện với senior không bị mất tự tin.

**Path** (8 giờ):

```
Sáng (4h):
  - 01-foundations/what-is-a-harness, mental-model-the-seven-walls (1h)
  - 02-overview/openclaw-tour, openharness-tour, side-by-side (1.5h)
  - 03-agent-loop/concept-the-loop + lessons (1h)
  - Break, nghỉ ngơi

Chiều (4h):
  - 04-tool-management/concept-tool-as-contract + comparison (1h)
  - 05-context-memory/concept-five-layers + lessons (1h)
  - 10-governance-hooks/concept-three-walls (1h)
  - 13-anti-patterns/* skim hết (1h)
```

Đầu ra: bạn nắm 5/7 wall, biết 10 cấm địa, có thể đọc PR.

### G. Architect review (focus ADR + anti-pattern)

**Mục tiêu**: Bạn là tech lead/architect, đang quyết định "có vay design từ OC/OH cho hệ mình không?"

**Path**:

```
1. 02-overview/shared-principles (10 phút)
2. 12-design-decisions/* (đọc đủ 20 ADR, mỗi cái 5 phút → 100 phút)
3. 13-anti-patterns/* (đọc đủ 20 anti-pattern → 60 phút)
4. 11-rebuild-blueprint/mvp-architecture + order-of-build
```

Đầu ra: bạn có **decision matrix** "vay cái nào / bỏ cái nào", biện minh được trước team.

---

## 2. Bốn path theo thời gian

### Path 30 phút — "biết hệ làm gì"

```
INDEX.md
└── 02-overview/side-by-side.md
└── 01-foundations/glossary-core.md (skim)
```

Đủ để: gật gù khi nghe đồng nghiệp nói "OpenClaw có Gateway, OpenHarness thì không".

### Path 2 giờ — "hiểu kiến trúc chung"

```
01-foundations/* (4-5 note)
02-overview/* (đủ)
03-agent-loop/concept-the-loop + comparison
04-tool-management/concept-tool-as-contract + comparison
12-design-decisions/* (skim title 20 ADR, đọc kỹ 5 cái lớn)
```

Đủ để: thảo luận pattern, hỏi câu đúng trong design review.

### Path 1 ngày — "đủ vốn để build"

Xem persona F (new hire onboarding) ở trên.

### Path 1 tuần — "build minimal harness 300 LOC + viết blog"

```
Ngày 1-2: Path 1 ngày
Ngày 3: 11-rebuild-blueprint/mvp-architecture + module-1..5
Ngày 4: Tự code theo 11-rebuild-blueprint/minimal-harness-300-loc.md
Ngày 5: Test + so sánh với OpenHarness
Ngày 6: Đọc 13-anti-patterns/* và refactor harness của mình
Ngày 7: Viết blog / share team
```

Đầu ra: 1 harness ~300 dòng Python chạy được + 1 blog post + 1 hiểu sâu.

---

## 3. Sequence theo mục tiêu

### Mục tiêu: Build harness mới

```
11-rebuild-blueprint/mvp-architecture
  ↓
11/module-1-tool-registry
  ↓
11/module-3-query-loop
  ↓
03-agent-loop/concept-the-loop (đọc khi gặp khúc loop)
  ↓
04-tool-management/concept-tool-as-contract (khi gặp khúc tool)
  ↓
05-context-memory/concept-five-layers (khi cần memory)
  ↓
10-governance-hooks/concept-three-walls (khi cần safety)
  ↓
11/order-of-build (khi không biết kế tiếp làm gì)
```

### Mục tiêu: Fix bug Amoiq

```
13-anti-patterns/* (xem bug nằm trong cấm địa nào)
  ↓
Note "comparison.md" của chương liên quan (đối chiếu cách OC/OH làm đúng)
  ↓
Note pattern tương ứng để fix
```

### Mục tiêu: Thuyết phục manager đầu tư rebuild

```
12-design-decisions/* (đầy đủ 20 ADR có rationale + tradeoff)
  ↓
13-anti-patterns/* (chỉ ra hệ hiện tại dính cái gì)
  ↓
11-rebuild-blueprint/order-of-build (lộ trình từng bước, có thể incremental)
```

Slide deck: 1 slide / ADR, 1 slide / anti-pattern Amoiq dính, 1 slide roadmap = 30-40 slide tổng cộng.

### Mục tiêu: Trau dồi cho phỏng vấn AI Eng

```
02-overview/shared-principles (10 nguyên tắc chung)
03-agent-loop/* (vocab loop)
04-tool-management/* (vocab tool)
05-context-memory/concept-five-layers + openclaw-compaction-rules
10-governance-hooks/concept-three-walls
12-design-decisions/* (skim, hiểu rationale)
```

Khi phỏng vấn hỏi "How would you design X?" → bạn vẽ 7-walls, trỏ vào wall liên quan, nói tradeoff.

---

## 4. Reading graph (ASCII)

```
                            INDEX.md
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
        01-foundations    02-overview       11-rebuild
              │                 │                 │
              ▼                 │                 │
    ┌─────────┴─────────┐       │                 │
    ▼                   ▼       ▼                 ▼
   03-loop          04-tool   05-memory       06-prompt
    │                 │        │                 │
    │                 │        │                 │
    └───────┬─────────┴────────┴─────────────────┘
            │
            ▼
        07-models
            │
            ▼
        08-multi-agent
            │
            ▼
        09-gateway (chỉ OC) → 10-governance
                                    │
                                    ▼
                            12-ADR ─── 13-anti-patterns
                                    │
                                    ▼
                            A-references
```

Bạn có thể đi bất kỳ hướng nào. Mũi tên = "thường đọc note đó trước".

---

## 5. Tips Obsidian / GitHub

### Trong Obsidian

- Mở folder này làm vault → graph view sẽ thấy 14 cụm + node trung tâm là `concept-*.md`.
- Bật core plugin "Outgoing/Backlinks" → mỗi note có cột "ai link đến tôi".
- Search vault `>>`: gõ tag concept để filter.
- Pin INDEX và glossary-core lên sidebar.

### Trên GitHub web

- File markdown render đẹp.
- Relative link `[text](./path.md)` work; wikilink Obsidian `[[note]]` không work — vault này dùng Markdown chuẩn.
- Code block ASCII diagram render trong `<pre>` block ổn.
- Search GitHub: dùng query path filter `repo:tientruongminh/open-claw-harness-research-docs- "compaction"`.

### Fork vault

Nếu bạn fork vault, có thể:

- Thêm note `notes-mine/*.md` ngoài 14 chương (sẽ không xung đột rebase).
- Sửa note gốc → giữ PR mở để contribute back.
- Thêm note Amoiq-specific dưới folder mới `99-amoiq-applies/*.md` — note này áp pattern OC/OH vào codebase Amoiq.

---

## 6. Khi bạn lạc đường

- Không nhớ note nào nói gì → mở [glossary-core](./glossary-core.md).
- Quên cú pháp citation → [conventions](./conventions.md).
- Không biết viết note mới ra sao → copy [note-template](./note-template.md).
- Muốn thấy "toàn cảnh" → [INDEX.md](../INDEX.md).

---

## Related

- [INDEX](../INDEX.md) — bản đồ vault
- [conventions](./conventions.md) — quy ước
- [note-template](./note-template.md) — template để viết note mới
- [what-is-a-harness](./what-is-a-harness.md) — bài đầu nên đọc
