# OpenHarness -- Concurrency: `exclusive_file_lock` & `atomic_write_text`

> **TL;DR**
>
> OH chap nhan multi-process (CLI + TUI + background dream + ...) write Memory cung luc. Solution: **file-level lock** (`fcntl.flock`) + **atomic rename**. Pattern: enter lock -> read -> modify -> write tmp -> rename. Read voi lock OK; rename atomic o POSIX. Pattern nay = simple, no DB, no daemon, vẫn safe cho multi-process.

---

## 1. Threat model

Co dieu sau:

- 2 OH process khac chay cung luc (vi du CLI session + background indexer)
- 2 process write MEMORY.md cung luc
- Risk: ket qua corrupted (interleave) or 1 write lost

Solution: serialize write voi lock.

---

## 2. `exclusive_file_lock`

```python
@contextmanager
def exclusive_file_lock(path: Path):
    # Open lock file (different from data file recommended)
    lock_path = path.with_suffix(path.suffix + ".lock")
    lock_path.touch(exist_ok=True)

    with open(lock_path, "r+") as lock_f:
        fcntl.flock(lock_f.fileno(), fcntl.LOCK_EX)
        try:
            yield
        finally:
            fcntl.flock(lock_f.fileno(), fcntl.LOCK_UN)
```

`LOCK_EX` = exclusive (write). Block while another process holds.

`LOCK_SH` = shared (read). Multiple readers OK.

OH use `LOCK_EX` cho write path. Read tu doc -- ok la stale OK.

---

## 3. `atomic_write_text`

```python
def atomic_write_text(path: Path, content: str):
    tmp = path.with_suffix(path.suffix + ".tmp")
    tmp.write_text(content)
    os.replace(tmp, path)
```

`os.replace` (POSIX `rename`):
- Atomic on same filesystem
- Old file replaced in 1 syscall
- Other process reading either see old or new, never partial

---

## 4. Combine pattern

```python
with exclusive_file_lock(path):
    if path.exists():
        current = path.read_text()
    else:
        current = ""
    new = modify(current)
    atomic_write_text(path, new)
```

Lock prevents 2 process at step `read -> modify` racing. Atomic write protects reader.

---

## 5. Why lock + atomic both?

| Risk | Fixed by |
|------|----------|
| 2 process modify same data | Lock |
| Reader see half-written file | Atomic write |
| Crash mid-write | Atomic write (old preserved) |

Need both. Lock alone -> reader without lock can see partial. Atomic alone -> 2 writer race on read step.

---

## 6. Lock granularity

OH use **per-file** lock:

- MEMORY.md has its own .lock
- memory/<slug>.md each has own .lock
- session-XYZ.jsonl has own .lock

Khong dung global lock -> avoid serialization across all memory ops.

---

## 7. Async + lock

```python
async def add_memory_entry(content):
    # Lock is sync (fcntl is sync API)
    # Wrap in run_in_executor if needed
    loop = asyncio.get_event_loop()
    await loop.run_in_executor(None, _sync_add, content)

def _sync_add(content):
    with exclusive_file_lock(MEMORY_PATH):
        ...
```

`fcntl.flock` block synchronously. In async loop, run via executor to avoid blocking event loop.

---

## 8. JSONL append

JSONL append don gian hon -- atomic at OS level for small write:

```python
async def append_jsonl(path, line):
    with exclusive_file_lock(path):
        with open(path, "a") as f:
            f.write(line)
            f.flush()
            os.fsync(f.fileno())
```

Append + fsync. Lock chỉ chống concurrent append.

---

## 9. Stale lock

Risk: process crash holding lock -> .lock file stay -> next process block forever?

Solution: `fcntl.flock` is **OS-level**, released on process exit. Stale .lock file innocuous (empty file), no permanent block.

Periodic cleanup:

```python
def cleanup_stale_locks(path):
    lock_path = path.with_suffix(".lock")
    if lock_path.exists() and is_old(lock_path) and not lock_held(lock_path):
        lock_path.unlink()
```

Optional. Not strictly needed.

---

## 10. NFS / network FS

`fcntl.flock` quirks on NFS (depends version). For network FS:

- Use `fcntl.lockf` (POSIX fcntl, more portable)
- Or use file-based mutex with PID

OH default = `flock`, works on local FS (most use case).

---

## 11. So sanh OC

OC uses different mechanism (TypeScript):

```typescript
import { Mutex } from "async-mutex";
const lock = new Mutex();
await lock.runExclusive(async () => {
    // write
});
```

OR file-based with `proper-lockfile`:

```typescript
await lockfile.lock(path);
try { ... } finally { await lockfile.unlock(path); }
```

OC gateway daemon -- often in single process, less multi-process concern.

OH CLI -- multi-process common, need OS-level lock.

---

## 12. Pattern phai theo

### PATTERN -- Lock + atomic for important file

MEMORY.md, slug notes, configuration files. Anything multi-writer.

### PATTERN -- Append-only for log

JSONL transcripts append-only -- minimal lock duration.

### PATTERN -- Short lock duration

Inside lock: just read + modify + write. NO LLM call, NO network. Minimize block time.

---

## 13. Anti-pattern

> WARNING -- Lock then long await:
>
> ```python
> with lock:
>     content = await llm.generate(...)  # block 30s while holding lock
> ```
>
> Other process starve. Lock only file ops.

> WARNING -- Write then rename, no lock:
>
> 2 process write to same tmp -> last wins, but maybe wrong content.

> WARNING -- Use lock from external lib without context manager:
>
> Forget unlock -> deadlock. Always context manager.

---

## 14. Related

- [openharness-memory-md](./openharness-memory-md.md)
- [openharness-memory-slug-notes](./openharness-memory-slug-notes.md)
- [openharness-jsonl-transcript](./openharness-jsonl-transcript.md)
- [chapter 8 session-concurrency](../08-multi-agent-sessions/concurrency.md)

---

## Source pins

- `oh/src/openharness/memory/utils.py` -- exclusive_file_lock, atomic_write_text
- POSIX `fcntl(2)` man page
