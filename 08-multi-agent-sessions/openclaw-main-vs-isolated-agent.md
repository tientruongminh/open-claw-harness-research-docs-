# OpenClaw -- Main vs Isolated Agent

> **TL;DR**
>
> OC phan biet 2 loai agent: **main agent** = user-facing, persistent session, full prompt, multi-tool; **isolated agent** = task-focused, ephemeral, minimal prompt, narrow tool. Pattern reflect 2 use case: conversational vs functional. Tach -> resource savings, security (isolated less privileged), maintainability. Isolated agent ~ sub-agent but lifecycle longer (alive across multiple spawns).

---

## 1. So sanh

| | Main agent | Isolated agent |
|-|------------|----------------|
| User-facing | YES | NO (called by main) |
| Session | Long-lived | Short or no |
| Prompt mode | `full` | `minimal` or `none` |
| Tools | Full set | Narrow set |
| Channel binding | YES | Usually NO |
| Cost cap | Per-user budget | Per-call budget |
| Audit | Per-session | Per-call |
| Example | Customer-bot | Translator, classifier |

---

## 2. Main agent characteristics

```yaml
agent:
    id: customer-bot
    type: main
    bindings: [telegram, web]
    identity:
        files: [AGENTS.md, SOUL.md]
        promptMode: full
    tools:
        contracts:
            required: [search_kb, lookup_account, escalate]
            optional: [send_email]
    sandbox:
        mode: process
    session:
        idleMinutes: 60
        dailyReset: true
```

Persistent. Conversational. Full feature.

---

## 3. Isolated agent characteristics

```yaml
agent:
    id: translator
    type: isolated
    identity:
        files: []
        promptMode: none
        customPrompt: "Translate the input text to Vietnamese. Output only the translation."
    tools: []                  # no tools
    sandbox:
        mode: none
    session:
        ephemeral: true        # no JSONL persist
```

Stateless. Functional. Minimal feature.

---

## 4. Invocation flow

```
User -> Main agent (customer-bot)
   |
   | main thinks
   | (in loop emit:)
   |   spawnIsolated({ agent: "translator", input: "..." })
   |
   v
Gateway -> spawn isolated agent (translator)
   |
   | translator runs (1 turn, no tools, no memory)
   | returns translated text
   |
   v
Main agent receive translated text as tool_result
   |
   | continue main turn
   v
User receive main response (with translation embedded)
```

---

## 5. Tool wrapper for isolated agent

To main agent, isolated agent looks like a tool:

```python
@register_tool
class TranslateTool(BaseTool):
    name = "translate"
    description = "Translate text to another language"
    input_model = TranslateInput

    async def execute(self, args, ctx):
        result = await spawn_isolated_agent(
            agent_id="translator",
            input=args.text,
        )
        return ToolResult(output=result)
```

Main agent call `translate(text="...")` -> isolated spawn.

---

## 6. Why isolated?

| Reason | Detail |
|--------|--------|
| Specialization | Translator has 1 job -- prompt simple |
| Cost | `none` mode = 50 char prompt = cheap |
| Security | No tool -> can't side-effect |
| Reuse | Many main agents can call same isolated |
| Latency | Smaller prompt = faster first token |
| Test | Isolated trivial to test |

---

## 7. Lifecycle differ

| | Main | Isolated |
|-|------|----------|
| Created at | First user message | First spawn call |
| Lives | Sessions, days | 1 call, seconds |
| Memory persist | YES | NO |
| Cost | Aggregate session | Per call |

Isolated agent ephemeral = no persistent state.

---

## 8. Multiple isolated of same type

```python
# Each spawn fresh instance
result1 = await spawn_isolated("translator", "Hello")
result2 = await spawn_isolated("translator", "World")
# 2 independent runs, no shared state
```

Concurrent OK. Stateless = no race.

---

## 9. Parameter passing

```typescript
await spawnIsolatedAgent({
    agentId: "summarizer",
    input: longText,
    customConfig: {
        promptMode: "none",
        customPrompt: "Summarize in 50 words.",
        maxTokens: 100,
    },
});
```

Override per-call config if needed.

---

## 10. So sanh OH

OH no formal "isolated agent" concept. Equivalent:

```python
def make_isolated_translator(api_client):
    return QueryEngine(
        api_client=api_client,
        custom_prompt="Translate to Vietnamese:",
        tool_registry=ToolRegistry(),  # empty
        max_turns=1,
    )

# usage
async with make_isolated_translator(client) as translator:
    result = await consume(translator.submit_message(text))
```

Stateless QueryEngine = isolated.

---

## 11. Cost economics

| | Main agent | Isolated agent |
|-|------------|----------------|
| Prompt size | 10K | 100 char |
| Per call cost | $0.04 | $0.001 |
| Per session | $1-5 | (per call, not session) |

40x cheaper per call. Worth refactor verbose tasks.

---

## 12. Pattern phai theo

### PATTERN -- Isolated for narrow task

Translate, classify, summarize, format -> isolated.

### PATTERN -- Main for conversation

Multi-turn, stateful, user-facing -> main.

### PATTERN -- Wrap isolated as tool

Main agent's perspective: just call a tool.

---

## 13. Anti-pattern

> WARNING -- Stateful isolated:
>
> Defeats purpose. If state needed -> main agent or DB.

> WARNING -- Isolated with full tools:
>
> Same as main but no audit. Use main.

> WARNING -- Persistent JSONL for isolated:
>
> Disk bloat for trivial calls. Ephemeral.

---

## 14. Related

- [concept-multi-agent](./concept-multi-agent.md)
- [openclaw-sub-agent-spawn](./openclaw-sub-agent-spawn.md)
- [chapter 4 tool-search-meta-tool](../04-tool-management/tool-search-meta-tool.md) -- similar separation
- [chapter 6 openclaw-prompt-modes](../06-prompt-skills/openclaw-prompt-modes.md)

---

## Source pins

- `oc/docs/concepts/multi-agent.md` -- main vs isolated
- `oc/docs/concepts/agent.md` -- type field
