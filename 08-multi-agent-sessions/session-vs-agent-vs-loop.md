# Session vs Agent vs Loop -- 3 Concept De Lan

> **TL;DR**
>
> **Loop** = code routine xu ly 1 turn (intake -> model -> tool -> persist). **Session** = 1 conversation thread (state, transcript, lifetime). **Agent** = identity (prompt, tools, workspace, auth). 1 agent co the run nhieu session (per user/channel). 1 session co the run nhieu loop iteration (per turn). Tach -> code clean.

---

## 1. Topology

```
Agent (identity)
  |
  | spawns / instantiates
  v
Session (conversation thread)
  |
  | each turn drives
  v
Loop (turn handler routine)
  |
  | calls
  v
LLM
```

Loop is code. Session is data. Agent is config.

---

## 2. Lifecycle differ

| | Loop | Session | Agent |
|-|------|---------|-------|
| Created | Per turn | Per (user, channel) | At config load |
| Lives | Seconds | Hours - days | Forever (until config change) |
| State | Stack frame | _messages + JSONL | YAML config |
| ID | None | session_id (UUID) | agent_id (slug) |
| Reset | After turn | Daily / idle | Manual edit config |

---

## 3. Many-to-one

| | Cardinality |
|-|-------------|
| Agents | Many per gateway |
| Sessions per agent | Many (per user/channel) |
| Loops per session | Many (per turn) |

---

## 4. Failure modes

| Failure | Affects |
|---------|---------|
| Loop crash | Current turn only -- session OK |
| Session corrupt | That conversation -- agent OK |
| Agent config invalid | All sessions of this agent -- gateway OK |
| Gateway crash | All agents, all sessions |

---

## 5. State shared between

### Loop -> Session

- Append _messages to session
- Update cost tracker
- Trigger compaction

### Session -> Agent

- Read agent config (prompt, tools)
- Use agent's MEMORY.md

### Agent -> Loop

- Provide tool registry
- Provide auth profile
- Provide model alias resolved

---

## 6. Where is "_messages"?

Question: messages belong to where?

**Answer**: Session.

```python
class Session:
    id: str
    agent_id: str
    user_id: str
    channel: str
    peer: str
    messages: list[ConversationMessage]   # <- HERE
    transcript_path: Path
    started_at: datetime
```

Loop **reads** session._messages each turn, appends new messages.

Agent **doesn't have** _messages -- it has identity.

---

## 7. Where is "MEMORY.md"?

Agent's responsibility:

```
~/.openclaw/agents/<agent-id>/MEMORY.md
```

Per agent. Survives session reset.

(In some configs, per-session memory exists -- but uncommon.)

---

## 8. Where is "tool registry"?

Belongs to agent (or gateway).

```python
class Agent:
    tools: ToolRegistry   # filtered set agent can use
```

Loop uses agent's tools.

Across sessions: same agent = same tools.

---

## 9. Loop logic doesn't care about agent

```python
async def run_loop(session, agent):
    # Loop doesn't know what agent is, just uses contract
    while True:
        response = await call_llm(
            messages=session.messages,
            tools=agent.tools.to_api_schema(),
            system_prompt=agent.build_prompt(session),
        )
        ...
```

Loop interface stable. Agent provides config.

---

## 10. Pattern phai theo

### PATTERN -- Tach 3 khai niem

Don't store user state in agent config. Don't store loop code in session. Don't share session across agents.

### PATTERN -- ID at each level

agent_id, session_id, turn_id. Audit trail clear.

### PATTERN -- Pure loop

Loop doesn't read globals. All input via session + agent.

---

## 11. Anti-pattern

> WARNING -- Singleton session:
>
> 1 session for whole process. Multi-user = corrupt.

> WARNING -- Agent has _messages:
>
> Multi-user = race. Agent stateless.

> WARNING -- Loop side-effect on agent:
>
> Loop edit agent prompt mid-turn. Future sessions weird.

---

## 12. Real-world ratio

Production:
- ~10 agents
- ~10K active sessions (across users)
- ~100K turns per day

Architecture: agents shared, sessions per user, loops per turn.

---

## 13. Test setup

Test each layer independently:

```python
def test_loop():
    fake_session = make_session([...])
    fake_agent = make_agent(tools=[...], prompt="...")
    result = run_loop(fake_session, fake_agent)
    assert ...

def test_session_lifecycle():
    s = Session.create(...)
    assert s.id
    s.add_message(...)
    s.reset()
    assert s.id != old_id

def test_agent_config():
    a = Agent.load("test-agent")
    assert a.tools
```

3 layers, 3 test suites.

---

## 14. Related

- [concept-multi-agent](./concept-multi-agent.md)
- [openclaw-session-lifecycle](./openclaw-session-lifecycle.md)
- [openclaw-agent-identity](./openclaw-agent-identity.md)
- [chapter 3 concept-the-loop](../03-agent-loop/concept-the-loop.md)

---

## Source pins

- `oc/docs/concepts/session.md`
- `oc/docs/concepts/agent.md`
- `oc/docs/concepts/agent-loop.md`
