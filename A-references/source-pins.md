# Source Pins -- OpenClaw & OpenHarness

> **TL;DR**
>
> Every claim in this vault should trace back to source. This index lists the key file paths in OC and OH repositories referenced throughout the docs. Use when verifying, when source changes, or when contributing back. If a pin is wrong, fix it (and the dependent notes).

---

## 1. OpenHarness (OH) source structure

OH is single-process Python. ~3K LOC core.

```
openharness/
├── src/
│   ├── QueryEngine.py           # the loop
│   ├── conversation/
│   │   ├── message.py           # ConversationMessage, ContentBlock
│   │   ├── sanitize.py          # sanitize_conversation_messages
│   │   └── store.py             # in-process _messages list
│   ├── transcripts/
│   │   └── jsonl.py             # JsonlTranscript
│   ├── tools/
│   │   ├── base.py              # BaseTool ABC + ToolRegistry
│   │   ├── read_file.py
│   │   ├── write_file.py
│   │   ├── bash.py
│   │   ├── search.py
│   │   ├── fetch.py
│   │   ├── mcp_adapter.py       # MCP -> BaseTool wrapper
│   │   ├── memory_tools.py      # add/remove_memory_entry, slug tools
│   │   ├── skill_tools.py
│   │   └── (~43 tools total)
│   ├── prompts/
│   │   ├── builder.py           # build_system_prompt
│   │   └── _base.py             # _BASE_SYSTEM_PROMPT constant
│   ├── memory/
│   │   ├── md_loader.py         # MEMORY.md walk-up discovery
│   │   └── slug_notes.py        # memory/<slug>.md
│   ├── permission/
│   │   ├── manager.py           # PermissionManager
│   │   └── sensitive_paths.py   # SENSITIVE_PATH_PATTERNS
│   ├── hooks/
│   │   ├── hook_manager.py
│   │   └── events.py            # HookEvent enum
│   ├── compaction/
│   │   ├── reactive.py          # _is_prompt_too_long_error
│   │   └── summarizer.py
│   ├── runtime/
│   │   ├── anthropic_client.py
│   │   └── openai_compat.py     # OpenAIAnthropicCompat wrapper
│   └── concurrency/
│       └── file_lock.py         # exclusive_file_lock + atomic_write_text
└── cli.py
```

### Key OH files for further reading

| File | Importance | Cross-ref |
|------|-----------|-----------|
| `QueryEngine.py` | Critical -- the loop | [Ch 3 anatomy](../03-agent-loop/openharness-queryengine-anatomy.md) |
| `tools/base.py` | Critical -- BaseTool | [Ch 4 base tool](../04-tool-management/openharness-base-tool.md) |
| `prompts/_base.py` | Critical -- base prompt | [Ch 6 base prompt anatomy](../06-prompt-skills/openharness-base-prompt-anatomy.md) |
| `conversation/sanitize.py` | Critical -- pair invariant | [Ch 5 sanitize](../05-context-memory/openharness-sanitize-history.md) |
| `compaction/reactive.py` | Critical -- auto compact | [Ch 5 auto compaction](../05-context-memory/openharness-auto-compaction.md) |

---

## 2. OpenClaw (OC) source structure

OC is multi-process TypeScript gateway. ~20K LOC.

```
openclaw/
├── gateway/
│   ├── server/
│   │   ├── transport.ts         # UDS / HTTP listener
│   │   ├── admin-server.ts      # admin CLI socket
│   │   └── routing.ts           # message -> agent
│   ├── plugin-host/
│   │   ├── host.ts              # PluginHost
│   │   ├── rpc.ts               # JSON-RPC
│   │   └── lifecycle.ts         # load/drain/terminate
│   ├── session/
│   │   ├── manager.ts           # SessionManager
│   │   ├── transcript.ts        # JSONL per session
│   │   └── lifecycle.ts         # 4AM reset, idle timeout
│   └── tenants/
│       ├── identification.ts
│       └── scoping.ts
├── agents/
│   ├── runtime.ts               # Agent runtime / loop
│   ├── identity.ts              # AGENTS.md, SOUL.md
│   ├── contracts.ts             # tool allowlist
│   ├── workspace.ts             # per-agent dir
│   └── sub-agents/
│       ├── spawn.ts             # spawnSubAgent
│       └── isolated.ts          # main vs isolated
├── runtime/
│   ├── base.ts                  # Runtime interface
│   ├── anthropic.ts             # AnthropicRuntime
│   ├── openai.ts                # OpenAIRuntime
│   ├── bedrock.ts
│   ├── auth-profile.ts          # named auth profiles
│   └── failover.ts              # chain
├── prompts/
│   ├── build-agent-system-prompt.ts   # pure renderer
│   ├── resolve-config.ts        # config resolver
│   ├── adapters/                # runtime adapters
│   ├── sections/
│   │   ├── identity.ts
│   │   ├── tools.ts
│   │   ├── memory-md.ts
│   │   ├── injection-warning.ts
│   │   ├── channel.ts
│   │   └── (14+ sections)
│   ├── cache-marker.ts          # <<CACHE_BREAK>>
│   └── snapshots/               # snapshot tests
├── memory/
│   ├── memory-md.ts             # core memory
│   ├── daily-notes.ts           # memory/YYYY-MM-DD.md
│   ├── dreams.ts                # DREAMS.md consolidation
│   └── plugin-slots.ts          # memory backend abstraction
├── tools/
│   ├── registry.ts              # tool registry
│   ├── runner.ts                # dispatch
│   ├── side-effects.ts          # explicit declare
│   └── (delivered via plugins)
├── permission/
│   ├── manifest.ts              # plugin tools.allow/deny
│   ├── contracts.ts             # agent allowlist
│   ├── trusted-policy.ts        # registerTrustedToolPolicy
│   └── approval.ts              # async approval flow
├── hooks/
│   ├── runner.ts                # hook execution
│   └── events.ts                # 8 hook events
├── compaction/
│   ├── proactive.ts             # token threshold
│   ├── boundary.ts              # pair-safe
│   └── summarizer.ts
├── channels/
│   ├── plugin.ts                # ChannelPlugin interface
│   ├── telegram.ts
│   ├── slack.ts
│   └── web.ts
├── sandbox/
│   ├── path-guard.ts            # L1
│   ├── process.ts               # L2 subprocess
│   └── container.ts             # L3 Docker
├── audit/
│   ├── logger.ts                # structured JSONL
│   ├── retention.ts
│   └── integrity.ts             # hash chain
└── observability/
    ├── metrics.ts               # Prometheus
    └── traces.ts                # OTel
```

### Key OC files for further reading

| File | Importance | Cross-ref |
|------|-----------|-----------|
| `agents/runtime.ts` | Critical -- the loop | [Ch 3 agentic loop](../03-agent-loop/openclaw-agentic-loop.md) |
| `gateway/server/routing.ts` | Critical -- routing | [Ch 9 gateway arch](../09-gateway-channels/gateway-architecture.md) |
| `plugin-host/host.ts` | Critical -- plugin isolation | [Ch 9 plugin lifecycle](../09-gateway-channels/plugin-lifecycle.md) |
| `prompts/build-agent-system-prompt.ts` | Critical -- prompt | [Ch 6 three-layer](../06-prompt-skills/openclaw-three-layer-assembly.md) |
| `runtime/failover.ts` | Critical -- resilience | [Ch 7 failover](../07-models-providers/openclaw-model-failover.md) |
| `permission/trusted-policy.ts` | Critical -- dynamic policy | [Ch 10 trusted policy deep](../10-governance-hooks/openclaw-trusted-policy-deep.md) |

---

## 3. Cross-reference table

Pattern: each note in this vault has "Source pins" section. Verify against the table above.

If a pin is wrong, update the note + raise an issue.

---

## 4. Version pinning

This vault references:

- OpenHarness: v0.x.x (as of research date 2026-05-16)
- OpenClaw: v2.x.x (as of research date 2026-05-16)

Source paths may change in future versions. Verify before deep dive.

---

## 5. Tooling for verification

```bash
# verify a path exists in OH
ls /path/to/openharness/src/QueryEngine.py

# extract a class definition
ast-grep --pattern 'class QueryEngine' /path/to/openharness/

# extract a constant
grep -A 30 "_BASE_SYSTEM_PROMPT =" /path/to/openharness/src/prompts/_base.py
```

When research outdated, replace pins.

---

## 6. Contributing

If you find:

- A pin pointing to non-existent file
- A claim contradicted by source
- A new useful file worth pinning

File an issue. PR welcomed.

---

## 7. Related

- [glossary-core](../01-foundations/glossary-core.md)
- [glossary-config-keys](../01-foundations/glossary-config-keys.md)
- [glossary-tools](../01-foundations/glossary-tools.md)
- [INDEX](../INDEX.md)
