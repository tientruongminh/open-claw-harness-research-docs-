# Session Manager

> **TL;DR**
>
> `SessionManager` = thin coordinator for multiple `QueryEngine` instances. Maps `(user_id, agent_id)` -> engine. Lifecycle: create, retrieve, idle timeout, manual reset. For blueprint: in-memory dict + on-disk session metadata. ~50 LOC. Replaces 1-engine-per-process with "1 engine per user-agent."

---

## 1. Why need a manager?

Blueprint so far: 1 engine = 1 conversation.

Multi-user / multi-conversation:

```
Alice talks to bot   -> need engine A
Bob talks to bot     -> need engine B (separate history)
Alice asks again later -> reuse engine A
```

Manager indexes engines by (user, agent) key.

---

## 2. The class

```python
# miniharness/session_manager.py
import asyncio
from dataclasses import dataclass, field
from datetime import datetime, timedelta, timezone
from pathlib import Path

from miniharness.engine import QueryEngine
from miniharness.permission import PermissionMode


@dataclass
class SessionEntry:
    engine: QueryEngine
    last_used: datetime = field(default_factory=lambda: datetime.now(timezone.utc))


class SessionManager:
    def __init__(
        self,
        session_dir: Path | None = None,
        idle_timeout: timedelta = timedelta(hours=1),
        max_sessions: int = 100,
    ):
        self._sessions: dict[tuple[str, str], SessionEntry] = {}
        self._lock = asyncio.Lock()
        self.session_dir = session_dir or (Path.home() / ".miniharness" / "sessions")
        self.idle_timeout = idle_timeout
        self.max_sessions = max_sessions

    async def get_or_create(
        self,
        user_id: str,
        agent_id: str,
        cwd: str | None = None,
        **engine_kwargs,
    ) -> QueryEngine:
        key = (user_id, agent_id)
        async with self._lock:
            entry = self._sessions.get(key)
            if entry and not self._is_expired(entry):
                entry.last_used = datetime.now(timezone.utc)
                return entry.engine

            # remove expired
            self._evict_expired()

            # enforce cap
            if len(self._sessions) >= self.max_sessions:
                self._evict_oldest()

            session_id = f"{user_id}__{agent_id}"
            engine = QueryEngine(
                session_id=session_id,
                cwd=cwd,
                session_dir=self.session_dir,
                **engine_kwargs,
            )
            self._sessions[key] = SessionEntry(engine=engine)
            return engine

    async def reset(self, user_id: str, agent_id: str) -> bool:
        key = (user_id, agent_id)
        async with self._lock:
            entry = self._sessions.pop(key, None)
            if entry:
                entry.engine.store.clear()
                return True
            return False

    def _is_expired(self, entry: SessionEntry) -> bool:
        age = datetime.now(timezone.utc) - entry.last_used
        return age > self.idle_timeout

    def _evict_expired(self):
        expired_keys = [
            k for k, e in self._sessions.items() if self._is_expired(e)
        ]
        for k in expired_keys:
            del self._sessions[k]

    def _evict_oldest(self):
        if not self._sessions:
            return
        oldest_key = min(self._sessions, key=lambda k: self._sessions[k].last_used)
        del self._sessions[oldest_key]
```

~70 LOC. In-memory cache + on-disk persistence (via engine's JSONL).

---

## 3. Usage

```python
manager = SessionManager()

async def chat_handler(user_id, agent_id, text):
    engine = await manager.get_or_create(user_id, agent_id)
    async for event in engine.submit_message_stream(text):
        yield event
```

Same engine reused across calls until idle timeout.

---

## 4. Resume from disk

`QueryEngine.__init__` calls `self.store.load()` -> reads JSONL.

Manager re-creates engine on cache miss -> engine loads from JSONL -> conversation continues.

Cache miss latency = disk read (~50ms).

---

## 5. Idle timeout

After 1 hour idle, entry evicted. Next message creates new engine, loads from JSONL.

This is in-memory eviction. Disk JSONL retained.

---

## 6. Daily reset

```python
import asyncio
from datetime import time

async def daily_reset_task(manager):
    while True:
        now = datetime.now()
        next_4am = datetime.combine(now.date(), time(4)) + timedelta(days=1 if now.hour >= 4 else 0)
        sleep_sec = (next_4am - now).total_seconds()
        await asyncio.sleep(sleep_sec)

        # reset all
        async with manager._lock:
            for key in list(manager._sessions.keys()):
                manager._sessions[key].engine.store.clear()
            manager._sessions.clear()

# launch on app start
asyncio.create_task(daily_reset_task(manager))
```

Mirrors OC's 4AM daily reset. New session ID for each user/agent pair.

---

## 7. Resume with new session ID

After reset, store cleared. New JSONL file (overwritten):

```python
async def reset(self, user_id: str, agent_id: str):
    key = (user_id, agent_id)
    async with self._lock:
        entry = self._sessions.pop(key, None)
        if entry:
            entry.engine.store.clear()   # removes JSONL file
```

User's next message creates fresh session.

---

## 8. List active sessions

```python
def list_sessions(self) -> list[dict]:
    return [
        {
            "user_id": k[0],
            "agent_id": k[1],
            "last_used": e.last_used.isoformat(),
            "session_id": e.engine.session_id,
            "message_count": len(e.engine.store.messages()),
        }
        for k, e in self._sessions.items()
    ]
```

For admin tooling.

---

## 9. Per-tenant scoping

Add tenant:

```python
def get_or_create(self, tenant_id, user_id, agent_id, ...):
    key = (tenant_id, user_id, agent_id)
    ...
```

Triple key. Session dir per tenant:

```python
session_dir = base_dir / tenant_id
```

---

## 10. Test

```python
@pytest.mark.asyncio
async def test_session_reuse():
    manager = SessionManager(idle_timeout=timedelta(seconds=10))
    e1 = await manager.get_or_create("alice", "bot")
    e2 = await manager.get_or_create("alice", "bot")
    assert e1 is e2


@pytest.mark.asyncio
async def test_session_separate_users():
    manager = SessionManager()
    e1 = await manager.get_or_create("alice", "bot")
    e2 = await manager.get_or_create("bob", "bot")
    assert e1 is not e2


@pytest.mark.asyncio
async def test_session_idle_eviction():
    manager = SessionManager(idle_timeout=timedelta(seconds=0))
    e1 = await manager.get_or_create("alice", "bot")
    await asyncio.sleep(0.1)
    e2 = await manager.get_or_create("alice", "bot")
    assert e1 is not e2   # eviction created new


@pytest.mark.asyncio
async def test_session_max_eviction():
    manager = SessionManager(max_sessions=2)
    await manager.get_or_create("u1", "bot")
    await manager.get_or_create("u2", "bot")
    await manager.get_or_create("u3", "bot")
    # u1 should be evicted (oldest)
    assert len(manager._sessions) == 2
```

---

## 11. Pattern phai theo

### PATTERN -- Key by (user, agent[, tenant])

Isolation.

### PATTERN -- Lazy create

Don't pre-allocate engines.

### PATTERN -- Idle + max cap

Memory bounded.

### PATTERN -- Async lock

Single-loop safe.

---

## 12. Anti-pattern

> WARNING -- Global engine for all users:
>
> Conversations bleed.

> WARNING -- Never evict:
>
> Memory grow forever.

> WARNING -- Don't persist JSONL:
>
> Restart = lose conversations.

> WARNING -- Sync lookup blocks event loop:
>
> Use async + lock.

---

## 13. LOC tally

```
session_manager.py: ~80 LOC (with daily reset task)
```

---

## 14. Related

- [minimal-loop-300-loc](./minimal-loop-300-loc.md) -- QueryEngine
- [chapter 8 openclaw-session-lifecycle](../08-multi-agent-sessions/openclaw-session-lifecycle.md)
- [chapter 9 multi-tenant-routing](../09-gateway-channels/multi-tenant-routing.md)
