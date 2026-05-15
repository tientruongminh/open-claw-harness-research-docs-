# Glossary — Config Keys (OpenClaw + OpenHarness)

> **TL;DR**
>
> Các config key chính ảnh hưởng hành vi harness. OpenClaw config sống trong `config.yaml` (loaded by Gateway daemon, có CLI `config.patch` để mutate). OpenHarness config sống trong `Settings` dataclass + env vars (loaded khi khởi động). Một số key có equivalent giữa 2 hệ — đối chiếu tìm pattern.

---

## 1. Agents & defaults (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `agents.defaults.workspace` | Working directory mặc định khi agent không khai báo riêng | `~/openclaw/workspace/{agentId}` | `oc/docs/concepts/agent.md` |
| `agents.defaults.model` | Model mặc định | `claude-3-5-sonnet-latest` | `oc/docs/concepts/agent-runtimes.md` |
| `agents.defaults.timeoutSeconds` | Timeout tổng cho 1 lượt trả lời | 300 | `oc/docs/concepts/agent-loop.md` |
| `agents.defaults.maxTurns` | Số turn tối đa trong 1 lượt | 20 | — |
| `agents.defaults.subagents.delegationMode` | `manual` / `auto` — agent chính có tự spawn sub-agent | `manual` | `oc/docs/concepts/multi-agent.md` |
| `agents.list[].id` | ID duy nhất của agent | — | `oc/docs/concepts/agent.md` |
| `agents.list[].agentDir` | Thư mục chứa AGENTS.md, MEMORY.md, prompt files | — | `oc/docs/concepts/agent.md` |
| `agents.list[].workspace` | Override workspace | inherit | — |
| `agents.list[].model` | Override model | inherit | — |
| `agents.list[].channels` | List channel agent này có quyền nhận | all | `oc/docs/concepts/multi-agent.md` |

---

## 2. Session (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `session.dmScope` | Quy tắc DM scope cho phép ai nhắn vào bot | `paired` | `oc/docs/concepts/session.md` |
| `session.reset.idleMinutes` | Idle bao lâu thì auto-reset session | 60 | `oc/docs/concepts/session.md` |
| `session.maintenance.mode` | `auto` / `manual` — cho phép tự dọn session cũ | `auto` | — |
| `session.maxConcurrentPerAgent` | Số session đồng thời 1 agent xử lý | 5 | `oc/docs/concepts/agent-loop.md` |
| `session.queueDepth` | Số message chờ trong queue session | 50 | — |

---

## 3. Bindings — routing (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `bindings[].agentId` | Agent đích | — | `oc/docs/concepts/multi-agent.md` |
| `bindings[].match.channel` | Channel id cần match | — | — |
| `bindings[].match.account` | Account trong channel cần match | — | — |
| `bindings[].match.peer` | Peer ID (chat id, user id) cần match | — | — |
| `bindings[].priority` | Khi nhiều rule match, rule priority cao thắng | 0 | — |

---

## 4. Tools (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `tools.allow` | Allowlist global tool (3 tier: agent/session/turn) | `*` | `oc/docs/plugins/building-plugins.md` |
| `tools.deny` | Denylist global, override allow | — | — |
| `tools.exec.applyPatch` | Có cho phép tool `apply_patch` modify file thật không | `false` | `oc/docs/concepts/agent.md` |
| `tools.requireApproval` | List tool cần approval | `["file_write", "shell"]` | `oc/docs/plugins/hooks.md` |
| `tools.approvalTimeoutSec` | Timeout approval | 120 | — |

---

## 5. Compaction (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `agents.defaults.compaction.model` | Model dùng để summary compaction | inherit main model | `oc/docs/concepts/compaction.md` |
| `agents.defaults.compaction.identifierPolicy` | `preserve` / `mask` — cách xử ID khi tóm tắt | `preserve` | `oc/docs/concepts/compaction.md` |
| `agents.defaults.compaction.truncateAfterCompaction` | Có giữ message gốc sau compaction không | `true` | — |
| `agents.defaults.compaction.maxActiveTranscriptBytes` | Byte guard — vượt → trigger compaction | 800000 | `oc/docs/concepts/compaction.md` |
| `agents.defaults.compaction.memoryFlush.model` | Model dùng cho silent memory flush | inherit | `oc/docs/concepts/compaction.md` |
| `agents.defaults.compaction.notifyUser` | Có notify user "đang compact" không | `false` | — |
| `agents.defaults.compaction.triggerTokenRatio` | Ratio so với max_tokens model trigger compaction | 0.7 | — |

---

## 6. Bootstrap / system prompt (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `agents.defaults.bootstrapMaxChars` | Max char 1 bootstrap file | 8000 | `oc/docs/concepts/system-prompt.md` |
| `agents.defaults.bootstrapTotalMaxChars` | Max char tổng bootstrap | 24000 | `oc/docs/concepts/system-prompt.md` |
| `agents.defaults.bootstrapPromptTruncationWarning` | Có warn khi bootstrap bị cắt không | `true` | — |
| `agents.defaults.documentationFiles` | List file mặc định đọc làm bootstrap | `["AGENTS.md", "SOUL.md", "TOOLS.md", "MEMORY.md"]` | `oc/docs/concepts/system-prompt.md` |
| `skills.limits.maxSkillsPromptChars` | Cap char dành cho skills section trong prompt | 12000 | `oc/docs/plugins/sdk-overview.md` |

---

## 7. Auth profiles (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `auth.profiles[].id` | Định danh profile | — | `oc/docs/concepts/model-failover.md` |
| `auth.profiles[].provider` | Vendor (anthropic, openai, azure) | — | — |
| `auth.profiles[].apiKey` | Key (lưu encrypted) | — | — |
| `auth.profiles[].baseUrl` | Custom base URL (azure endpoint) | — | — |
| `auth.profiles[].models` | List model profile này cover | `*` | — |
| `auth.order` | Trình tự dùng profile | priority | — |
| `auth.cooldowns.default` | Cooldown sec mặc định khi rate-limit | 60 | `oc/docs/concepts/model-failover.md` |
| `auth.cooldowns.byCode.<code>` | Cooldown theo error code | — | — |

---

## 8. Diagnostics (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `diagnostics.stuckSessionWarnMs` | Sau bao nhiêu ms session stuck thì warn | 30000 | `oc/docs/concepts/agent-loop.md` |
| `diagnostics.stuckSessionAbortMs` | Sau bao nhiêu ms session stuck thì abort | 120000 | — |
| `diagnostics.logTransport` | `file` / `stdout` / `journald` | `file` | — |

---

## 9. Gateway & channels (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `gateway.auth.mode` | `local` / `device_token` / `tailscale` | `local` | `oc/docs/concepts/architecture.md` |
| `gateway.auth.allowTailscale` | Cho phép Tailscale tunnel kết nối Gateway từ xa | `false` | — |
| `gateway.port` | Port WS Gateway | 7780 | — |
| `channels.<channel>.dmPolicy` | `pair_first` / `allow` / `deny` | `pair_first` | `oc/docs/concepts/architecture.md` |
| `channels.<channel>.allowFrom` | Allowlist user/chat id trên channel này | — | — |
| `channels.<channel>.accounts.<id>.token` | Token tài khoản channel | — | — |
| `channels.<channel>.rateLimit.perSec` | Rate limit outbound | 1 | — |

---

## 10. Sandbox (OpenClaw)

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `agents.list[].sandbox.mode` | `none` / `process` / `firejail` / `docker` | `none` | `oc/docs/concepts/agent.md` |
| `agents.list[].sandbox.scope` | List path agent có thể đọc/ghi | `[workspace]` | — |
| `agents.list[].sandbox.network` | `none` / `local` / `internet` | `none` | — |
| `agents.list[].sandbox.backend.dockerImage` | Image dùng nếu mode=docker | — | — |

---

## 11. OpenHarness — Settings (Python)

OpenHarness dùng `Settings` dataclass + env vars. Key chính:

| Key (env / settings field) | Tác dụng | Default | Nguồn |
|----------------------------|----------|---------|-------|
| `OPENHARNESS_API_KEY` / `api_key` | Auth key | — | `oh/src/openharness/config/` |
| `OPENHARNESS_MODEL` / `model` | Model slug | `claude-3-5-sonnet-latest` | — |
| `OPENHARNESS_MAX_TURNS` / `max_turns` | Cap turn | 25 | `oh/src/openharness/engine/query.py` |
| `OPENHARNESS_MAX_TOKENS` / `max_tokens` | Cap completion tokens | 128000 | `oh/src/openharness/engine/query.py` |
| `OPENHARNESS_PERMISSION_MODE` / `permission_mode` | `default` / `plan` / `full_auto` | `default` | `oh/src/openharness/permissions/modes.py` |
| `OPENHARNESS_WORKSPACE` / `workspace` | Working dir | cwd | — |
| `OPENHARNESS_MEMORY_DIR` | Thư mục memory | `$workspace/memory` | `oh/src/openharness/memory/` |
| `OPENHARNESS_CONFIG_DIR` | Config dir | `~/.config/openharness` | — |

### Permission settings

| Field | Tác dụng | Default | Nguồn |
|-------|----------|---------|-------|
| `denied_tools` | List tool name không được gọi | `[]` | `oh/src/openharness/permissions/checker.py` |
| `allowed_tools` | Whitelist (overrides denied khi non-empty) | `[]` | — |
| `path_rules.allowed_paths` | Path tool được đụng | — | — |
| `path_rules.denied_paths` | Path bị deny dù allow | — | — |
| `denied_commands` | List shell command pattern bị deny | — | — |
| `sensitive_path_patterns` | Hard-deny regex (`.env`, `.ssh`) | built-in | `oh/src/openharness/permissions/checker.py` |

---

## 12. OpenHarness — Output style / personalization

| Key | Tác dụng | Default | Nguồn |
|-----|----------|---------|-------|
| `output_style` | Format reply: `default`, `concise`, `verbose` | `default` | `oh/src/openharness/output_styles/` |
| `theme` | Theme TUI | `default` | `oh/src/openharness/themes/` |
| `keybindings` | Override TUI keybindings | — | `oh/src/openharness/keybindings/` |

---

## 13. Cross-reference OC ↔ OH

| Concept | OC key | OH field |
|---------|--------|----------|
| Max turn | `agents.defaults.maxTurns` | `max_turns` |
| Model slug | `agents.defaults.model` | `model` |
| Workspace | `agents.defaults.workspace` | `workspace` |
| Permission mode | `tools.allow/deny` (3 tier) | `permission_mode` + `denied_tools` |
| Bootstrap files | `agents.defaults.documentationFiles` | discover từ workspace `AGENTS.md`, `CLAUDE.md` |
| Compaction trigger | `triggerTokenRatio` + `maxActiveTranscriptBytes` | Error pattern + `max_tokens` heuristic |
| Auth profile | `auth.profiles[]` | `api_key` (single, không rotate built-in) |
| Sandbox | `sandbox.mode` + `scope` | external — OH không có built-in sandbox |
| Channel | `channels.<id>.*` | n/a (CLI only) |

→ OC mạnh hơn OH ở: auth rotation, channel, sandbox, multi-agent binding.
→ OH gọn hơn OC ở: settings duy nhất 1 nơi (Python dataclass) dễ trace.

---

## 14. Cách dùng glossary này

- Đang debug 1 hành vi lạ → tìm key trong config, đọc Nguồn.
- Build harness mới → đối chiếu cột "Cross-reference" để biết key của bên kia.
- Khi viết note mới, tránh hard-code default — cite glossary này.

---

## Related

- [glossary-core](./glossary-core.md) — thuật ngữ chính
- [glossary-tools](./glossary-tools.md) — tool name
- [conventions](./conventions.md) — quy ước citation
- [concept-taxonomy](../07-models-providers/concept-taxonomy.md) — provider/model/runtime/profile
