# ADR-004 -- Append-Only JSONL Transcript

## Status

Accepted.

## Context

Need crash-safe persistent storage for conversation transcripts. Requirements:

- Human-readable for debug
- Append on every message
- Survive partial writes
- Recover gracefully from corrupt tail
- Easy to inspect, grep, tail

Options:

- SQLite (binary, requires query)
- Binary log file (fastest, opaque)
- JSON file (full rewrite, slow + risky)
- JSONL append (1 line per record)

## Decision

**Store each message as one JSON line in `<session-id>.jsonl`. Append-only. Sync flush after write.**

```python
async def append(self, msg):
    line = json.dumps(msg.to_dict()) + "\n"
    with open(self.path, "a") as f:
        f.write(line)
        f.flush()
        os.fsync(f.fileno())
```

Load: read all lines, skip corrupt.

```python
def load(self):
    for line in open(self.path):
        try:
            yield ConversationMessage.from_dict(json.loads(line))
        except json.JSONDecodeError:
            continue   # skip bad line
```

## Consequences

### Positive

- Human-readable (`tail -f session.jsonl`)
- Crash-safe (partial line skipped on load)
- Append cheap (no rewrite)
- Easy grep / search
- Standard tool integration (jq, Loki)

### Negative

- No random access (must read all)
- Files grow unbounded without compaction
- Multi-process needs file lock
- JSON parse cost per message on load

### Mitigation

- Compact old sessions: gzip rotated files
- File lock via `fcntl.flock` for multi-process
- Cache parsed messages in memory after load

## Alternatives considered

- **SQLite**: Better query. Requires schema migration. Rejected for simplicity.
- **One big JSON file**: Rewrite cost grows. Rejected.
- **Binary protocol (msgpack)**: Faster but opaque. Rejected for debuggability.

## When this breaks

- 10M+ messages per session: too slow to load
- Multi-region replication: need DB or distributed log
- Real-time queries: need indexed store

For typical conversational use (10-1000 messages), JSONL ideal.

## Source pins

- `oh/src/transcripts/jsonl.py`
- `oc/src/session/transcript.ts`
