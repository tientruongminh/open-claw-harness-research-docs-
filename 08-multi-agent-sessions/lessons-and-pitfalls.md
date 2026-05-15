# Multi-Agent & Sessions -- Lessons & Pitfalls

> **TL;DR**
>
> 9 lesson + 7 pitfall ve multi-agent va session design. Tom luoc: tach 3 khai niem (loop/session/agent); per-binding session de tranh race; sub-agent transient + bounded; swarm voi semaphore; daily reset chong drift; multi-agent voi per-agent config.

---

## 1. 9 Lessons

### Lesson 1 -- Loop != Session != Agent

Code routine != conversation state != identity config.

### Lesson 2 -- Per-binding session

(agent, peer, user) tuple = unique session.

### Lesson 3 -- Sub-agent transient

Spawn, run, die. No keep-alive.

### Lesson 4 -- Bounded sub

Max turns, max tokens, timeout. No unbounded.

### Lesson 5 -- Swarm voi semaphore

Bounded concurrency. Tranh rate limit.

### Lesson 6 -- Sub idempotent

Retry-safe.

### Lesson 7 -- Daily reset

Long session = drift. Daily clear.

### Lesson 8 -- Audit trail per layer

Agent + session + turn + sub-spawn ID.

### Lesson 9 -- Filtered tools cho sub

Don't inherit all. Explicit.

---

## 2. 7 Pitfalls

### Pitfall 1 -- Singleton session multi-user

Race.

### Pitfall 2 -- Sub-agent unbounded

Run forever.

### Pitfall 3 -- Sub-agent share state with parent

Mutation race.

### Pitfall 4 -- Swarm unbounded concurrency

Rate limit + cost spike.

### Pitfall 5 -- Sub spawn sub spawn sub

Recursion deep.

### Pitfall 6 -- Long session no reset

Drift, bloat.

### Pitfall 7 -- Multi-agent share workspace

Data leak.

---

## 3. Self-audit checklist

- [ ] Session per (agent, peer, user) unique
- [ ] Sub-agent: max_turns + timeout
- [ ] Swarm: concurrency semaphore
- [ ] Sub task idempotent
- [ ] Recursion depth limited
- [ ] Daily reset configured (or manual policy)
- [ ] Multi-agent: separate workspaces / auth
- [ ] Audit trail includes session_id + agent_id

---

## 4. PR review questions

1. Sub-agent bounded?
2. Sub-agent idempotent?
3. Filtered tools?
4. Workspace isolated?
5. Multi-agent role clear?
6. Session reset strategy?

---

## 5. Mental model

```
gateway
   |
   v
+--------+--------+--------+
| agentA | agentB | agentC |    <- identities, durable
+--------+--------+--------+
   |        |        |
   v        v        v
sessions per (peer, user)         <- transient
   |
   v
each turn = 1 loop iteration       <- pure code
   |
   v
optional: spawn sub-agent           <- transient
```

---

## 6. Buildable MVP

For tu build:

1. Engine class (loop + session integration)
2. Session class (state + JSONL persist)
3. Agent class (config holder)
4. Multi-agent registry (id -> Agent)
5. Spawn sub via QueryEngine reuse
6. Daily reset cron
7. Per-(agent, peer, user) session key

~500 LOC. Add swarm + channel + plugin later.

---

## 7. Common debug

| Symptom | Cause | Fix |
|---------|-------|-----|
| Wrong agent respond | Binding routing bug | Check binding config |
| Session "lost" | Reset triggered unexpected | Audit reset logs |
| Sub-agent hang | No timeout | Add timeout |
| Cost surge | Unbounded swarm | Semaphore |
| Multi-user mix | Shared session | Per-binding key |

---

## 8. Related

- All notes in 08-multi-agent-sessions/
- [chapter 11 minimal-harness](../11-rebuild-blueprint/minimal-harness-300-loc.md)
- [chapter 12 ADR](../12-design-decisions/index.md)
- [chapter 13 anti-patterns](../13-anti-patterns/index.md)

---

## Source pins

- All sub-notes
