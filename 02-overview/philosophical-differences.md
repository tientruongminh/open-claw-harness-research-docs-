# Philosophical Differences

> **TL;DR**
>
> OpenClaw và OpenHarness đồng thuận **10 nguyên tắc cốt lõi** (xem [shared-principles](./shared-principles.md)), nhưng phân kỳ ở 6 trục triết lý quan trọng: **target user**, **process model**, **plugin philosophy**, **multi-channel stance**, **stack choice**, và **production-readiness vs readability**. Hiểu 6 trục này để biết khi nào nên vay design OC, khi nào nên vay design OH.

---

## 1. Target user -- end-user vs developer

### OpenClaw

Mục tiêu cuối: **end-user** không biết code, dùng AI assistant qua Telegram/Slack/mac app. Developer chỉ là middleman dựng plugin.

Hệ quả thiết kế:

- Companion app GUI cho approval, settings, transcript browse.
- Channel plugins **phải có**.
- Pairing flow (QR + device token) để non-tech user pair được.
- Plugin manifest đầy đủ để 3rd party đăng ký marketplace.

### OpenHarness

Mục tiêu cuối: **developer** dùng CLI để code, learn, fork. End-user là chính developer đó.

Hệ quả thiết kế:

- TUI textual (developer-friendly), không có app GUI.
- CLI một dòng + script-able.
- Plugin nhẹ (chỉ hook + tool registration), không cần marketplace.
- README + docs viết cho người fork code.

### Hệ quả khi vay

- Vay OC nếu sản phẩm bạn có **non-tech user**.
- Vay OH nếu sản phẩm bạn có **developer user / power user**.

---

## 2. Process model -- daemon vs CLI

### OpenClaw

**Daemon** Node chạy 24/7. Companion app + channels attach qua WebSocket. Update plugin runtime (hot swap nhiều cái).

Hệ quả:

- Concurrency control: nhiều session đồng thời -> queueing per session-key.
- Plugin lifecycle: load/unload runtime, không restart daemon.
- WebSocket protocol: cần định nghĩa envelope, types, version.
- Resource management: 1 process giữ N agent -> memory growth, cần monitor.

### OpenHarness

**Process** một-lần. Chạy CLI -> loop -> exit. Long-running là exception (TUI mode).

Hệ quả:

- Đơn giản: không cần concurrency, không cần WS, không cần hot swap.
- Restart = re-run binary, state phục hồi từ file.
- Resource: per-process limit, không cần monitor.
- Mỗi user 1 process -> không multi-tenant.

### Hệ quả khi vay

- Vay OC daemon model nếu cần multi-tenant + 24/7.
- Vay OH process model nếu CLI / single-user / không cần hot swap.

---

## 3. Plugin philosophy -- exhaustive SDK vs minimal hook

### OpenClaw

**Exhaustive plugin SDK**: `registerChannel`, `registerTool`, `registerHook`, `registerCommand`, `registerCapability`, `registerTrustedToolPolicy`, `registerInfrastructure`. Mỗi đơn vị mở rộng là 1 method API.

Hệ quả:

- Plugin nhiều file, mỗi method có 1 schema.
- Marketplace dễ làm (mỗi plugin manifest list capabilities).
- Boundary rõ giữa core và plugin.
- Có hệ quả negativ: cần học SDK trước khi viết plugin (curve dốc hơn).

### OpenHarness

**Minimal hook**: hook là function callback, tool là subclass `BaseTool`. Không cần register "command", "capability", "infrastructure" -- code Python tự gọi nhau.

Hệ quả:

- Đường tắt: viết 1 file Python -> import vào main -> chạy.
- Marketplace khó vì không có boundary chuẩn.
- Easy onboarding, hard governance.

### Hệ quả khi vay

- Vay OC SDK pattern nếu cần **3rd party ecosystem**.
- Vay OH pattern nếu **đội ngũ nội bộ** dùng, không cần marketplace.

---

## 4. Multi-channel stance

### OpenClaw

Multi-channel là **first-class citizen**. Mỗi channel = plugin. Bindings = routing rule. Mỗi message vào có metadata `channel`, `account`, `peer`. Channel-specific tool có thể đăng ký.

Hệ quả:

- Code OC phức tạp hơn vì abstractio "channel" xuyên suốt.
- Một bot có thể trên 10 channels cùng lúc.
- Channel policy (rate, format) không leak vào loop.

### OpenHarness

Multi-channel **không tồn tại**. Stdin/stdout/TUI là tất cả. Muốn thêm Slack? -> fork code thêm channel layer, không có built-in.

Hệ quả:

- Code OH gọn, không có abstraction channel.
- Pluggable nếu cần: fork + thêm.

### Hệ quả khi vay

- Vay OC nếu cần multi-channel ngay.
- Vay OH nếu single-channel hoặc tự design channel layer.

---

## 5. Stack choice -- TypeScript vs Python

### OpenClaw

TypeScript + Node:

- Async natural (event loop).
- Companion app dùng TypeScript cùng -> share types.
- TypeBox cho schema runtime.
- Plugin distribution dễ qua npm.

### OpenHarness

Python + asyncio + Pydantic:

- Data science ecosystem (pandas, numpy, ML libs).
- AI tooling Python-centric (transformers, LangChain comparison).
- Pydantic schema mạnh + dev-friendly.
- CLI ecosystem (Click, Textual) tốt.

### Hệ quả khi vay

- Stack TypeScript nếu team đã front-end + cần share types.
- Stack Python nếu team đã ML / data / cần ecosystem AI.

---

## 6. Production-readiness vs readability

### OpenClaw

**Production-first**: failover, sandbox, pairing, audit, multi-tenant. Code có nhiều layer cho concerns đó. Đọc code = cần roadmap.

Hệ quả:

- Failover chain, cooldowns: built-in.
- Sandbox modes: built-in (none / firejail / docker).
- Plugin governance: trusted policy + capability tier.
- Đọc lần đầu khó.

### OpenHarness

**Readability-first**: code straight-forward. Production concerns DIY.

Hệ quả:

- No built-in sandbox (DIY wrap process).
- No failover (DIY retry).
- No pairing (CLI = local only).
- Đọc 1 ngày hiểu hết.

### Hệ quả khi vay

- Vay OC nếu cần **production immediately** -- pattern đã có.
- Vay OH nếu cần **học pattern + tự build production** -- code dễ trace.

---

## 7. Six axes overview

```
                            OpenClaw                 OpenHarness
Target user                 [end-user]               [developer]
Process                     [daemon, 24/7]           [CLI, one-shot]
Plugin                      [exhaustive SDK]         [minimal hook]
Multi-channel               [first-class]            [absent]
Stack                       [TypeScript]             [Python]
Readiness                   [production-grade]       [readability-grade]
```

Cả 6 trục đều **có lý do** -- không phải "OC đúng, OH sai" hay ngược lại. Chọn cái phù hợp với constraint của bạn.

---

## 8. Mental model: 2 hệ là 2 điểm trên spectrum

```
Readability  <----------------- Spectrum -----------------> Production
                                                              
   OpenHarness                                                 OpenClaw
       *                                                          *
   Python CLI                                              TypeScript daemon
   Single user                                              Multi-user, multi-channel
   Fork-friendly                                            Plugin-marketplace ready
```

Một harness "đời sau" có thể nằm **giữa** -- e.g. Python daemon multi-channel (nếu vay tinh thần OC + stack OH).

Đó là cách Amoiq nên đặt câu hỏi: **mình ở đâu trên spectrum này?** Đặt được điểm rõ ràng -> dễ vay design phù hợp.

---

## 9. Khi đọc vault, áp dụng triết lý vào quyết định

Khi đọc 1 chương kỹ thuật:

1. Đọc note OC version + note OH version.
2. Hỏi: "OC chọn vậy vì OC là daemon-multi-channel-production. Mình có cùng constraint không?"
3. Nếu **có** -> vay OC.
4. Nếu **không** -> xem OH simpler version có đủ không.
5. Nếu cả 2 không khớp -> custom.

Quan điểm: **constraint quyết design, không phải design quyết constraint**.

---

## Related

- [openclaw-tour](./openclaw-tour.md) -- OC overview
- [openharness-tour](./openharness-tour.md) -- OH overview
- [side-by-side](./side-by-side.md) -- bảng đối chiếu
- [shared-principles](./shared-principles.md) -- 10 nguyên tắc cả 2 giữ

---

## Source pins

- `oc/VISION.md` -- triết lý OC
- `oc/README.md:21-28` -- target user OC
- `oh/README.md` -- triết lý OH
- `oc/AGENTS.md` -- plugin boundary OC
- `oh/AGENTS.md` -- coding convention OH
