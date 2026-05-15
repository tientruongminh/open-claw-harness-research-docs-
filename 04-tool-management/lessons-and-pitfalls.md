# Tool Management -- Lessons & Pitfalls

> **TL;DR**
>
> 10 bai hoc tu thiet ke tool management OC + OH, va 8 anti-pattern lap di lap lai. Doc tham khao khi viet tool moi, review PR tool, hoac thiet ke he agent tu dau. Tom luoc: tool la **contract** voi model (schema quality decides everything), permission **o ngoai** (defense in depth), result **immutable** (test-friendly), schema **stable** (cache friendly).

---

## 1. 10 Lessons

### Lesson 1 -- Tool la code, schema la contract

Tool **khong** la data row trong DB. Tool la class voi schema, name, execute. Co the deploy, version, test, lint giong nhu code.

```
data model = trap. code model = freedom.
```

### Lesson 2 -- Permission **o ngoai** tool

Tool **chi** lam viec cua minh. Quyen `allow / deny / approval` o layer khac (PermissionChecker, policy hook, manifest).

Vi sao? Tool tap trung 1 viec -> de test. Policy thay doi -> khong sua tool code.

### Lesson 3 -- ToolResult immutable + is_error

Khong throw exception. Tra ve `ToolResult(is_error=True, output="...")`. Loop tiep tuc. Model self-correct.

### Lesson 4 -- Schema voi description + constraint

```python
path: str = Field(min_length=1, description="...")
```

Schema phong phu -> model goi chinh xac -> giam validation error.

### Lesson 5 -- Tool name + description stable

Doi = bust cache = ton tien. Treat as breaking change.

### Lesson 6 -- Read-only marker

`is_read_only` = bypass approval cho safe tool. UX ngon, vi 80% tool call la read-only.

### Lesson 7 -- Defense in depth

3+ layer chong tool dangerous: manifest deny, policy block, hook approval, sandbox isolate. **Khong** rely 1 layer.

### Lesson 8 -- 1 tool, 1 verb

`read_file`, `delete_file`, `move_file` -- moi tool 1 hanh dong. Khong `file_op(action="...")` to lon.

### Lesson 9 -- MCP/plugin adapter pattern

Wrap external tool source qua adapter -> giu `BaseTool` contract -> harness code khong biet la wrapped.

### Lesson 10 -- Schema snapshot test

```python
def test_schema_unchanged():
    assert serialize(MyTool.schema) == load("snapshot.json")
```

CI fail neu accidentally bust cache.

---

## 2. 8 Pitfalls

### Pitfall 1 -- Catch-all `data: Any`

Schema generic = model emit random shape = parse defensive forever.

> Fix: typed schema voi `Literal`, `Union`, validator.

### Pitfall 2 -- Throw exception in execute

Loop must catch generic Exception, mat info. Model khong biet sai gi.

> Fix: catch specific, return `ToolResult(is_error=True, output="message")`.

### Pitfall 3 -- Sua tool runtime

Add/remove tool, sua description, registry thay doi = cache bust.

> Fix: tool registration eager o startup, treat schema as deploy artifact.

### Pitfall 4 -- Tool goi tool

```python
async def execute(self, args, ctx):
    other = ctx.tool_registry.get("read_file")  # ANTI
```

Nested loop = chaos.

> Fix: sub-agent pattern hoac shared lib (non-tool function).

### Pitfall 5 -- Tool inject huu it nhe

```python
async def execute(self, args, ctx):
    msgs = ctx.engine._messages  # ANTI
```

Tool nhin history -> couple tightly. Khong test duoc.

> Fix: chi inject `cwd` + `metadata`. Internal harness state ngam.

### Pitfall 6 -- Khong track side effect

Tool mutating khong tag, khong audit -> agent lam gi unclear -> trust go ngay.

> Fix: tag side effect (OC) hoac journal post-hook (OH).

### Pitfall 7 -- Approval flow infinite

Hook always block -> model retry -> hook block -> loop.

> Fix: terminate logic, max approval retries, give up gracefully.

### Pitfall 8 -- Tool count phong day

>50 tool, prompt nang 16K token, mot turn ton ngan dollar. Khong giai phap.

> Fix: tool_search meta-tool + giam default expose.

---

## 3. Self-audit checklist

Truoc khi merge tool moi, check:

- [ ] Tool name unique, snake_case, verb_noun
- [ ] Description 1-2 cau, action-oriented
- [ ] input_model voi description per field
- [ ] Constraint (min_length, ge, regex, Literal) o nhung field can
- [ ] execute catch specific exceptions, return ToolResult
- [ ] `is_read_only` defined (true/false hoac dynamic)
- [ ] Side effect declare (tag o OC) hoac journal (OH)
- [ ] Idempotent neu co the
- [ ] Unit test happy + sad path
- [ ] Schema snapshot test
- [ ] Description khong contain timestamp/random
- [ ] Khong inject internal harness state vao tool
- [ ] Khong goi tool khac trong execute

12 muc. Skip nao = tech debt.

---

## 4. PR review questions

Khi review PR them/sua tool:

1. Tool moi co the implement bang tool da co + skill khong?
2. Description du de model hieu chi viec goi?
3. Schema phan biet ro args required vs optional?
4. Co constraint chong invalid input khong?
5. Error message viet cho model doc, hay cho dev?
6. Side effect duoc declare / journal?
7. Tool co the goi nhieu lan voi cung args khong loi?
8. Permission rule update kem tool moi khong?
9. Test cover ca error path?
10. Document tool trong README/glossary?

10 cau hoi. Catch hau het van de.

---

## 5. Khi tu build harness moi -- thu tu

1. **Define BaseTool contract** -- name, description, input_model, execute, ToolResult
2. **Build ToolRegistry** -- dict, register, get, list_tools, to_api_schema
3. **Setup execute path trong loop** -- get tool, validate, call, package result, catch error
4. **Add 1 tool minimal** -- `read_file` -- test end-to-end
5. **Add 5 tool common** -- bash, grep, glob, edit_file, write_file
6. **Setup PermissionChecker** -- allow/deny mode, path patterns
7. **Setup hook surface** -- PRE/POST_TOOL_USE
8. **Add side effect tagging hoac journaling**
9. **Schema snapshot test** -- prevent cache bust
10. **Document moi tool trong glossary**

10 buoc. Build harness MVP voi tool layer **2-3 tuan** dau nguoi.

---

## 6. Tradeoff lon nhat -- batteries vs minimal

**Batteries-included (OH)**:
- Pros: onboarding nhanh, demo work nhay
- Cons: hard fork, opinionated

**Minimal (OC)**:
- Pros: customizable cao, multi-org friendly
- Cons: slow onboarding, plugin team can

Project agency / dev tool -> batteries.
Product platform / multi-tenant -> minimal.

---

## 7. 5 PR red flag

1. Tool nhin `ctx.engine` hoac internal state -> reject
2. Schema voi `Any` -> reject
3. Description thay doi -> reject hoac major release planning
4. Khong unit test -> reject
5. Tool goi tool khac -> reject

5 red flag = auto-block. Khong negotiable.

---

## 8. Mental model

```
Tool = contract + behavior

Contract = (name, description, input_model)
  - Model dung de goi
  - Stable, version-managed

Behavior = execute -> ToolResult
  - Tool tu lo
  - Error handled, idempotent if possible

Governance = wraps contract + behavior
  - Permission, hook, sandbox, audit
  - Khong nam trong tool

Registry = lookup table
  - In-memory dict
  - Stable through session
```

Triet ly: **separate concerns by layer**.

---

## 9. Related

- [concept-tool-as-contract](./concept-tool-as-contract.md) -- foundation
- [comparison](./comparison.md) -- OC vs OH detail
- [chapter 13 anti-patterns](../13-anti-patterns/index.md) -- detailed anti-pattern
- [chapter 12 ADR](../12-design-decisions/index.md) -- design records

---

## Source pins

- All notes in `04-tool-management/`
- `oh/src/openharness/tools/` -- OH implementation
- `oc/docs/plugins/` -- OC docs
