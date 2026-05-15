# What is a Harness?

> **TL;DR**
>
> Một **agent harness** là lớp phần mềm bao quanh LLM, biến *model trả tự nhiên ngữ* thành *agent có thể quan sát và hành động*. Công thức theo `oh/README.md:139-144`:
>
> ```
> Harness = Tools + Knowledge + Observation + Action + Permissions
> ```
>
> Raw chat-completion API thiếu **bốn thứ**: tay (tools), mắt (observation), trí nhớ (persistent context), gác (permission/safety). Harness lắp đủ bốn thứ đó, đồng thời định nghĩa **vòng đời 1 lượt trả lời** (the agent loop). OpenClaw là sản phẩm thương phẩm dùng cho Personal AI Assistant đa kênh; OpenHarness là thư viện tham chiếu rút gọn, ưu tiên CLI/TUI.

---

## 1. Định nghĩa harness

Từ "harness" gốc tiếng Anh là **bộ yên cương**. Trong ML/AI, harness là cụm phần mềm gắn vào LLM để bắt nó làm việc có ích -- giống như yên cương bắt con ngựa kéo xe theo đúng hướng.

Hình dung trực quan:

```
                  +-------------------+
   user input --->|     HARNESS       |---> formatted reply
                  |                   |
                  |  +-------------+  |
                  |  | tools layer |  |
                  |  +-------------+  |
                  |  +-------------+  |
                  |  | knowledge   |  |   memory / RAG / project files
                  |  +-------------+  |
                  |  +-------------+  |
                  |  | observe     |  |   tool output, env, time, files
                  |  +-------------+  |
                  |  +-------------+  |
                  |  | action      |  |   write files, call APIs, send msg
                  |  +-------------+  |
                  |  +-------------+  |
                  |  | permissions |  |   gate before action, after model
                  |  +-------------+  |
                  |        |          |
                  |        v          |
                  |  +-------------+  |
                  |  | LLM model   |  |
                  |  +-------------+  |
                  +-------------------+
```

5 thành phần (Tools, Knowledge, Observation, Action, Permissions) không phải lớp xếp chồng -- chúng **bao vây** model, mỗi cái mở 1 cửa cho model giao tiếp với thế giới ngoài. Không có harness thì model chỉ biết duy nhất một thứ: trả token tiếp theo.

---

## 2. Tại sao raw chat-completion **không phải** harness

Một call `openai.chat.completions.create(messages=[...])` thiếu:

| Thiếu gì | Hệ quả |
|----------|--------|
| **Tay (tools)** | Model không thay đổi được trạng thái thế giới |
| **Mắt (observation)** | Model không biết kết quả của hành động (nếu lỡ có ai gọi tool hộ) |
| **Trí nhớ (persistent)** | Mỗi turn là một thế giới mới |
| **Gác (permission)** | Không có ai chặn model trước khi hành động nguy hiểm |
| **Vòng lặp (loop)** | Model chỉ trả 1 lần rồi dừng |

Function-calling / tool-use trong API chỉ giải quyết phần **declare** tools -- vẫn cần lớp ngoài đứng ra:

1. Dịch tool spec sang OpenAI schema (`oh/src/openharness/tools/base.py:60-90`)
2. Khi model trả `tool_calls`, gọi đúng function Python
3. Nhét kết quả vào history dưới `role: "tool"`
4. Loop lại model với history mới
5. Dừng khi nào (max_turns, model trả text không có tool_call, error)
6. Stream về user trong suốt vòng lặp
7. Phục hồi khi crash giữa lượt

Đó là **agent loop**, là bộ phận đầu tiên của harness -- xem [the-loop-concept](../03-agent-loop/concept-the-loop.md).

---

## 3. Lịch sử ngắn

```
2020   GPT-3 raw completion          (no roles, no tools, no memory)
2022   ChatGPT / chat API            (system/user/assistant roles)
2023   ReAct paper (Yao et al.)      Thought/Action/Observation loop
2023   LangChain Agent               First popular tool-loop framework
2023   OpenAI Function Calling       Schema-typed tool spec
2024   Claude tools, AutoGen, CrewAI Multi-agent topology
2024   OpenAI Assistants API         Managed harness as a service
2024   Claude Code                   CLI-first agent harness (huge influence)
2025   OpenHarness, OpenClaw         Open-source reference harnesses
```

Mỗi mốc thêm 1 lớp:

- **ReAct** dạy: cấu trúc loop = Thought -> Action -> Observation lặp.
- **Function calling** dạy: declare tool bằng JSON schema, model học cách điền.
- **Claude Code / Cursor / Aider** dạy: harness chạy local, vào file thật, có TUI/CLI, có permission mode.
- **OpenHarness** chưng cất các pattern trên thành reference Python (~6k LOC, dễ đọc).
- **OpenClaw** dạy: làm production-grade harness đa kênh (telegram, slack, discord, mac, mobile) cần thêm Gateway, pairing, multi-tenant, sandbox, fallback.

---

## 4. So sánh ecosystem

### ReAct (paper, 2022)

- **Loop nguyên thuỷ**: prompt model bằng narrative "Thought:... Action:... Observation:...".
- Tool gọi bằng regex parse text, không có schema.
- OpenClaw/OpenHarness vẫn theo **invariant** này nhưng schema hoá tool call qua function-calling API -> ổn định hơn 100 lần.

### LangChain Agent

- Trừu tượng hoá: `Chain` + `Agent` + `Tool` + `Memory` + `Retriever` + `Callback`.
- ✅ Có ý tưởng đúng (Tool contract, Memory abstraction).
- ⚠️ Đóng gói quá sâu: thay đổi 1 hành vi loop phải đụng nhiều lớp interface; debug khó. OpenHarness chọn ngược lại: **flat** `QueryEngine` 1 class, dễ đọc top-down.

### AutoGen (Microsoft)

- Model hoá multi-agent dưới dạng **conversation graph**: agent A nói với agent B, ai cũng có thể trả lời.
- ✅ Mạnh cho problem giải bằng MoE / debate.
- ⚠️ Mỗi agent là 1 process / actor, overhead cao. Khó embed vào sản phẩm chat.
- OpenClaw chọn lối khác: agent là **isolated workspace** với routing rule, mỗi conversation chỉ 1 agent chạy tại 1 thời điểm -- xem [openclaw-agent-isolation](../08-multi-agent-sessions/openclaw-agent-isolation.md).

### CrewAI

- **Role-based**: định nghĩa agent là role (Researcher, Writer, Reviewer) -> assign sequential tasks.
- ✅ Trực quan cho non-engineer.
- ⚠️ Sequential bias -> khó interactive; agent không nhớ chéo nhau.

### OpenAI Assistants API

- **Managed harness**: OpenAI tự quản tool, vector store, thread, run.
- ✅ Không cần deploy gì.
- ⚠️ Loop ẩn => không debug được, không hook được, không sandbox được. Đối lập triết lý OpenClaw "open loop".

### Claude Code (CLI by Anthropic)

- **CLI-first harness** chạy local, tool gọi vào file/git/shell thật.
- ✅ Định hình: `CLAUDE.md` bootstrap, plan mode, permission mode, slash command, sub-agent, MCP support.
- OpenHarness **kế thừa trực tiếp** nhiều pattern: `CLAUDE.md`/`AGENTS.md` discovery (`oh/src/openharness/memory/`), 3 permission mode (`oh/src/openharness/permissions/modes.py`), task focus state. OpenClaw thì rộng hơn: gắn Claude Code-style loop vào multi-channel gateway.

---

## 5. Vị trí của OpenClaw vs OpenHarness

| Trục | OpenClaw | OpenHarness |
|------|----------|-------------|
| **Mục tiêu** | Personal AI Assistant đa kênh (mac/mobile/Telegram/Slack/Discord) | Reference harness CLI/TUI để học và fork |
| **Định vị** | Sản phẩm (commercial-friendly) | Open-source nghiên cứu |
| **Stack** | TypeScript + Node + WS daemon | Python + Pydantic + asyncio |
| **Form factor** | Gateway daemon + companion apps | Process đơn chạy trong terminal |
| **Quy mô codebase** | Nhiều plugin, monorepo | Compact (~6k LOC core) |
| **Audience** | Cuối cùng = user gửi tin nhắn từ chat app | Developer build harness của mình |

Một câu mô tả: **OpenHarness là "Claude Code thu nhỏ và rõ ràng cho Python"; OpenClaw là "Claude Code mở rộng ra multi-channel cho production"**.

Hai dự án bổ sung nhau: muốn hiểu nguyên lý -> đọc OpenHarness; muốn thấy production reality -> đọc OpenClaw.

---

## 6. Tại sao "open" matters

| Khía cạnh | Managed harness (Assistants API) | Open harness (OC/OH) |
|-----------|----------------------------------|----------------------|
| Control loop | Ẩn | Truy được từng turn |
| On-device | Phải gọi cloud | Chạy local, file local |
| Audit log | Hạn chế | JSONL transcript |
| Hook | Không | Trước/sau tool/message |
| Tool sandbox | Không | docker/firejail/scope |
| Provider lock-in | OpenAI only | Swap provider |
| Cost transparency | Hạn chế | Thấy token/turn |

-> Với product nghiêm túc (privacy, on-prem, multi-provider failover, audit), open harness gần như là yêu cầu cứng.

---

## 7. Khi nào cần harness, khi nào không

**Cần harness khi**:

- Cần tool-call thực sự thay đổi state (file, DB, API ngoài).
- Cần multi-turn nhớ chéo nhau, nhớ qua process restart.
- Cần safety gate, audit log.
- Có nhiều channel, nhiều user.
- Muốn debug được tại sao model làm gì.

**KHÔNG cần harness khi**:

- Chỉ rewrite text / summarize 1 lần.
- Inline chat trong UI, không cần tool.
- Demo/PoC, không hậu quả thực.
- Throughput cao (1000 req/s), latency là vấn đề, không cần loop.

Quy tắc nhanh: **nếu output của model có thể gây hại thực hoặc cần verify -> cần harness**. Còn lại dùng API trực tiếp đủ.

---

## 8. Production vs experimental harness

OpenHarness ưu tiên "đọc và hiểu trong 1 ngày". OpenClaw ưu tiên "vận hành 24/7 đa kênh không sập". Hai mục tiêu này dẫn đến nhiều khác biệt:

| Yêu cầu | Experimental (OH) | Production (OC) |
|---------|-------------------|-----------------|
| Restart resume | Không bắt buộc | Bắt buộc (JSONL transcript) |
| Multi-agent | Optional (swarm) | Bắt buộc (routing, isolation) |
| Channel adapter | Stdio | WS/Slack/Telegram/Discord/iMessage |
| Auth profile rotation | Đơn giản | Cooldown + fallback chain |
| Sandbox | None / optional | Docker/firejail per agent |
| Permission UI | Console prompt | App + push notify + remote approve |
| Update / deploy | Git pull | Plugin auto-update, manifest contract |

Một harness có thể bắt đầu ở "experimental" rồi tiến hoá lên "production" -- nhưng phải biết trước **đâu là biên giới**.

---

## 9. Anti-pattern: Framework hangover

⚠️ **Framework hangover** là khi bạn wrap LLM bằng 5+ lớp abstraction, kết quả là không ai (kể cả người viết) hiểu loop chạy ra sao.

Triệu chứng:

- Class `BaseAgent` -> `ChatAgent` -> `ToolUsingAgent` -> `MultiToolAgent` -> `RetryingAgent` -> `LoggingAgent` (Russian nesting doll).
- Để gọi 1 tool, code phải đi qua 8 file.
- Sửa "skip 1 tool result" cần thay đổi 4 lớp.
- Debug 1 turn = đọc 50 file log.

OpenHarness **chống** điều này bằng: `QueryEngine` là 1 class duy nhất, `run_query` là 1 hàm top-down (`oh/src/openharness/engine/query.py`). OpenClaw chống bằng: 1 plugin = 1 file `index.ts` đăng ký mọi thứ thẳng vào api.

Khi xây harness: **mỗi lớp wrap phải biện minh được**. Nguyên tắc: "Bạn có thể trace 1 lượt trả lời từ inbound tới reply chỉ bằng 1 stack trace? Nếu không -> khả năng đã framework-hangover."

Xem thêm [ap-01-manager-of-managers](../13-anti-patterns/ap-01-manager-of-managers.md).

---

## Related

- [mental-model-the-seven-walls](./mental-model-the-seven-walls.md) -- 7 ranh giới harness phải tôn trọng
- [openclaw-tour](../02-overview/openclaw-tour.md) -- 1 vòng OpenClaw
- [openharness-tour](../02-overview/openharness-tour.md) -- 1 vòng OpenHarness
- [philosophical-differences](../02-overview/philosophical-differences.md) -- vì sao 2 hệ chọn khác nhau
- [concept-the-loop](../03-agent-loop/concept-the-loop.md) -- agent loop là gì

---

## Source pins

- `oh/README.md:139-144` -- định nghĩa harness gốc
- `oh/src/openharness/engine/query.py` -- `run_query` loop top-down
- `oh/src/openharness/tools/base.py:35-90` -- `BaseTool` + `to_api_schema`
- `oh/src/openharness/permissions/modes.py` -- 3 mode
- `oc/README.md:21-28` -- định vị OpenClaw
- `oc/VISION.md` -- lý do "open" matter
- `oc/AGENTS.md` -- plugin boundary rule
