# Multi-Agent & Sessions -- OC vs OH

> **TL;DR**
>
> OC built for multi-agent production: 1+ identity agent, per-binding session, sub-agent spawn formal API, channel routing. OH single-agent default: 1 QueryEngine instance, manual sub-agent via QueryEngine reuse, session = engine lifetime. Borrow OC: multi-agent config + per-binding session for multi-tenant. Borrow OH: simple sub-agent pattern (QueryEngine reuse) when full SDK overkill.

---

## 1. Bang so sanh

| | OH | OC |
|-|----|----|
| Multi-agent | NO (1 main) | YES |
| Sub-agent | Via QueryEngine reuse | spawnSubAgent API |
| Coordinator | `_build_coordinator_context_message` | Built-in sub-agent |
| Swarm | `asyncio.gather` manual | `Promise.all(spawn)` |
| Session lifecycle | Engine instance | Per-binding daily reset |
| Daily reset | NO | YES 4AM |
| Idle reset | NO | YES configurable |
| Channel binding | NO | YES |
| Main vs isolated | NO | YES |
| Per-agent dir | NO (single flat) | YES (per agent) |

---

## 2. Architecture

### OH

```
+------------+
| Program    |
+------------+
       |
       v
+------------+
| QueryEngine|       <- session
|  - state   |
|  - tools   |
|  - prompts |
+------------+
```

1 process, 1 engine, 1 session.

### OC

```
+----------+
| Gateway  |
+----------+
       |
       v
+---------------+
| Agent A | Agent B | Agent C |
+---------------+
       |
       v
+---------+ +---------+ +---------+
| Session | | Session | | Session |
|  (user1)| |  (user2)| |  (user3)|
+---------+ +---------+ +---------+
```

Many agents, many sessions concurrent.

---

## 3. Sub-agent

| | OH | OC |
|-|----|----|
| API | DIY QueryEngine config | spawnSubAgent |
| Isolation | Manual filter | Built-in |
| Cost attribution | Same cost_tracker | Per spawn |
| Audit | Manual log | Auto trail |

OH:

```python
sub_engine = QueryEngine(
    api_client=parent.client,
    custom_prompt=task,
    tool_registry=filter_tools(parent),
    max_turns=5,
)
result = await consume(sub_engine.submit_message(input))
```

OC:

```typescript
const result = await api.spawnSubAgent({
    parent: "main",
    promptMode: "minimal",
    task: "...",
    tools: ["read_file"],
    maxTurns: 5,
});
```

OH manual. OC formal.

---

## 4. Session lifecycle

### OH

```
Engine.__init__() -> session start
.submit_message() x N -> turns
Engine.clear() -> session reset
process exit -> session end
```

Engine lifetime = session lifetime.

### OC

```
First message in (agent, peer, user) -> session create
Turn N -> append to session
Idle 60min -> idle marker (still resumeable)
Daily 4AM -> auto reset, new session ID
Idle > 24h -> next message = new session
```

Sophisticated. Multi-trigger.

---

## 5. Channel binding

### OH

No formal binding. App wraps:

```python
@app.post("/chat")
async def chat(msg):
    async for event in engine.submit_message(msg):
        yield event
```

1 endpoint, 1 agent.

### OC

```yaml
agent:
    bindings:
        - channel: telegram
          peer: "@bot"
        - channel: web
          peer: "widget"
```

Multi-channel native. Gateway routing.

---

## 6. When to use which

### OH suits

- Solo developer, local CLI
- Single channel (web, CLI)
- Iteration speed > feature completeness
- Multi-agent: not needed (1 main + sub via swarm OK)

### OC suits

- Multi-tenant production
- Multi-channel (Telegram + Slack + Web)
- Plugin / extension ecosystem
- Per-agent customization

---

## 7. Hybrid (Amoiq)

| Borrow OH | Borrow OC |
|-----------|-----------|
| Pure QueryEngine for core | Multi-agent config per role |
| Sub-agent via reuse | Per-binding session |
| `_build_coordinator_context_message` pattern | Daily / idle reset |
| Manual swarm asyncio | Channel plugin |

Build:
- Multi-agent (OC) at top
- Per-user session (OC)
- Sub-agent reuse pattern (OH)
- Daily reset (OC)

---

## 8. State management diff

### OH

Single QueryEngine -> single source of truth. Multi-process need lock.

### OC

Per-session state. Multi-session concurrent. Gateway manages.

---

## 9. Cost / audit

### OH

Single CostTracker. Aggregate.

### OC

Per-agent, per-session, per-user breakdown. Multi-tenant billing.

---

## 10. Coordination

OH: explicit in code (`asyncio.gather`).
OC: explicit + formal API (Promise.all).

Conceptually same.

---

## 11. Pattern -- shared

Both support:
- Sub-agent decompose
- Parallel sub via async
- Idempotent sub task
- Cost cap

---

## 12. Pattern -- different

OC has, OH doesn't:
- Multi-agent identity config
- Per-binding session
- Channel routing
- Daily reset
- Main vs isolated distinction

These appear with multi-tenant + multi-channel scale.

---

## 13. Related

- All notes in 08-multi-agent-sessions/
- [chapter 9 gateway-architecture](../09-gateway-channels/gateway-architecture.md)
- [chapter 11 minimal-harness](../11-rebuild-blueprint/minimal-harness-300-loc.md)

---

## Source pins

- All sub-notes
- `oc/docs/concepts/multi-agent.md`
- `oh/src/openharness/engine/query_engine.py`
