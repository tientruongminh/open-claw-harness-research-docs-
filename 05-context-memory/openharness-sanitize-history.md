# OpenHarness -- `sanitize_conversation_messages`

> **TL;DR**
>
> `sanitize_conversation_messages` (`oh/src/openharness/engine/query.py`) la **gate-keeper** giua `_messages` va API. Tra ve **copy clean** -- strip orphan `tool_use`, ensure paired, normalize content shape. Goi moi turn truoc `api_client.messages.create`. Khong sua `_messages` goc. Pattern nay = bao ve **API contract**, dam bao Anthropic/OpenAI accept history luon.

---

## 1. Vi sao can sanitize?

Anthropic API reject:

- `tool_use` block khong co matching `tool_result`
- `tool_result` truoc `tool_use` (out of order)
- Content block shape sai
- System message mid-conversation

Loop runtime co the tao state sai (tool fail mid-execute, race condition). Sanitize = safety net **truoc khi gui**.

---

## 2. What it does

```python
def sanitize_conversation_messages(messages):
    # Step 1: collect tool_use IDs
    tool_use_ids = set()
    for msg in messages:
        for block in extract_blocks(msg):
            if block.type == "tool_use":
                tool_use_ids.add(block.id)

    # Step 2: collect tool_result IDs
    tool_result_ids = set()
    for msg in messages:
        for block in extract_blocks(msg):
            if block.type == "tool_result":
                tool_result_ids.add(block.tool_use_id)

    # Step 3: find orphans
    orphan_uses = tool_use_ids - tool_result_ids
    orphan_results = tool_result_ids - tool_use_ids

    # Step 4: trim trailing orphan tool_use (most common case)
    while messages and has_orphan_use_at_end(messages[-1], orphan_uses):
        messages.pop()

    # Step 5: normalize content shape (str -> [text block] if needed)
    sanitized = [normalize_content(msg) for msg in messages]

    return sanitized
```

---

## 3. Trim from end

Common case: assistant emit tool_use, loop crash before tool_result. Last message la orphan.

Trim:

```
msg 1: user
msg 2: assistant + tool_use(tu-1)  <- orphan!
```

Sanitize -> trim msg 2 -> only `[msg 1]` send to API.

Model re-emit fresh tool_use on next turn.

---

## 4. Normalize content

```python
def normalize_content(msg):
    if isinstance(msg.content, str):
        return msg.copy(content=[TextBlock(text=msg.content)])
    return msg
```

Some places store content as str, API expects list of blocks. Coerce.

---

## 5. Tat ca tool_use co `id`

```python
for block in extract_blocks(msg):
    if block.type == "tool_use" and not block.id:
        block.id = generate_id()  # repair
```

Repair instead of reject. Match defensive.

---

## 6. When called

`run_query`:

```python
async def run_query(context, messages):
    sanitized = sanitize_conversation_messages(messages)
    api_messages = [m.to_api_dict() for m in sanitized]

    response = await context.api_client.messages.create(
        messages=api_messages,
        ...
    )
```

Goi moi LLM call. Khong cache (vi messages change).

---

## 7. Not modify `_messages`

```python
sanitized = sanitize_conversation_messages(self._messages)
# self._messages unchanged
```

Pure function. Caller decide if want to update `_messages` (rare).

Vi sao? `_messages` la source of truth. Orphan trong `_messages` co the la **expected** (e.g., waiting for tool to complete in async case). Khong forcibly trim.

---

## 8. Error pattern khi sanitize fail

If sanitize cannot fix (vi du tool_result without tool_use somewhere middle):

```python
raise SanitizeError(
    f"Cannot sanitize: orphan tool_result {ids} mid-conversation"
)
```

Loop catch -> log -> fallback (truncate to last known-good point).

---

## 9. Pattern phai theo

### PATTERN -- Sanitize moi gui

Khong skip "vi messages chac OK". Voi async, race se xay ra.

### PATTERN -- Pure function

Sanitize doc-only on `_messages`. Caller responsibility de update.

### PATTERN -- Log warning

Trim orphan -> log. Visibility cho debug.

---

## 10. Anti-pattern

> WARNING -- Modify `_messages` in sanitize:
>
> Side effect lost track. Always return copy.

> WARNING -- Skip sanitize "for performance":
>
> Anthropic 400 cost more than 1ms sanitize.

> WARNING -- Silent trim without log:
>
> Bug invisible until production. Always log warn.

---

## 11. Related

- [openharness-messages-source-of-truth](./openharness-messages-source-of-truth.md)
- [openharness-auto-compaction](./openharness-auto-compaction.md)
- [compaction-pair-rule](./compaction-pair-rule.md)
- [chapter 4 error-and-validation](../04-tool-management/error-and-validation.md) -- orphan source

---

## Source pins

- `oh/src/openharness/engine/query.py` -- sanitize_conversation_messages
