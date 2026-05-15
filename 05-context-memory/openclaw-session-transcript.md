# OpenClaw -- Session Transcript (JSONL)

> **TL;DR**
>
> OpenClaw luu moi session vao 1 file JSONL: `~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl`. Append-only, 1 message/line. Session ID stable, OC chon. Daily reset 4AM local. Idle reset configurable. Manual `/new` hoac `/reset`. Transcript la **source of truth** -- in-memory state khoi phuc duoc 100% tu file. Format JSONL chon vi (1) crash-safe (1 line invalid khong corrupt phan con lai); (2) streamable; (3) human-readable; (4) tail-friendly.

---

## 1. File location

`oc/docs/concepts/agent.md:76-82`:

```
~/.openclaw/
  agents/
    <agentId>/
      sessions/
        <sessionId>.jsonl
        <sessionId2>.jsonl
        ...
      memory/
        2025-01-15.md
        ...
      MEMORY.md
      DREAMS.md
```

Per agent dir. Multi-agent = nhieu agent dir, mot transcript ko leak qua agent khac.

---

## 2. JSONL format

Moi line 1 JSON message:

```jsonl
{"role": "user", "content": "Hello", "ts": "2025-01-15T10:00:00Z", "id": "msg-1"}
{"role": "assistant", "content": [{"type":"text","text":"Hi"},{"type":"tool_use","name":"read_file","input":{"path":"x"},"id":"tu-1"}], "ts": "2025-01-15T10:00:05Z", "id": "msg-2"}
{"role": "user", "content": [{"type":"tool_result","tool_use_id":"tu-1","content":"file contents..."}], "ts": "2025-01-15T10:00:06Z", "id": "msg-3"}
{"role": "assistant", "content": [{"type":"text","text":"OK, the file says..."}], "ts": "2025-01-15T10:00:08Z", "id": "msg-4"}
```

### Field

| Field | Bat buoc | Meaning |
|-------|----------|---------|
| `role` | YES | `user` / `assistant` / `system` |
| `content` | YES | String OR list of content blocks |
| `ts` | YES | ISO 8601 timestamp |
| `id` | YES | Unique message ID |
| `model` | Optional | Model name on assistant turn |
| `usage` | Optional | Token usage |

### Content blocks (assistant message)

```json
[
    {"type": "text", "text": "..."},
    {"type": "tool_use", "id": "tu-1", "name": "...", "input": {...}}
]
```

### Content blocks (user message follow tool)

```json
[
    {"type": "tool_result", "tool_use_id": "tu-1", "content": "..."}
]
```

---

## 3. Append-only invariant

OC ghi file qua:

```typescript
await fs.appendFile(transcriptPath, JSON.stringify(msg) + "\n");
```

**Khong** rewrite file. Khong delete line. Compaction = ghi message **summary** moi vao cuoi, **khong xoa** message cu.

Vi sao?

- Crash khong corrupt
- Audit lich su (forensics)
- Replay duoc bat ky session bat ky luc nao
- Diff session dien dien

---

## 4. Session ID

`oc/docs/concepts/session.md`:

```
sessionId = randomUUID()
```

Server side generate. Client send qua header `X-OpenClaw-Session-Id` neu muon resume.

Stable trong life cycle session. Reset = session ID moi.

---

## 5. Reset triggers

| Trigger | Condition | Default |
|---------|-----------|---------|
| Daily 4AM | Local time 4AM | ON |
| Idle | `idleMinutes` since last activity | 60 min |
| Manual `/new` | User command | -- |
| Manual `/reset` | User command | -- |
| Sandbox change | Switch sandbox config | -- |

Khi reset:

1. Close old transcript (file van con tren disk)
2. Generate new sessionId
3. Mo file moi
4. Load Memory bootstrap

---

## 6. Loading session

Khi session start (resume):

```typescript
1. Read transcript file line by line
2. Parse JSON
3. Apply sanity check (tool_use/result paired)
4. Build in-memory message list
5. Detect last assistant message -> determine state
6. Continue from there
```

Sanity check khong pass -> warn + truncate o last valid pair.

---

## 7. Daily reset rationale

> "Daily 4AM reset prevents session drift" -- `oc/docs/concepts/session.md:70`

Reason:

- Voi session keo dai, system prompt evolve, MEMORY.md grow -> behavior drift
- Reset = clean slate moi ngay
- 4AM = night time, low activity, minimize disruption
- Local time = tuy timezone user

Configurable `session.reset.dailyTime` (default `04:00`).

---

## 8. Idle reset

Sau `idleMinutes` khong nhan activity -> reset (next message la session moi).

Tradeoff:

- Reset som -> user phai re-introduce context
- Reset muon -> session bloat

Default 60 min. Co the tang cho slow workflow (research) hoac giam cho rapid (chat).

---

## 9. Co the disable reset?

`session.reset.disabled: true` -> session muon dai tuy y.

Use case: long-running pair-programming, agent giu state 1 tuan. Risk: prompt cache hieu qua giam, file lon, model drift.

Khuyen nghi: don't disable, but tang idle thoi vi limit clear.

---

## 10. So sanh OpenHarness

| | OH | OC |
|-|----|----|
| File | `<session-id>.jsonl` | `<sessionId>.jsonl` |
| Path | `~/.openharness/sessions/` | `~/.openclaw/agents/<agentId>/sessions/` |
| Reset | Manual (`engine.clear()`) | Auto (daily, idle) + manual |
| Daily | Khong | YES (4AM) |
| Multi-agent dir | Khong (single user) | YES (per agent) |

OH simpler vi single user, no multi-agent partition.

---

## 11. Pattern phai theo

### PATTERN -- Append-only

Never rewrite line. Compaction them line moi, file lon dan nhung structure stable.

### PATTERN -- Atomic line write

```typescript
const line = JSON.stringify(msg) + "\n";
await fs.appendFile(path, line);  // OS-level append atomic
```

Khong viet 2 step (open, write, close) co the corrupt.

### PATTERN -- Session ID stable

Khong doi giua session. Reset = ID moi, khong reuse.

---

## 12. Anti-pattern

> WARNING -- Rewrite transcript de "clean up":
>
> Crash giua = mat session. Forensics gone. Append-only la sacred.

> WARNING -- Session ID dap len:
>
> Reset reuse old session ID -> 2 file conflict -> chaos. Always new UUID.

> WARNING -- Ignore daily reset:
>
> 6 thang sau, session prompt 50K token, MEMORY.md 30K, mo hong, model lung tung. Reset save you.

---

## 13. Related

- [openclaw-compaction-rules](./openclaw-compaction-rules.md) -- compact logic
- [openclaw-auto-compaction-triggers](./openclaw-auto-compaction-triggers.md) -- when trigger
- [openharness-jsonl-transcript](./openharness-jsonl-transcript.md) -- OH version
- [chapter 8 session-lifecycle](../08-multi-agent-sessions/session-lifecycle.md)

---

## Source pins

- `oc/docs/concepts/agent.md:76-82` -- file path
- `oc/docs/concepts/session.md:66-75` -- reset triggers
- `oc/docs/concepts/session.md:80-100` -- reset semantics
