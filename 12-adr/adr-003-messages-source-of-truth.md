# ADR-003 -- `_messages` as In-Process Source of Truth

## Status

Accepted (OH).

## Context

Conversation history needs:

- Single canonical state per session
- Append-only across turn
- Mirror to disk (JSONL)
- Sanitize before API send
- Compactable

Options:

A. DB-only (load every turn from Postgres / SQLite)
B. File-only (load JSONL every turn)
C. In-memory list with disk mirror
D. Redis as cache + DB primary

## Decision

**Use in-memory `list[ConversationMessage]` as source of truth. JSONL mirror on disk for crash recovery.**

`QueryEngine._messages` lives in process. All mutations via engine methods. JSONL append on every change.

```python
class QueryEngine:
    def __init__(...):
        self._messages = []
        self._jsonl = JsonlTranscript(...)
    
    def append(self, msg):
        self._messages.append(msg)
        self._jsonl.append(msg)
```

## Consequences

### Positive

- O(1) read access
- No DB round-trip per turn
- Simple to reason about
- Sanitization = pure function
- Compaction = pure function

### Negative

- Process crash = loss between JSONL writes (mitigated by sync flush)
- Multi-process incoherent (use file lock if needed)
- Memory grows with session length (mitigated by compaction)

### Neutral

- Different from typical web app pattern (stateless services)

## Alternatives considered

- **DB load every turn**: Latency, complexity. Rejected for hot path.
- **Redis cache**: Cache invalidation problem. Rejected for in-process simplicity.
- **Pure JSONL load each turn**: Slow for long sessions. Rejected.

## Constraints

Works when:

- Single process per session (mostly)
- Sessions reasonable length (compaction)

Breaks when:

- Multi-process need shared state -> add Redis or DB
- Process restart mid-conversation -> load from JSONL on restart

## Source pins

- `oh/src/QueryEngine.py:_messages`
- `oh/src/transcripts/jsonl.py`
