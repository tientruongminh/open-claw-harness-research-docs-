# Vault: OpenClaw & OpenHarness Research

> Kho ghi chép kiểu **Obsidian wiki** mổ xẻ hai hệ "agent harness" tham chiếu: **OpenClaw** (sản phẩm TypeScript đa kênh) và **OpenHarness** (thư viện Python tham chiếu). Đọc xong, một kỹ sư có thể **tự thiết kế lại** một hệ tương đương — không phải copy code, mà nắm vững từng ranh giới module, từng quyết định kiến trúc, từng anti-pattern phải tránh.

---

## TL;DR

| Hỏi nhanh | Đi tới |
|-----------|--------|
| Harness là gì? | [what-is-a-harness](./01-foundations/what-is-a-harness.md) |
| Mental model tổng quan? | [seven-walls](./01-foundations/mental-model-the-seven-walls.md) |
| Tôi nên đọc theo thứ tự nào? | [how-to-read-this-vault](./01-foundations/how-to-read-this-vault.md) |
| Thuật ngữ chưa quen? | [glossary-core](./01-foundations/glossary-core.md) |
| Quy ước viết note? | [conventions](./01-foundations/conventions.md) |
| Tự build harness 300 dòng Python? | [minimal-loop-300-loc](./11-rebuild-blueprint/minimal-loop-300-loc.md) |

---

## Vault map (14 chương + appendix)

```
01-foundations/         Từ vựng + mental model trước khi đụng kỹ thuật
02-overview/            One-pager mỗi hệ + side-by-side
03-agent-loop/          Trái tim hai hệ: vòng đời 1 lượt trả lời
04-tool-management/     Tool sinh ra, đăng ký, gọi, gác cửa thế nào
05-context-memory/      5 lớp ký ức + compaction + bootstrap
06-prompt-skills/       Lắp system prompt + cache boundary + skills
07-models-providers/    Provider / Model / Runtime / Auth profile
08-multi-agent-sessions/ Một bot hay nhiều agent? Session lifecycle
09-gateway-channels/    Control plane của OpenClaw (OpenHarness không có)
10-governance-hooks/    3 bức tường gác: permission / approval / hook
11-rebuild-blueprint/   Tự build harness MVP -> mở rộng (16 note + 300 LOC code)
12-adr/                 20 ADR ngắn -- quyết định và lý do
13-anti-patterns/       20 cấm địa -- đừng làm
A-references/           Source pins, further reading, credits & license
```

Chi tiết toàn bộ note xem `how-to-read-this-vault.md`.

---

## Quy ước cốt lõi

| Quy ước | Ý nghĩa |
|---------|---------|
| `oc/<path>:<line>` | File trong repo OpenClaw |
| `oh/<path>:<line>` | File trong repo OpenHarness |
| `[link](./path.md)` | Cross-link Markdown chuẩn (work cả GitHub lẫn Obsidian) |
| TL;DR | 3-5 dòng đầu mỗi note, không có thì coi như note thiếu |
| ⚠️ | Anti-pattern callout |
| ✅ | Pattern callout |

Đầy đủ ở [conventions](./01-foundations/conventions.md).

---

## Audience & reading paths

| Bạn là... | Đọc theo |
|-----------|----------|
| Future-you tra cứu khi build Amoiq | `02-overview/side-by-side` -> chương quan tâm -> `11/amoiq-gateway-blueprint` -> `12-adr` |
| Team member onboarding | `01-foundations` -> `02-overview` -> 1 chương lý do quan tâm |
| Kỹ sư community tò mò | `02-overview/openclaw-tour` hoặc `openharness-tour` |
| Researcher | `03-agent-loop` -> `04-tool-management` -> `12-adr` |
| Reviewer code/PR | `13-anti-patterns` + `12-adr` |
| Architect review | `12-adr` (đọc đủ 20 ADR) |
| Người muốn tự build harness | `11-rebuild-blueprint` -> `03` -> `04` -> `10` |

Chi tiết và paths theo thời gian ở [how-to-read-this-vault](./01-foundations/how-to-read-this-vault.md).

---

## Nguồn

- **OpenClaw**: `/home/tiencd/code/openclaw` (TypeScript, Node, Gateway daemon)
- **OpenHarness**: `/home/tiencd/code/OpenHarness` (Python, CLI/TUI)

Vault này KHÔNG copy code production -- chỉ trích đoạn then chốt kèm `path:line` để verify. Source pin có nghĩa là claim có thể tra lại tại file đó.

---

## Trạng thái vault

- Phiên bản: 1.0 -- complete (2026-05-16)
- Tổng số note: 185 markdown files
- Tổng số chương: 13 + appendix (3 references note)
- License: CC-BY-4.0 cho documentation, MIT cho code trong chương 11 (xem [credits-and-license](./A-references/credits-and-license.md))

---

## Bắt đầu từ đâu

Nếu bạn lần đầu mở vault này -> đọc [how-to-read-this-vault](./01-foundations/how-to-read-this-vault.md) trước.

Nếu bạn muốn đi thẳng vào practice -> [introduction-to-blueprint](./11-rebuild-blueprint/introduction-to-blueprint.md) -> [minimal-loop-300-loc](./11-rebuild-blueprint/minimal-loop-300-loc.md).

Nếu bạn cần áp dụng cho Amoiq -> [amoiq-gateway-blueprint](./11-rebuild-blueprint/amoiq-gateway-blueprint.md).
