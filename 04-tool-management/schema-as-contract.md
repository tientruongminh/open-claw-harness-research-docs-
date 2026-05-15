# Schema as Contract -- input_model La Hop Dong Voi Model

> **TL;DR**
>
> `input_model` (Pydantic/TypeBox) khong chi la **type check** -- no la **contract** ma harness expose cho LLM. Model dung schema de quyet dinh args dung cach goi. Schema phai **chinh xac** (khong lung lay), **tu tai lieu** (description, example), **stable** (khong doi giua deploy). Quality cua schema quyet dinh quality goi tool. Nguoi viet tool **dau tu thoi gian** vao schema = giam loi runtime gap 10.

---

## 1. Vi sao schema la contract?

LLM nhin thay JSON Schema:

```json
{
    "name": "read_file",
    "input_schema": {
        "type": "object",
        "properties": {
            "path": {"type": "string", "description": "Path to file"},
            "encoding": {"type": "string", "default": "utf-8"}
        },
        "required": ["path"]
    }
}
```

Model:
- Hieu `path` la required string
- Hieu `encoding` optional, default utf-8
- Emit `tool_use` voi `{"path": "...", "encoding": "..."}`

Neu schema sai (vd: `path` la "string array"), model goi voi list -> validation fail tang harness -> ton turn.

Schema = **language between harness and model**.

---

## 2. 4 yeu cau cua schema tot

### (1) Chinh xac

Type match thuc te tool can. Khong dung `Any`, `Optional[Any]`.

### Bad

```python
class BadInput(BaseModel):
    data: Any  # Model emit gi tuy
```

### Good

```python
class GoodInput(BaseModel):
    path: str = Field(min_length=1)
    line_start: int = Field(ge=1)
    line_end: int = Field(ge=1)
```

### (2) Co description

Moi field co `description`. Day la **hint** cho model.

```python
class ReadFileInput(BaseModel):
    path: str = Field(
        description="Absolute path to file. Relative paths resolved against cwd."
    )
    encoding: str = Field(
        default="utf-8",
        description="Text encoding. Use 'binary' for non-text files.",
    )
```

### (3) Vidu (optional nhung huu ich)

```python
path: str = Field(
    description="...",
    examples=["/home/user/file.txt", "./relative/path.md"],
)
```

JSON Schema standard ho tro `examples`. Anthropic API include trong context model -> better calling.

### (4) Stable

Khong doi giua deploy. Doi = bust cache (xem [prompt-cache-impact](./prompt-cache-impact.md)).

---

## 3. Validation rules -- prevent bad call

Pydantic ho tro vary validation:

```python
from pydantic import Field, field_validator

class WriteFileInput(BaseModel):
    path: str = Field(min_length=1, max_length=1024)
    content: str = Field(max_length=10_000_000)  # 10MB cap
    mode: Literal["overwrite", "append"] = "overwrite"

    @field_validator("path")
    def must_be_in_workspace(cls, v):
        if v.startswith("/etc") or "/proc" in v:
            raise ValueError("Path outside allowed scope")
        return v
```

Validate tang **input_model** = block call truoc khi vao tool logic.

---

## 4. Type hint quan trong

Model behave tot voi type cu the:

| Type | Model accuracy |
|------|----------------|
| `str` | OK |
| `Literal["a", "b", "c"]` | EXCELLENT (model pick from list) |
| `Enum` | Excellent |
| `int` | OK |
| `bool` | OK |
| `list[str]` | OK |
| `Union[X, Y]` | OK nhung tang chance sai |
| `Any` | TERRIBLE -- model emit random |
| `dict` | KEM -- model khong biet shape |

**Khuyen nghi**: dung `Literal` cho enum-like, `Union` only when really needed, never `Any`.

---

## 5. Optional vs default

```python
class Bad(BaseModel):
    timeout: Optional[int]  # None or int -- model confused

class Good(BaseModel):
    timeout: int = 30  # always int, model knows default
```

Optional nen dung khi **None co semantic khac voi default value**.

---

## 6. Nested models

```python
class FileRange(BaseModel):
    start: int = Field(ge=1)
    end: int = Field(ge=1)

class ReadFileInput(BaseModel):
    path: str
    range: Optional[FileRange] = None
```

JSON Schema generate nested object correctly. Model can construct:

```json
{
    "path": "x.py",
    "range": {"start": 1, "end": 100}
}
```

Nested OK nhung dung **shallow** (1-2 cap). Sau hon -> model dien nham.

---

## 7. Discriminated union -- de model phan biet

```python
class GitHubCreateIssue(BaseModel):
    op: Literal["create_issue"]
    title: str

class GitHubCloseIssue(BaseModel):
    op: Literal["close_issue"]
    issue_id: int

class GitHubInput(BaseModel):
    action: Union[GitHubCreateIssue, GitHubCloseIssue] = Field(discriminator="op")
```

Model emit `{"action": {"op": "create_issue", "title": "..."}}` -- ro rang. Khong dung discriminator -> model confuse.

Nhung **khuyen nghi**: split thanh **2 tool rieng** (`github_create_issue`, `github_close_issue`). Don gian hon, model accuracy cao hon.

---

## 8. Description style guide

### Tools

Tool description: 1-2 cau, action-verb.

```python
description = "Read a file from disk and return its content as text."
```

Khong tot:

```python
description = "This is a tool that you can use to read files. It supports many encodings. Useful for reading configs."  # qua wordy
```

### Field

Field description: 1 cau, focus on **meaning + constraint**.

```python
path: str = Field(description="Absolute path. Must exist.")
```

Khong tot:

```python
path: str = Field(description="path")  # khong info gi them
```

---

## 9. Schema evolution

Khi tool can them feature:

### Khong break:
- Add optional field voi default
- Loosen constraint (max_length tang)

### Break:
- Remove field
- Rename field
- Change required to optional (or vice versa)
- Tighten constraint

Break change = doi tool name (`read_file_v2`) hoac deprecate notice + migration window.

---

## 10. Test schema quality

```python
async def test_schema_accepts_typical_input():
    args = ReadFileInput(path="/tmp/test.txt")
    assert args.encoding == "utf-8"

async def test_schema_rejects_bad_input():
    with pytest.raises(ValidationError):
        ReadFileInput(path="")  # min_length=1

async def test_schema_documents_fields():
    schema = ReadFileInput.model_json_schema()
    for prop in schema["properties"].values():
        assert "description" in prop, "Field missing description"
```

CI gate: no description = fail build.

---

## 11. Pattern phai theo

### PATTERN -- 1 tool, 1 action

Khong gom hanh dong qua action discriminator. Tach thanh tool rieng.

### PATTERN -- Description voi do dai

Tool: 1-2 cau. Field: 1 cau. Khong wall of text.

### PATTERN -- Co constraint khi co

`min_length`, `max_length`, `ge`, `le`, regex pattern -- giup model emit hop le.

### PATTERN -- Schema snapshot test

Snap JSON Schema, CI fail neu accidentally doi.

---

## 12. Anti-pattern

> WARNING -- Schema khong description:
>
> ```python
> class Input(BaseModel):
>     a: str
>     b: int
> ```
>
> Model phai doan. Sai lien.

> WARNING -- Catch-all `data: dict`:
>
> Model emit random key. Khong validate gi. Tool logic phai parse defensively. Tat lo.

> WARNING -- Schema thay doi runtime:
>
> ```python
> class Input(BaseModel):
>     @field_validator(...)
>     def random_constraint(cls, v):
>         if random() > 0.5: raise ...  # KHONG
> ```
>
> Schema phai deterministic.

---

## 13. Khi schema phai dynamic (rare)

Vai truong hop tool can schema phu thuoc context (vd: `db_query` accept schema theo connected DB).

Approach:

- (a) Generate tool per DB connection -> registry co N tool
- (b) Use generic schema (`query: str`), tool tu parse

(b) loi cho model, (a) ton cache. Tradeoff -- thuong (a) tot hon khi N nho (< 10).

---

## 14. Related

- [openharness-base-tool](./openharness-base-tool.md) -- input_model field
- [openharness-tool-registry](./openharness-tool-registry.md) -- schema serialize
- [prompt-cache-impact](./prompt-cache-impact.md) -- schema stability
- [error-and-validation](./error-and-validation.md) -- validation flow
- [openclaw-tool-registration](./openclaw-tool-registration.md) -- TypeBox version

---

## Source pins

- `oh/src/openharness/tools/base.py:35-57` -- to_api_schema
- https://json-schema.org -- spec
- https://docs.pydantic.dev -- Pydantic
- https://github.com/sinclairzx81/typebox -- TypeBox
