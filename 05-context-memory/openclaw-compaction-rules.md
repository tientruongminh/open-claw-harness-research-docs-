# OpenClaw -- Compaction Rules

> **TL;DR**
>
> **Compaction != pruning**. Compaction tom tat history cu **persist vao transcript**, pruning trim transient tool result trong RAM. OC compaction giu **paired tool_use/tool_result invariant** -- khong bao gio split o giua. `identifierPolicy` (default `keep`) giu ID quan trong (file path, ticket ID, URL) nguyen ven. Khi compact, ghi successor transcript voi summary message **trong cuoi file** -- next session load chinh no thay vi history dai. Byte guard limit summary size.

---

## 1. Compaction vs Pruning -- bang dinh nghia

`oc/docs/concepts/compaction.md:180-185`:

|  | Compaction | Pruning |
|--|------------|---------|
| Lam gi | Tom tat history cu | Trim tool result lon |
| Persist? | YES (transcript) | KHONG (in-memory only) |
| Scope | Full history | Only tool_result content |
| Loop trigger | Auto when full | Per request size check |
| Rule | Paired invariant | Length cap |

Compaction = giam history persist. Pruning = giam token send to API.

---

## 2. Paired invariant -- quy tac toi cao

> "When OpenClaw splits history into compaction chunks, it keeps **assistant tool calls paired with their matching toolResult entries**. If a split point lands inside a tool block, OpenClaw moves the boundary so the pair stays together."
> -- `oc/docs/concepts/compaction.md:17-20`

Vi sao? Anthropic/OpenAI API reject orphan `tool_use`. Compact bo `tool_use` ma giu `tool_result` = API error 400.

### Vi du

```
msg 1: user "do X"
msg 2: assistant text + tool_use(tu-1)
msg 3: user [tool_result(tu-1)]
msg 4: assistant text + tool_use(tu-2)
msg 5: user [tool_result(tu-2)]
msg 6: assistant text
```

Boundary muon dat sau msg 2 (compact 1-2). KHONG OK -- tu-1 orphan.

Boundary dat sau msg 3 = OK -- tu-1 da co tool_result.

Boundary dat sau msg 5 = OK -- tu-1 va tu-2 deu co.

Loop tu dong **lui** boundary den vi tri OK.

---

## 3. identifierPolicy

`oc/docs/concepts/compaction.md`:

```yaml
compaction:
    identifierPolicy: keep    # keep | abstract | strip
```

| Policy | Behavior |
|--------|----------|
| `keep` | Giu nguyen ID (file path, ticket #, URL, ...) trong summary |
| `abstract` | Replace voi "the file", "the ticket" |
| `strip` | Remove ID hoan toan |

Default `keep`. Vi sao? Sau khi compact, agent van can biet "file x.py" la noi nao. Strip ID = mat reference.

Vi du summary:

- keep: "User asked to refactor `src/auth.py` line 45-89"
- abstract: "User asked to refactor the auth module"
- strip: "User asked to refactor a file"

Keep noi giu y nghia. Abstract khi muon de model focus high-level.

---

## 4. Successor transcript

Khi compact:

1. Doc full transcript
2. Run summarizer (LLM call) tao summary 1-2K char
3. Append summary message vao **end** transcript
4. In-memory: replace history voi summary + last few raw turns

```
Truoc:
  [50 messages, 20K token]

Sau compact:
  [50 messages cu, 20K] + [summary message, 1K] + [last 3 raw, 2K]

Send to API:
  [summary, 1K] + [last 3, 2K] = 3K
```

Compact giam token API. Khong giam file size (append).

---

## 5. Byte guard

Summary itself co the lon (LLM tao text co the verbose). OC limit:

```yaml
compaction:
    summaryMaxChars: 4096
    summaryTotalMaxChars: 8192    # cap cumulative
```

Truncate or re-summarize neu vuot.

---

## 6. `/compact <focus>` -- user request

User co the trigger compact voi instruction:

```
/compact Focus on user preferences
```

Loop:

1. Detect command
2. Build summary prompt voi user focus
3. Summarize
4. Apply

User-driven compact = giu cai user care, throw rest.

---

## 7. Auto trigger -- threshold

`oc/docs/concepts/compaction.md`:

```yaml
compaction:
    auto:
        tokenPercent: 80      # compact khi 80% context window
        messageCount: 50      # hoac 50 message
```

OR logic -- bat ki dieu kien nao true -> compact.

---

## 8. Compaction prompt template

```
You are compacting an agent's conversation history.
Preserve:
- All entity identifiers (paths, IDs, URLs) per policy: <policy>
- User intent and constraints
- Important tool outputs
- Active plans / TODOs

Omit:
- Routine acknowledgements
- Redundant tool result repetition
- Token-heavy verbose dialog

Output a concise summary suitable for system context.
```

LLM call rieng. Khac voi main loop LLM.

---

## 9. Failure handling

| Failure | Action |
|---------|--------|
| Summarizer LLM error | Retry once, then fallback "compaction failed, sending full history" |
| Summary too long | Re-summarize tighter |
| Paired invariant violation | Move boundary, retry |
| Disk full | Error, halt loop, alert |

---

## 10. Memory flush trong compaction

`oc/docs/concepts/compaction.md`:

> "Memory plugins flush silently before compaction"

Pattern: trigger before-compaction hook -> memory plugin viet pending data ra file -> compaction proceed.

Bao dam memory plugin (Honcho, LanceDB, ...) co data fresh truoc khi history mat raw turn.

---

## 11. OH so sanh

| | OH | OC |
|-|----|----|
| Trigger | Reactive (error pattern matching) | Proactive (threshold) |
| Paired invariant | `sanitize_conversation_messages` enforce | Boundary move |
| Identifier policy | Khong builtin | `keep` / `abstract` / `strip` |
| Successor transcript | KHONG (cong vao messages) | YES (append) |
| User-driven `/compact` | KHONG | YES |

OC compaction co structure hon. OH reactive don gian.

---

## 12. Pattern phai theo

### PATTERN -- Paired enforce

Validate truoc compact. Move boundary neu can. Test compactor voi message sequences edge case.

### PATTERN -- Keep ID by default

User thuong nho "minh sua file X". Strip = lost. Keep mac dinh, abstract khi noisy.

### PATTERN -- Test compaction recovery

Snapshot test: input history -> compact -> output history. Ensure paired invariant preserved.

---

## 13. Anti-pattern

> WARNING -- Truncate thay vi compact:
>
> ```python
> messages = messages[-20:]  # ANTI
> ```
>
> Mat info, va co the orphan tool_use o boundary.

> WARNING -- Compact moi turn:
>
> Compaction la heavy (LLM call). Trigger qua thuong = chi phi cao + behavior drift. Threshold + cooldown.

> WARNING -- Strip identifier:
>
> Default strip = agent quen file nao da sua. Co the dien.

---

## 14. Related

- [openclaw-auto-compaction-triggers](./openclaw-auto-compaction-triggers.md) -- khi trigger
- [openharness-auto-compaction](./openharness-auto-compaction.md) -- OH reactive
- [compaction-pair-rule](./compaction-pair-rule.md) -- detail rule
- [openclaw-session-transcript](./openclaw-session-transcript.md) -- file structure
- [openclaw-dreams](./openclaw-dreams.md) -- consolidation

---

## Source pins

- `oc/docs/concepts/compaction.md:17-20` -- pair rule
- `oc/docs/concepts/compaction.md:180-185` -- compaction vs pruning
- `oc/docs/concepts/compaction.md` -- identifierPolicy section
