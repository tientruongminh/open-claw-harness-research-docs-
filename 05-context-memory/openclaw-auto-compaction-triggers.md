# OpenClaw -- Auto-Compaction Triggers

> **TL;DR**
>
> OC chu dong trigger compaction theo 4 dieu kien: (1) **Token estimate** approach context window limit (80% default); (2) **Message count** vuot threshold (50 default); (3) **Token usage spike** (1 turn dot bien); (4) **User command** `/compact`. Cooldown chong run-away. Truoc khi compact, hooks fire: memory plugin flush, channel pause. Loop khong block -- compact background, next turn dung successor transcript.

---

## 1. 4 trigger primary

### Trigger 1 -- Token estimate

```yaml
compaction:
    auto:
        tokenPercent: 80
```

Khi `estimated_tokens >= 0.8 * context_window`, compact.

Estimate dua tren tokenizer count (approx tiktoken). Buffer 20% de no co room cho 1-2 turn truoc compact.

### Trigger 2 -- Message count

```yaml
compaction:
    auto:
        messageCount: 50
```

Vuot 50 messages -> compact. Vi sao? Voi nhieu message, prompt nang du token cao chua hit -- model chu y giam recency bias.

### Trigger 3 -- Token spike

1 turn dot bien (vi du model output 20K token text). Trigger compact ngay ke ca chua hit (1) or (2).

### Trigger 4 -- User `/compact`

Manual override. User co the chen instruction:

```
/compact Focus on the auth refactor
```

Loop run summarizer voi user focus directive.

---

## 2. OR semantics

Bat ki dieu kien true -> compact. Khong AND.

```python
if (estimate >= 0.8 * window) or (count >= 50) or (spike) or (user_command):
    trigger_compact()
```

---

## 3. Cooldown

Compact heavy -> khong nen back-to-back.

```yaml
compaction:
    auto:
        cooldownSeconds: 60
```

Sau compact, khong recompact trong 60s. Ngoai tru user `/compact` (always honor).

---

## 4. Hooks lien quan

Trinh tu khi compact:

```
1. before_compaction hook  <- memory plugin flush
2. compute summary (LLM call)
3. apply summary to in-memory history
4. append summary message to transcript
5. after_compaction hook
6. resume loop
```

Hook plugin co the:
- Persist their state (memory_search plugin write pending vector)
- Signal channel (UI show "compacting...")
- Reject compact (rare) neu cri data chua flush

---

## 5. Streaming behavior khi compact

Compact mat 5-30s (LLM call). Loop **pause** user message khong xu ly hon nua. UI nen show:

```
[Compacting conversation history... please wait]
```

Sau khi xong, resume voi message thu user gui giua compact (queued).

---

## 6. Compact during turn?

KHONG. Trigger check **giua turn**, khong giua. Reasons:

- Compact giua turn -> dien tools_use trong assistant message dang xay ra
- Loop khong atomic

Trigger check sau khi `assistant_turn_complete`. Compact -> ready for next turn.

---

## 7. Estimate vs actual token

Estimate (tiktoken) thuong **lech** voi actual (server count) 5-10%. Buffer 20% chong overshoot.

```python
if estimate > 0.8 * window:
    if actual_from_last_response > 0.9 * window:
        compact()  # safer to use known actual
    else:
        compact()  # estimate triggered
```

---

## 8. Multi-turn task -- compact lo dien?

User dang lam multi-step (10 turn). Compact giua mat detail step truoc.

Mitigation:

- `identifierPolicy: keep` giu reference -> "I edited src/auth.py" survives
- Summary template emphasize "active plans / TODOs"
- Slug note `memory/refactor-auth.md` for explicit topic

Compact muc tieu **reduce token**, khong **erase intent**.

---

## 9. Long-running session

Voi session 1000+ turn:

- Compact nhieu lan
- Successor transcript co chuoi summary
- Goi "compaction chain"

```
JSONL:
  ...original messages...
  [compact-1] summary 1
  ...newer messages...
  [compact-2] summary 2
  ...latest messages...
```

In-memory chi load tu compact-2 forward.

---

## 10. Config recap

```yaml
compaction:
    auto:
        tokenPercent: 80
        messageCount: 50
        cooldownSeconds: 60
    identifierPolicy: keep
    summaryMaxChars: 4096
    summaryTotalMaxChars: 8192
    summarizerModel: claude-3-5-sonnet  # different model OK
```

Tunable theo workload.

---

## 11. Anti-pattern

> WARNING -- Compact qua sat limit:
>
> `tokenPercent: 99` -> overshoot rui ro. 80% reasonable.

> WARNING -- Khong cooldown:
>
> Compact trigger -> summary dat thoi tu LLM -> tang token -> retrigger -> loop. Cooldown break loop.

> WARNING -- Disable auto compact:
>
> Khi user khong manual compact -> session bloat den fail. Always enable.

---

## 12. Related

- [openclaw-compaction-rules](./openclaw-compaction-rules.md) -- co che chi tiet
- [openharness-auto-compaction](./openharness-auto-compaction.md) -- OH reactive khac
- [compaction-pair-rule](./compaction-pair-rule.md) -- pair invariant
- [chapter 7 model-failover](../07-models-providers/model-failover.md) -- summarizer model

---

## Source pins

- `oc/docs/concepts/compaction.md` -- triggers
- `oc/docs/concepts/agent-loop.md` -- compact in loop
