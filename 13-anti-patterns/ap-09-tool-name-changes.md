# AP-09 -- Tool Name / Description Changes Mid-Deployment

**Severity**: High

## What

Renaming or tweaking a tool's `name`, `description`, or `input_schema` description.

```python
# yesterday
class FindFilesTool(BaseTool):
    name = "find_files"
    description = "Find files matching glob."

# today
class FindFilesTool(BaseTool):
    name = "search_files"   # renamed
    description = "Search for files matching glob pattern (e.g., **/*.py)."   # rephrased
```

## Why it's tempting

- "Better wording will help the model"
- Refactor for clarity
- A/B test prompt variants

## What breaks

- Prompt cache invalidated (every active user's cache cold)
- Cost spike for ~24h until cache rebuilds
- Active sub-agents may still reference old name -> tool not found
- Historical transcripts contain old tool_use with old name -> replay breaks
- Tests / snapshots fail

## Example failure

Friday afternoon: dev renames `find_files` to `search_files` for clarity. Deploys.

Saturday: cost dashboard spikes 5x. Investigation: cache miss because tool description in system prompt changed.

Monday: customer says agent says "I don't know what `find_files` does" -> turn out it was a sub-agent that hadn't reloaded.

## Fix

Treat tool name + description as **API contract**. Versioned, deprecated, never silently changed.

For changes:

1. Add new tool: `class SearchFilesTool(BaseTool): name = "search_files"`
2. Keep old as alias / deprecated:
```python
class FindFilesTool(BaseTool):
    name = "find_files"
    description = "DEPRECATED: use search_files. Find files matching glob."
```
3. Migrate sessions / clients over time
4. Remove old in next major version

For description tweaks:

- Significant change: same as rename (cache will bust)
- Minor (typo fix): accept cache bust, do in low-traffic window

## Schema snapshot test

```python
def test_tool_schemas_stable():
    registry = create_default_registry()
    snapshot.assert_match(registry.to_api_schema(), "tool_schemas.json")
```

CI fails if tool schema accidentally changes. Update snapshot when intended.

## Related ADR

- [ADR-001 Pydantic tool args](../12-adr/adr-001-pydantic-for-tool-args.md)
- [ADR-009 stable vs volatile](../12-adr/adr-009-stable-vs-volatile-prompt.md)

## Source pins

- See [chapter 4 prompt-cache-impact](../04-tool-management/prompt-cache-impact.md)
- See [chapter 4 schema-as-contract](../04-tool-management/schema-as-contract.md)
