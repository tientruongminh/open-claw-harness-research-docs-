# Introduction to the Rebuild Blueprint

> **TL;DR**
>
> Chapter 11 = practical recipe to rebuild a minimal harness in Python. Goal: ~300 LOC core that demonstrate Loop, Tool, Context, Memory, Prompt, Provider, Permission. Not production-ready -- learning artifact. After reading + implementing, you understand every wall of the harness. Then chapter ends with Amoiq-specific blueprint -- how to apply lessons to existing system.

---

## 1. Scope of blueprint

What we build:

- `BaseTool` abstract class
- `ToolRegistry`
- `ConversationMessage` + `_messages` store
- `build_system_prompt`
- `QueryEngine` -- the loop
- `AnthropicRuntime` -- single provider
- `PermissionManager` -- 3 mode stub
- Memory: `MEMORY.md` inject + slug notes
- Streaming events
- Sanitization + compaction
- 2-3 demo tools: `read_file`, `write_file`, `bash`

What we skip:

- Gateway (single-process only)
- Plugin SDK
- Multi-tenant
- Approval flow
- Sandbox L2/L3
- Multiple providers

These are out-of-scope for "learning" but covered in earlier chapters.

---

## 2. Why 300 LOC?

Small enough to read in 1 sitting. Big enough to demonstrate all 7 walls.

OH itself ~3K LOC core. OC ~20K. Strip features -> 300.

Goal: prove the core idea is simple. Production complexity = needed but not essential.

---

## 3. Architecture

```
+------------------+
| QueryEngine      |  the loop
| - submit_message |
| - _run_turn      |
+--------+---------+
         |
         | uses
         v
+------------------+
| AnthropicRuntime |  provider adapter
+------------------+
+------------------+
| ToolRegistry     |
+------------------+
+------------------+
| _messages list   |  source of truth
+------------------+
+------------------+
| build_system_pr  |  prompt
+------------------+
+------------------+
| PermissionMgr    |
+------------------+
+------------------+
| MemoryMd         |  injected to prompt
+------------------+
```

Each component <50 LOC. Sum ~300.

---

## 4. File layout

```
miniharness/
├── __init__.py
├── types.py            # ConversationMessage, ToolResult, etc.
├── tools/
│   ├── base.py         # BaseTool ABC + ToolRegistry
│   ├── read_file.py
│   ├── write_file.py
│   └── bash.py
├── prompt.py           # build_system_prompt
├── permission.py       # PermissionManager
├── memory.py           # MEMORY.md injection
├── runtime.py          # AnthropicRuntime
├── engine.py           # QueryEngine -- the loop
└── cli.py              # entry point
```

---

## 5. Dependencies

```
anthropic >= 0.20
pydantic >= 2.5
asyncio (stdlib)
pathlib (stdlib)
```

Minimal. No vector store, no Redis, no Docker.

---

## 6. How to read this chapter

Order:

1. [core-data-types](./core-data-types.md) -- shared types
2. [tool-base-class](./tool-base-class.md) -- BaseTool
3. [tool-registry-impl](./tool-registry-impl.md) -- registry
4. [message-store-impl](./message-store-impl.md) -- _messages
5. [system-prompt-builder](./system-prompt-builder.md) -- prompt
6. [permission-stub](./permission-stub.md) -- 3 modes
7. [memory-md-injection](./memory-md-injection.md) -- inject
8. [anthropic-runtime](./anthropic-runtime.md) -- provider
9. [streaming-events](./streaming-events.md) -- events
10. [compaction-impl](./compaction-impl.md) -- reactive
11. [minimal-loop-300-loc](./minimal-loop-300-loc.md) -- THE LOOP
12. [session-manager](./session-manager.md) -- multi-session
13. [testing-the-harness](./testing-the-harness.md) -- tests
14. [amoiq-gateway-blueprint](./amoiq-gateway-blueprint.md) -- Amoiq applied
15. [extension-roadmap](./extension-roadmap.md) -- from 300 -> 3000 -> 20000

Each note ~300 lines, code-heavy.

---

## 7. Run the artifact

After implementing, you can:

```bash
$ python -m miniharness "list files in current dir"

[Streaming] Starting...
[Tool] bash {command: "ls"}
[Tool result] file1.txt\nfile2.py\n...
[Streaming] Here are the files: file1.txt, file2.py, ...
[End]
```

Functional CLI harness.

---

## 8. License + reuse

Blueprint is **MIT-licensed conceptual code** (in this doc). Copy. Modify. Use in your work.

Not affiliated with OC or OH. Inspired by both.

---

## 9. Why not just "use OH"?

Goal of blueprint = learning. Reading working code != understanding every piece.

Build it -> own every line -> internalize the architecture.

OH/OC become readable after.

---

## 10. Time investment

| Reader profile | Time |
|---------------|------|
| Skim only | 30 min |
| Read + understand | 3 hours |
| Implement working | 1-2 days |
| Implement + extend (memory, hooks) | 1 week |

Worth every hour for understanding.

---

## 11. Limitations & honesty

300 LOC won't:

- Handle production load
- Be secure for multi-user
- Support multiple providers
- Have observability beyond stdout
- Pass compliance audit

It will:

- Demonstrate the loop concept
- Show how tools register / dispatch
- Stream events
- Manage messages + sanitize
- Inject memory
- Cap tokens

Educational > production.

---

## 12. After the blueprint

After complete, you've built a working harness. Next:

- Read OH source to compare
- Try a sample tool plugin from OC
- Tackle 1 production feature (e.g., add hooks)
- Move to Chapter 12-13 ADRs / Anti-patterns
- Optionally rebuild Amoiq-specific blueprint

---

## 13. Related

- [chapter 2 openharness-tour](../02-overview/openharness-tour.md) -- inspiration
- [chapter 3 openharness-queryengine-anatomy](../03-agent-loop/openharness-queryengine-anatomy.md) -- the loop
- [core-data-types](./core-data-types.md) -- start here

---

## 14. Note convention

Code blocks in this chapter:

```python
# this is illustrative blueprint code, NOT from any specific codebase
```

Not source pin. Originally synthesized for learning.

But cross-reference original OC/OH where relevant.
