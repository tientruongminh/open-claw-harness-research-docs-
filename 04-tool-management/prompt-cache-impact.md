# Tool Stability & Prompt Cache -- Vi sao Tool Khong Doi Runtime

> **TL;DR**
>
> Anthropic/OpenAI co **prompt cache**: 90% cheaper neu prompt prefix giong nhau giua request. Tool schema nam o **stable head** cua prompt. Doi tool (add/remove/rename/edit description) giua session = **bust cache** = ton tien gap 10. Vi vay tool dang ky **1 lan luc startup**, **khong** runtime mutation. Day la ly do kien truc OH/OC declare tool tinh, khong dynamic generation.

---

## 1. Prompt cache la gi?

Anthropic API (2024+) cho phep cache **prefix** cua prompt. Lan goi sau, neu prefix giong, chi tinh tien part moi.

```
Request 1:
  prefix: [system prompt + tools + history 1-5]
  new: [user message 6]
  Cost: full
  Cache: stored prefix

Request 2:
  prefix: [system prompt + tools + history 1-6]
  new: [user message 7]
  Cost: only new part (10% of prefix cost)
  Cache: extended
```

Cost savings:

| | No cache | Voi cache |
|-|----------|-----------|
| Input token | $3 / 1M | $0.30 / 1M |
| Tiet kiem | 0 | 90% |

Voi agent session dai (50+ turn), prompt cache = bat buoc.

---

## 2. Stable head -- volatile tail

Cau truc prompt khuyen nghi:

```
+----------------------+
| SYSTEM PROMPT        |  <- stable (rarely change)
| - role               |
| - rules              |
| - tool specs (json)  |  <- stable -- doi = bust cache
+----------------------+
| HISTORY (messages)   |  <- append-only -- prefix stable
| - turn 1             |
| - turn 2             |
| ...                  |
+----------------------+
| CURRENT TURN         |  <- volatile -- doi every request
| - user new message   |
| - assistant emit     |
+----------------------+
```

**Tool spec** nam o stable head. Doi tool = thay doi system prompt section = bust cache toan bo.

---

## 3. Cach tool break cache

| Hanh dong | Cache hit? | Tac dong |
|-----------|-----------|----------|
| Register 5 tool luc startup, khong doi | YES | OK |
| Add 1 tool moi giua session | NO | Cache bust, tinh full tu turn moi |
| Remove 1 tool giua session | NO | Cache bust |
| Sua description cua 1 tool | NO | Cache bust |
| Sua input_schema | NO | Cache bust |
| Rename tool | NO | Cache bust |
| Reorder tool trong list | NO (! tuy provider) | Co the bust |
| Tat ca tool van so | YES | OK |

Nguyen tac vang: **schema serialize giong giong nhau byte-for-byte**.

---

## 4. Anti-pattern dien hinh

### Dynamic tool registration

```python
# ANTI-PATTERN
async def handle_first_message(msg, registry):
    if "github" in msg:
        registry.register(GitHubTool())  # add runtime
    if "slack" in msg:
        registry.register(SlackTool())
```

Cac turn sau bust cache vi tool list khac. Ton 10x tien.

### Fix

```python
# GOOD
def startup():
    registry.register(GitHubTool())  # always
    registry.register(SlackTool())   # always
```

Dang ky tat ca luc startup. Cost cho 1-2 tool extra trong prompt nho hon cost bust cache.

---

## 5. Schema serialization stability

JSON dict khong order. Pydantic `model_json_schema()` co the output thu tu khac giua version Pydantic.

```python
# Pydantic 2.5
{"type": "object", "properties": {"a": ..., "b": ...}, "required": [...]}

# Pydantic 2.6
{"properties": {"a": ..., "b": ...}, "required": [...], "type": "object"}
```

Khac byte = cache miss.

**Fix**: serialize voi sorted keys o tang harness:

```python
def to_api_schema(self):
    return {
        "name": self.name,
        "description": self.description,
        "input_schema": _sort_keys_recursive(self.input_model.model_json_schema()),
    }
```

OH/OC nen co utility nay (toi luc viet, OH chua co -- co the la bug latent).

---

## 6. Tool description -- viet 1 lan, on def

Description la **van ban tu** -- de bi sua "cho hay hon" qua thoi gian.

```python
# v1
description = "Read a file from disk"

# v2 -- developer "improve"
description = "Reads a file from local filesystem and returns content"
```

Cache bust. Co the lam developer hieu nham la "minh chi sua text".

**Quy tac**: Description **stable**. Improve lan **chuan bi major release**, khong adhoc.

---

## 7. Tool count tradeoff

> "More tools = bigger system prompt = more tokens per request = slower"

| So tool | Token system prompt | Time-to-first-token |
|---------|--------------------|--------------------|
| 5 | ~1K | Fast |
| 20 | ~3K | OK |
| 50 | ~8K | Slow nhung cache giup |
| 100+ | ~15K+ | Cham, hard to fit window |

Voi >50 tool, dung `tool_search` meta-tool (xem [tool-search-meta-tool](./tool-search-meta-tool.md)) -- giam tool visible mac dinh, model search them.

---

## 8. OpenClaw -- multi-agent cache

OpenClaw co nhieu agent. Moi agent prompt khac. Cache theo **agent + thread**.

Neu 1 plugin add tool to all agents giua session -> bust cache cho **tat ca agent**. Hau qua to.

Vi vay OC plugin lifecycle bat buoc dang ky tool **luc startup plugin**, khong runtime.

---

## 9. Pattern phai theo

### PATTERN -- Tool stable through deploy

Tool list = deployment artifact. Doi tool = release moi.

### PATTERN -- Description go through review

Doi description = PR review (giong code change).

### PATTERN -- Schema snapshot test

```python
def test_tool_schema_unchanged():
    schema = json.dumps(MyTool().to_api_schema(), sort_keys=True)
    expected = open("test_data/tool_schemas/my_tool.json").read().strip()
    assert schema == expected, "Tool schema changed -- update snapshot intentionally"
```

CI fail neu accidentally doi.

### PATTERN -- Token budget monitoring

Log token system prompt moi turn. Spike = bug.

---

## 10. Anti-pattern

> WARNING -- Random in description:
>
> ```python
> description = f"Read a file (server time: {now()})"  # KHONG
> ```
>
> Description **deterministic**, khong xuat hien random/timestamp.

> WARNING -- Inject ctx vao description:
>
> ```python
> @property
> def description(self):
>     return f"Available for user {self.user_id}"  # KHONG
> ```
>
> Description la **class-level constant**. Per-user filter o tang permission, khong tang prompt.

> WARNING -- Feature flag toggle tool:
>
> Feature flag bat/tat tool runtime = cache bust moi khi flag flip. Group flag thanh batch deploy.

---

## 11. Cache hit metrics

API tra ve cache stats (Anthropic):

```json
{
    "usage": {
        "input_tokens": 1500,
        "cache_creation_input_tokens": 0,
        "cache_read_input_tokens": 8500
    }
}
```

`cache_read_input_tokens` cao = good. `cache_creation_input_tokens` cao = bust cache. Track metric nay trong dashboard.

---

## 12. Related

- [openharness-tool-registry](./openharness-tool-registry.md) -- to_api_schema flow
- [openharness-base-tool](./openharness-base-tool.md) -- description la const
- [schema-as-contract](./schema-as-contract.md) -- contract stability
- [chapter 6 prompt-cache-design](../06-prompt-skills/prompt-cache-design.md) -- prompt level
- [tool-search-meta-tool](./tool-search-meta-tool.md) -- giam tool visible

---

## Source pins

- Anthropic prompt caching docs: https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching
- `oh/src/openharness/tools/base.py:35-57` -- to_api_schema
- `oc/docs/concepts/system-prompt.md` -- prompt structure
