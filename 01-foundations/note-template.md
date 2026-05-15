# Note Template

> **TL;DR**
>
> Copy nội dung dưới đây vào note mới. Mọi note vault phải tuân thủ template này (xem [conventions](./conventions.md)). Có 4 biến thể: **concept** (giới thiệu khái niệm chương), **technical** (mổ xẻ kỹ thuật), **comparison** (so sánh OC vs OH), **ADR / anti-pattern**.

---

## Variant A — Concept note (`concept-*.md`)

Dùng cho file đầu chương. Mục tiêu: định nghĩa khái niệm + dẫn dắt vào các note kỹ thuật khác trong chương.

```markdown
# <Tên khái niệm>

> **TL;DR**
>
> 3-5 dòng. Một câu định nghĩa. Một câu vai trò trong harness. Một câu cách 2 hệ thực hiện.

---

## 1. Định nghĩa

(1-3 đoạn ngắn. Cite source nếu có công thức cụ thể.)

## 2. Vai trò trong harness

(Liên hệ với 7 walls, vị trí của khái niệm này.)

## 3. Sub-concept

(Bullet list các sub-concept sẽ được giải thích kỹ ở note khác trong chương.)

- [openclaw-...](./openclaw-....md)
- [openharness-...](./openharness-....md)

## 4. Anti-pattern khi blend

(1-2 anti-pattern tiêu biểu, link sang chương 13.)

---

## Related

- [seven-walls](../01-foundations/mental-model-the-seven-walls.md)
- ...

## Source pins

- `oc/...:line`
- `oh/...:line`
```

---

## Variant B — Technical note (`openclaw-*.md` / `openharness-*.md`)

Dùng cho note mổ xẻ 1 cơ chế cụ thể.

```markdown
# <Tên cơ chế> (OpenClaw hoặc OpenHarness)

> **TL;DR**
>
> 3-5 dòng. Cơ chế gì, giải vấn đề gì, key insight.

---

## 1. Vấn đề cần giải

(Tại sao cơ chế này tồn tại — nếu không có thì khó khăn gì.)

## 2. Cấu trúc

(Class diagram / module structure / file layout.)

```
+-------+      +-------+
|   A   |----->|   B   |
+-------+      +-------+
```

## 3. Cơ chế

(Bước 1, 2, 3... mô tả flow.)

1. Bước 1...
2. Bước 2...
3. Bước 3...

## 4. Critical excerpt

> `oh/<file>:line-range`

```python
# nguyên văn code đoạn then chốt
```

(Giải thích từng dòng nếu cần.)

## 5. Edge case

| Tình huống | Hành vi |
|------------|---------|
| ... | ... |

## 6. Bài học

(Pattern / Anti-pattern callout.)

---

## Related

- [concept-...](./concept-....md)
- ...

## Source pins

- `oh/<file>:line` — ...
```

---

## Variant C — Comparison note (`comparison.md`)

Dùng làm note tổng kết cuối mỗi chương.

```markdown
# Comparison — <Topic chương>

> **TL;DR**
>
> Hai hệ giải cùng vấn đề <X> theo 2 cách khác nhau. Tổng kết 5-10 trục so sánh + 3 bài học chung.

---

## Bảng đối chiếu

| Trục | OpenClaw | OpenHarness |
|------|----------|-------------|
| Trục 1 | ... | ... |
| Trục 2 | ... | ... |

## Khác biệt then chốt

### 1. <Khác biệt 1>

(Mô tả + cite.)

### 2. <Khác biệt 2>

(...)

## Giống nhau

(Những invariant cả 2 hệ tôn trọng.)

## Bài học rút ra

1. ...
2. ...
3. ...

---

## Related

- [lessons-and-pitfalls](./lessons-and-pitfalls.md)
- ...
```

---

## Variant D — ADR (`adr-NNN-*.md`)

Architecture Decision Record ngắn.

```markdown
# ADR-NNN — <Tên quyết định>

> **TL;DR**
>
> Quyết định: <gì>. Vì sao: <1 câu>. Tradeoff: <gì mất>.

---

## Context

(Vấn đề gặp phải, context khi ra quyết định.)

## Decision

(Quyết định cuối, 1-3 đoạn rõ ràng.)

## Rationale

1. Lý do 1...
2. Lý do 2...

## Alternatives considered

| Lựa chọn | Pros | Cons |
|----------|------|------|
| A | ... | ... |
| B | ... | ... |

## Consequences

(Gì xảy ra khi áp dụng — positive + negative.)

## Status

`Adopted` / `Proposed` / `Deprecated`

---

## Related

- [...](...)

## Source pins

- ...
```

---

## Variant E — Anti-pattern (`ap-NN-*.md`)

```markdown
# AP-NN — <Tên anti-pattern>

> **TL;DR**
>
> ⚠️ Anti-pattern: <gì>. Triệu chứng: <gì>. Hệ quả: <gì>. Cách tránh: <gì>.

---

## Triệu chứng

(Code/architecture nhìn vào nhận ra ngay.)

## Hệ quả

(Tệ thế nào — debug khó, scale chậm, security hole.)

## Ví dụ thực

(Đoạn code/snippet minh hoạ, có thể là pseudo.)

## Cách tránh

✅ **Pattern thay thế**: <gì>

(Mô tả cụ thể.)

## Liên quan

| Anti-pattern khác | Vì sao | Note |
|-------------------|--------|------|
| ap-NN-...        | Cùng gốc | [ap-NN](./ap-NN-....md) |

---

## Related

- [ADR-NNN-...](../12-design-decisions/adr-NNN-....md)
```

---

## Quy tắc chọn variant

| Bạn đang viết | Variant |
|---------------|---------|
| File `concept-*.md` đầu chương | A |
| File giải cơ chế 1 hệ | B |
| File `comparison.md` cuối chương | C |
| File `adr-NNN-*.md` | D |
| File `ap-NN-*.md` | E |
| Khác (glossary, README chương) | tuỳ ý, vẫn cần 8 phần bắt buộc |

---

## Related

- [conventions](./conventions.md) — quy ước viết note
- [INDEX](../INDEX.md) — map vault
