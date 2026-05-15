# OpenHarness -- JSONL Transcript

> **TL;DR**
>
> OH persist moi message vao `~/.openharness/sessions/<session-id>.jsonl`. Append-only, 1 message/line. Loop append cung luc voi `_messages.append`. Crash giua co the mat **1 turn**, khong corrupt file. Restart -> doc transcript, replay state. Format: JSON tuong duong Anthropic API message + metadata (timestamp, model, usage).

---

## 1. File location

```
~/.openharness/
  sessions/
    a1b2c3-...-jsonl       <- session 1
    d4e5f6-...-jsonl       <- session 2
  MEMORY.md
  memory/
    auth-refactor.md
    user-preferences.md
```

Flat directory. Khong per-agent partition (single user, single agent).

---

## 2. Line format

Moi line 1 JSON message:

```jsonl
{"role":"user","content":"hello","ts":"2025-01-15T10:00:00Z","id":"msg-1"}
{"role":"assistant","content":[{"type":"text","text":"hi"},{"type":"tool_use","id":"tu-1","name":"read_file","input":{"path":"x"}}],"ts":"2025-01-15T10:00:05Z","id":"msg-2","model":"claude-3-5-sonnet","usage":{"input_tokens":100,"output_tokens":20}}
```

---

## 3. Append logic

```python
class JsonlTranscript:
    def __init__(self, path: Path):
        self.path = path

    async def append(self, msg: ConversationMessage):
        line = json.dumps(msg.to_dict()) + "\n"
        async with exclusive_file_lock(self.path):
            with open(self.path, "a") as f:
                f.write(line)
                f.flush()
                os.fsync(f.fileno())
```

3 thing critical:

1. **Lock** -- avoid concurrent write corruption
2. **flush** -- push from Python buffer to OS
3. **fsync** -- push from OS buffer to disk

Khong fsync = OS crash mat data (Python process OK).

---

## 4. Reload

```python
def load_transcript(path: Path) -> list[ConversationMessage]:
    messages = []
    with open(path) as f:
        for line_num, line in enumerate(f, 1):
            line = line.strip()
            if not line:
                continue
            try:
                data = json.loads(line)
                messages.append(ConversationMessage(**data))
            except json.JSONDecodeError as e:
                logger.warning(f"Skip corrupt line {line_num}: {e}")
    return messages
```

Tolerate corrupt line (last line if crash mid-write). Skip + log.

---

## 5. Sanity check

Sau khi load, check paired invariant:

```python
def validate_paired(messages):
    pending_tool_uses = set()
    for msg in messages:
        for block in get_content_blocks(msg):
            if block.type == "tool_use":
                pending_tool_uses.add(block.id)
            elif block.type == "tool_result":
                pending_tool_uses.discard(block.tool_use_id)
    if pending_tool_uses:
        logger.warning(f"Orphan tool_use IDs: {pending_tool_uses}")
        # Trim trailing messages until paired
        return trim_to_last_pair(messages)
    return messages
```

Orphan -> trim. Lai paired truoc khi continue.

---

## 6. Session per-file

Moi session = 1 file. Session ID = UUID, persist via `OPENHARNESS_SESSION_ID` env or CLI flag.

Resume:

```bash
openharness chat --session a1b2c3-...
```

Load `~/.openharness/sessions/a1b2c3-...-jsonl` -> rebuild `_messages` -> continue.

---

## 7. Atomic write helpers

`oh/src/openharness/memory/utils.py`:

```python
@contextmanager
def exclusive_file_lock(path: Path):
    with open(path, "a+") as lockf:
        fcntl.flock(lockf.fileno(), fcntl.LOCK_EX)
        try:
            yield
        finally:
            fcntl.flock(lockf.fileno(), fcntl.LOCK_UN)

def atomic_write_text(path: Path, content: str):
    tmp = path.with_suffix(".tmp")
    tmp.write_text(content)
    os.replace(tmp, path)
```

`exclusive_file_lock` -- for append (concurrent process safe).
`atomic_write_text` -- for full rewrite (MEMORY.md edit).

---

## 8. Append vs full rewrite

| Operation | File | Method |
|-----------|------|--------|
| New message | `<session-id>.jsonl` | append + fsync |
| Edit MEMORY.md | `MEMORY.md` | atomic_write (full rewrite) |
| Slug note append | `memory/<slug>.md` | append |
| Slug note edit | `memory/<slug>.md` | atomic_write |

JSONL append-only by nature. MEMORY.md / slug small enough to rewrite.

---

## 9. JSONL vs other format

| Format | Pros | Cons | OH choice? |
|--------|------|------|------------|
| JSONL | Stream, append-safe, human-read | Larger than binary | YES |
| Single JSON | Easy parse all-at-once | Cant append, full rewrite | NO |
| SQLite | Query, transaction | Sync overhead, binary | NO |
| Binary protobuf | Compact | Opaque | NO |

JSONL win on append-safety + readability.

---

## 10. Disk usage

Per session:

- Small session: 5-50 KB
- Medium: 100 KB - 1 MB
- Long (1 week): 5-50 MB

Cap by:
- Daily session reset (avoid huge files)
- Compact (summary replace old turns ... but actually OH **add** summary, not replace -- file grows)
- Archive old session manually

---

## 11. So sanh OC

| | OH | OC |
|-|----|----|
| Path | `~/.openharness/sessions/` | `~/.openclaw/agents/<id>/sessions/` |
| Per agent | KHONG | YES |
| Reset auto | Manual | Daily 4AM + idle |
| Lock | fcntl.flock | (TS file locking) |
| Replay | `load_transcript` | Plugin-aware load |

OC structured per agent. OH flat.

---

## 12. Pattern phai theo

### PATTERN -- Mirror sync trong append

Append `_messages` va JSONL **trong cung await**. Khong dispatch async (loss risk).

### PATTERN -- Tolerate corrupt last line

Crash mid-write co the leave incomplete line. Skip + warn, dont fail load.

### PATTERN -- Validate after load

Run sanity check (paired) sau load. Trim orphan.

---

## 13. Anti-pattern

> WARNING -- Forget fsync:
>
> Python flush -> OS buffer. OS crash mat data. Always fsync after critical write.

> WARNING -- Concurrent append no lock:
>
> 2 process append same file -> interleave bytes -> corrupt line. Lock.

> WARNING -- Full rewrite for append:
>
> `write(all_messages)` instead of `append(new)` -- O(n^2) slow for long session. Always append.

---

## 14. Related

- [openharness-messages-source-of-truth](./openharness-messages-source-of-truth.md) -- in-memory source
- [openharness-concurrency-locks](./openharness-concurrency-locks.md) -- locks detail
- [openharness-sanitize-history](./openharness-sanitize-history.md) -- validate
- [openclaw-session-transcript](./openclaw-session-transcript.md) -- OC version

---

## Source pins

- `oh/src/openharness/memory/utils.py` -- atomic_write, exclusive_file_lock
- `oh/src/openharness/sessions/transcript.py` -- JsonlTranscript class
