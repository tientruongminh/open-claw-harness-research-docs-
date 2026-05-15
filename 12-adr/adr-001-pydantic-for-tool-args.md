# ADR-001 -- Pydantic for Tool Argument Validation

## Status

Accepted (OH). Both Pydantic (OH) and TypeBox (OC) used for equivalent purpose.

## Context

Tools accept structured args from LLM. LLM emits JSON. Need to:

- Validate at runtime (model occasionally emits malformed)
- Self-document (LLM reads schema)
- Generate API schema (Anthropic's `tools[].input_schema`)

Options:
- JSONSchema raw (verbose, no validation code)
- Marshmallow (less type-friendly)
- attrs (no JSON schema generation)
- Pydantic v2 (typed, validates, generates JSONSchema)
- TypeBox (TypeScript equiv)

## Decision

**Use Pydantic for input models in Python harnesses. Use TypeBox in TypeScript.**

Define each tool's args as a Pydantic `BaseModel` subclass with `Field` descriptors.

```python
class ReadFileInput(BaseModel):
    path: str = Field(min_length=1, description="...")
```

## Consequences

### Positive

- Type-safe: `args.path` autocomplete + type-checked
- Validation: `BaseModel(**raw)` raises clear errors
- Schema export: `model_json_schema()` for API
- Self-documenting: `description` flows to LLM

### Negative

- Pydantic v2 dependency (~1MB)
- Some Anthropic-specific schema tweaks needed
- Validation cost per call (~0.5ms)

### Neutral

- TypeBox required for TS equivalent (added dep)

## Alternatives considered

- **Raw JSONSchema**: Verbose. Manual validation. Rejected.
- **`@dataclass` + manual validation**: No JSONSchema generation. Rejected.
- **Pydantic v1**: Slower validation. Use v2.

## Source pins

- `oh/src/tools/base.py`
- `oc/src/typebox-schema.ts`
