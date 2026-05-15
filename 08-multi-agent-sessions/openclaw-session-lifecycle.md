# OpenClaw -- Session Lifecycle

> **TL;DR**
>
> Session = 1 conversation thread (agent + peer + user). Lifecycle: **create** (first message), **active** (ongoing turns), **idle** (no activity), **reset** (daily 4AM or idle timeout), **terminate** (explicit `/reset` or shutdown). Each session has unique ID, own JSONL transcript, own working _messages. Session co the **resume** sau idle (within timeout); after reset = new session ID.

---

## 1. Lifecycle states

```
        +-----------+
        |  CREATED  |
        +-----+-----+
              |
       first_message
              |
              v
        +-----------+
        |  ACTIVE   |
        +-----+-----+
              |
        idle_timeout
              |
              v
        +-----------+
        |   IDLE    |
        +-----+-----+
              |
       user_returns         daily_4AM / explicit_reset
              |                       |
              v                       v
            ACTIVE              +-----------+
                                |  RESET    | -> new sessionId
                                +-----------+
```

---

## 2. Trigger events

| Event | Trigger |
|-------|---------|
| Create | First message in (agent, peer, user) tuple |
| Activate | Active message processing |
| Idle | `idleMinutes` no activity |
| Reset auto | Daily 4AM local |
| Reset manual | `/reset` `/new` command |
| Terminate | Process shutdown |
| Resume | New message within `idleMinutes` window |

---

## 3. Session ID

```typescript
const sessionId = randomUUID();
```

Stable for session lifetime. New session = new ID.

Stored:
- Memory (gateway)
- JSONL filename
- Log correlation ID

---

## 4. Idle timeout

```yaml
session:
    idleMinutes: 60         # default 60 min
    dailyResetTime: "04:00" # local time
```

Idle = no inbound message. Outbound auto-action (heartbeat) doesn't count.

After idle:
- Session marked idle
- Next message resume same session (same ID)
- After 12+ hours, next message = new session

---

## 5. Daily reset

```yaml
session:
    dailyResetTime: "04:00"
    dailyResetEnabled: true
```

At 4AM local, all sessions reset.

Why? Prevent drift, save costs, clean slate.

User flow:
- Previous night session ends 11PM (idle)
- 4AM auto reset
- 9AM next day first message -> NEW session, new ID

User experience: feels like new conversation. Memory persists (MEMORY.md unchanged).

---

## 6. Resume flow

```
1. Message arrives at gateway
2. Lookup binding -> agent + peer
3. Find latest session for (agent, peer, user)
4. Check session state:
   - Active: append to current
   - Idle within timeout: resume same session
   - Idle past timeout: new session
   - No session: create new
5. Load JSONL transcript
6. Build context, run loop
```

---

## 7. Load transcript

```python
def load_session(session_id):
    path = sessions_dir / f"{session_id}.jsonl"
    messages = []
    with open(path) as f:
        for line in f:
            messages.append(parse_message(line))
    return validate_pair_invariant(messages)
```

Validate pair, trim if orphan.

---

## 8. Reset flow

```
1. Trigger (auto / manual)
2. Close current session JSONL
3. Mark session "ended" in metadata
4. Reset _messages = []
5. Generate new sessionId
6. Open new JSONL file
7. Re-inject MEMORY.md, bootstrap files
8. Next message = first in new session
```

Note: MEMORY.md survives reset. Slug notes survive. Identity unchanged.

---

## 9. Multi-channel coalesce (optional)

Same user in 2 channels:

```yaml
agent:
    bindings: [telegram, slack]
    crossChannelMemory: true     # MEMORY.md shared
    crossChannelSession: false   # sessions separate
```

Memory shared, conversation history per channel.

Cross-channel session = complex (which channel sees which turn). Default per-channel.

---

## 10. Audit -- old sessions

Archive after N days:

```yaml
session:
    archiveAfterDays: 30
    deleteAfterDays: 365
```

Move old JSONL to archive. Delete after long retention.

Forensic / compliance value.

---

## 11. So sanh OH

OH:
- Session = QueryEngine instance lifetime
- Manual reset via `engine.clear()`
- No daily auto reset
- No idle detection
- JSONL persists, but session ID derived from start time + UUID

OC structured. OH ad-hoc.

---

## 12. Pattern phai theo

### PATTERN -- Per-binding session

(agent, peer, user) = unique session key.

### PATTERN -- Daily reset

Prevent drift.

### PATTERN -- Idle resume window

Continue conversation natural.

### PATTERN -- Audit old sessions

Compliance + debug.

---

## 13. Anti-pattern

> WARNING -- Single global session:
>
> Multi-user = race condition. Per-user.

> WARNING -- No daily reset:
>
> Session 6 months old, MEMORY.md drift, token cost spike.

> WARNING -- Reset clear MEMORY:
>
> Lose user data. MEMORY.md survives.

> WARNING -- Resume after weeks:
>
> Old context irrelevant. Force reset > 24h idle.

---

## 14. Related

- [openclaw-agent-binding](./openclaw-agent-binding.md)
- [chapter 5 openclaw-session-transcript](../05-context-memory/openclaw-session-transcript.md)
- [chapter 5 openclaw-auto-compaction-triggers](../05-context-memory/openclaw-auto-compaction-triggers.md)

---

## Source pins

- `oc/docs/concepts/session.md`
- `oc/docs/concepts/agent.md` -- session field
