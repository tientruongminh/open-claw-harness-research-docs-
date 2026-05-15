# Concept -- Multi-Agent System

> **TL;DR**
>
> Multi-agent = nhieu agent rieng biet (khac identity, prompt, tool, workspace) phoi hop trong cung he. Khac voi sub-agent (1 agent spawn agent con cho task). Khac voi router (1 agent goi LLM khac de classify). Phan biet 3 khai niem nay quan trong: multi-agent = architecture; sub-agent = pattern; router = LLM call. OC ho tro full multi-agent + sub-agent; OH primary single-agent + sub-agent (coordinator/swarm).

---

## 1. 3 khai niem dieu mat lan

| | Multi-agent | Sub-agent | Router |
|-|-------------|-----------|--------|
| Definition | Multiple agents (different identities) | 1 agent spawn child agent | 1 agent classify and call LLM |
| Identity | Each has own | Child inherit / fresh | None (just routing) |
| Workspace | Each owns | Inherits or fresh | N/A |
| Auth | Each own profile | Inherits | Reused |
| Session | Separate per agent | Nested | Within turn |
| Persistence | Yes, per agent | Optional | Stateless |
| Pattern in OC | YES | YES (sub-agent spawn) | Tool call |
| Pattern in OH | NO | YES (swarm/coordinator) | Tool call |

---

## 2. Multi-agent (OC specific)

```yaml
agents:
    - id: customer-bot
      identity: "Customer support assistant"
      workspace: /workspaces/customer
      tools: [...]
      authProfile: anthropic-customer
      bindings:
        - channel: telegram
          peer: customer-support-bot
        - channel: web
          peer: support-widget

    - id: dev-bot
      identity: "Internal developer assistant"
      workspace: /workspaces/dev
      tools: [..., shell, write_file]   # more privileged
      authProfile: anthropic-dev
      bindings:
        - channel: cli
        - channel: slack
          peer: dev-bot-internal

    - id: marketing-bot
      identity: "Marketing copy assistant"
      workspace: /workspaces/marketing
      tools: [...]
      authProfile: openai-marketing
```

3 agents, each own:
- Identity (system prompt)
- Workspace (data scope)
- Tools (capabilities)
- Auth (LLM access)
- Bindings (which channels)

---

## 3. Why multi-agent?

| Reason | Detail |
|--------|--------|
| Role specialization | Different prompts for different jobs |
| Privilege separation | Dev-bot has shell, customer-bot doesn't |
| Workspace isolation | Customer data != marketing data |
| Channel routing | Slack: dev-bot. Telegram: customer-bot |
| Auth isolation | Per-agent provider/key |
| Cost attribution | Per-agent billing |

Single mega-prompt = compromise everything. Per-agent = clean.

---

## 4. Sub-agent (different concern)

```python
async def main_agent_action(input):
    # Main agent thinks
    if needs_translation:
        # Spawn sub-agent for translation
        translation = await spawn_sub_agent(
            prompt="Translate this to Vietnamese: ...",
            tools=[],  # minimal
        )
        return translation
```

Sub-agent = task delegation. Spawned by main agent, return result.

Differs from multi-agent: sub-agent is **transient**, **task-bound**, **caller-driven**.

---

## 5. Router (yet another)

```python
async def router_action(input):
    # Classify input
    classification = await llm.classify(input, classes=["billing", "tech", "sales"])

    # Route to specialist
    if classification == "billing":
        return billing_agent.handle(input)
    elif classification == "tech":
        return tech_agent.handle(input)
    ...
```

Router classify, dispatch. Router not "agent" -- it's a function.

OC's "router agent" pattern: agent with `respond_only` mode that's good at classifying.

---

## 6. Single-agent OH

OH design 1 main agent. Sub-agents via:

```python
async def task_focused_subprocess(prompt):
    # Spawn light QueryEngine
    sub_engine = QueryEngine(
        api_client=main_engine.client,
        custom_prompt=prompt,
        tool_registry=light_registry,
        max_turns=5,
    )
    async for event in sub_engine.submit_message(input):
        yield event
```

Same QueryEngine, different config. Lightweight.

---

## 7. OC swarm vs coordinator

In **coordinator** pattern:
- Main agent decompose task into steps
- Each step spawned as sub-agent
- Coordinator collect results -> compose final answer

```
Main: "Build a feature for me"
  -> spawn sub-agent: design
  -> wait result
  -> spawn sub-agent: code
  -> wait result
  -> spawn sub-agent: test
  -> wait result
  -> compose response
```

In **swarm** pattern:
- Multiple sub-agents work in parallel
- Each handle independent subtask
- Merge results

```
Main: "Refactor 10 files"
  -> spawn sub-agent: refactor file 1
  -> spawn sub-agent: refactor file 2
  ... (parallel)
  -> wait all
  -> compose summary
```

OH supports both.

---

## 8. Communication

Sub-agent communicate to parent:

- Return value (final result)
- Streaming events (intermediate updates)
- Tool result (if sub-agent invoked as tool)

Parent gives sub-agent:
- Prompt
- Inherited tools (or filtered set)
- Inherited workspace context
- Limited turns

---

## 9. Lifecycle

Sub-agent:
- Spawn -> run -> return -> die
- Lifecycle short, < parent session

Multi-agent:
- Each agent independent lifecycle
- Persistent across user sessions
- Has own session history

---

## 10. State sharing

```
Multi-agent A and B:
  - Separate _messages
  - Separate MEMORY.md (per agent)
  - Can share workspace if configured
  - Can share user (multi-channel customer)

Sub-agent A1 spawned by A:
  - May inherit A's context
  - May have fresh state
  - Joins back to A on return
```

State sharing is **dangerous** -- conflicts, ownership ambiguity. Explicit is better.

---

## 11. Pattern phai theo

### PATTERN -- Distinguish 3 concepts

Multi-agent vs Sub-agent vs Router. Don't conflate.

### PATTERN -- Identity per multi-agent

Don't share prompt across agents. Defeats purpose.

### PATTERN -- Sub-agent transient

Spawn, run, kill. Don't keep alive.

### PATTERN -- Router as function, not agent

Don't over-engineer.

---

## 12. Anti-pattern

> WARNING -- 1 agent with 50 sub-prompts:
>
> Internal routing complex, prompt nag. Use multi-agent.

> WARNING -- Sub-agent calling sub-agent calling sub-agent:
>
> 3-level deep nesting. Hard to debug.

> WARNING -- Sub-agent share parent's `_messages`:
>
> Race. Mutation in sub corrupt parent. Always copy/isolate.

---

## 13. Related

- [openclaw-agent-binding](./openclaw-agent-binding.md)
- [openclaw-agent-identity](./openclaw-agent-identity.md)
- [openharness-sub-agent-coordinator](./openharness-sub-agent-coordinator.md)
- [openharness-swarm-pattern](./openharness-swarm-pattern.md)
- [session-vs-agent-vs-loop](./session-vs-agent-vs-loop.md)

---

## Source pins

- `oc/docs/concepts/multi-agent.md`
- `oh/src/openharness/engine/query_engine.py` -- _build_coordinator_context_message
