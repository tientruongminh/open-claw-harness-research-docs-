# Amoiq Gateway Blueprint

> **TL;DR**
>
> Apply 7-wall lessons to Amoiq Backend Customer. Concrete: keep existing CVEF workflow engine but adopt: (1) `_messages` source of truth pattern; (2) sanitize-at-API-boundary; (3) reactive compaction; (4) `BaseTool` abstract + `ToolRegistry`; (5) `build_system_prompt` pure function; (6) `before_tool_call` hook for audit + permission; (7) per-tenant secrets via env. Specific files to refactor + new helpers.

---

## 1. Amoiq current architecture (recap)

```
src/app/
├── cb_api/          # FastAPI endpoints
├── cb_services/
│   ├── cb_chat/
│   │   ├── cb_graphs/    # LangGraph workflows
│   │   │   └── cb_registry.py  # 170 tools registered
│   │   └── cb_rag/       # RAG retrieval
│   └── cb_tools/         # tool implementations (170 of them)
└── core/
```

Key facts:

- LangGraph as runtime
- 170 tools across 23 domains
- Multi-tenant via `X-Tenant-ID` header
- Postgres for state
- Redis for cache

Strengths: domain rich. Weaknesses: prompt assembly scattered, no clear `_messages` boundary, compaction implicit, hook system partial.

---

## 2. Wall-by-wall blueprint

### Wall 1: Loop

Amoiq uses LangGraph. The "loop" is graph traversal. That's OK, but:

**Recommend**:

- Define `_messages` explicitly per graph state
- Sanitize before each LLM node
- Add max-turns guard at graph-level

**File**: `cb_services/cb_chat/cb_graphs/*.py`

```python
# add to graph state
class GraphState(TypedDict):
    messages: list[ConversationMessage]
    sanitized_messages: list[dict]   # populated each LLM step
    turn_count: int
```

### Wall 2: Tool

Amoiq has 170 tools. Audit:

- Do all subclass a common `BaseTool`?
- Are inputs Pydantic models?
- Returns standardized `ToolResult`?

**Recommend**:

- Migrate to common `BaseTool` (see [tool-base-class](./tool-base-class.md))
- Standardize `is_read_only` flag
- Add `safe_execute` wrapper

**File**: `src/app/cb_services/cb_tools/_base.py` (NEW)

```python
class CrmToolBase(BaseTool):
    """Amoiq-specific base, adds X-Tenant-ID, api_key from ctx.metadata."""
    
    async def safe_execute(self, args, ctx):
        # populate tenant + auth from ctx
        ctx.metadata.setdefault("tenant_id", get_tenant_id())
        return await super().safe_execute(args, ctx)
```

Then sub-class for each domain (orders, customers, ...).

### Wall 3: Context

**Recommend**:

- `_messages` per conversation_id (Postgres-backed)
- JSONL mirror to S3 for audit / replay
- `sanitize_conversation_messages` before each Claude call

**File**: `src/app/cb_services/cb_chat/cb_state.py` (NEW or refactor)

```python
class ConversationState:
    def __init__(self, conversation_id: str):
        self.id = conversation_id
        self._messages: list[ConversationMessage] = []
    
    def append(self, msg):
        self._messages.append(msg)
        # persist to Postgres async
    
    def to_api(self) -> list[dict]:
        sanitized = sanitize(self._messages)
        return [serialize(m) for m in sanitized]
```

### Wall 4: Memory

**Recommend**:

- Per-tenant `MEMORY.md` in tenant config
- Per-customer notes in `cb_memory.<customer_id>.md`
- Bootstrap inject capped at 5K chars
- RAG via existing `cb_rag` for larger knowledge

**File**: `src/app/cb_services/cb_chat/cb_memory.py` (NEW)

```python
def load_tenant_memory(tenant_id: str) -> str:
    path = MEMORY_DIR / tenant_id / "MEMORY.md"
    if not path.exists():
        return ""
    return path.read_text()[:5000]
```

### Wall 5: Prompt

Amoiq workflow prompts often inline + scattered.

**Recommend**:

- One `build_system_prompt(agent_id, tenant_id, ctx)` function
- Sections: agent identity (DB), tenant memory, bootstrap (tools), env
- Snapshot tests for each agent

**File**: `src/app/cb_services/cb_chat/cb_prompt.py` (NEW)

```python
def build_system_prompt(agent_id, tenant_id, cwd=None):
    base = load_agent_base_prompt(agent_id)        # from DB
    memory = load_tenant_memory(tenant_id)
    env = _format_environment(cwd)
    return f"{base}\n\n{memory}\n\n{env}"
```

### Wall 6: Model & Provider

**Recommend**:

- `Runtime` interface (Anthropic, OpenAI, Azure)
- Per-tenant `auth_profile` mapping
- Failover chain config

**File**: `src/app/cb_services/cb_chat/cb_runtime.py` (NEW)

```python
class Runtime(ABC):
    @abstractmethod
    async def stream(self, system, messages, tools): ...

class AnthropicRuntime(Runtime): ...
class AzureRuntime(Runtime): ...

def get_runtime(model_alias: str, tenant_id: str) -> Runtime:
    model = resolve_model(model_alias)
    profile = get_auth_profile(tenant_id, model.provider)
    if model.provider == "anthropic":
        return AnthropicRuntime(profile.api_key, model=model.id)
    ...
```

### Wall 7: Channels & I-O

Amoiq has channels via cb_api (web, fanpage, sms).

**Recommend**:

- Each channel = thin adapter, not in chat logic
- Stream events (text_delta, tool_use_complete) consistently across channels
- Capabilities advertised (max len, format)

**Files**: `src/app/cb_api/v2/chat/*.py`

Refactor each channel handler to:

```python
@router.post("/web/message/stream")
async def web_stream(req):
    engine = get_session(req.user_id, req.tenant_id, req.agent_id)
    async for event in engine.submit_message_stream(req.text):
        yield format_for_web(event)
```

---

## 3. Wall 8: Governance (added)

**Recommend**:

- `before_tool_call` hook for audit
- `after_tool_call` hook for cost tracking
- Approval flow for destructive tools (limited set: refund_order, delete_user_data)
- Secret loading via env (already partial)

**File**: `src/app/cb_services/cb_chat/cb_hooks.py` (NEW)

```python
async def audit_tool_call(event):
    await audit_log.write({
        "ts": now(),
        "tenant_id": event.ctx.tenant_id,
        "tool": event.tool.name,
        "args_redacted": redact(event.args),
    })
    return "continue"
```

---

## 4. Migration plan

Don't refactor all at once. Phase:

### Phase 1 (2 weeks)

- Adopt `BaseTool` for new tools
- Add `_messages` to graph state
- Add `sanitize_conversation_messages` at LLM boundary
- Add `before_tool_call` audit hook

### Phase 2 (1 month)

- Migrate existing 170 tools to `BaseTool`
- Add `build_system_prompt` central function
- Snapshot tests for top 5 agents

### Phase 3 (2 months)

- Add `Runtime` interface, multi-provider
- Implement reactive compaction
- Add approval flow for destructive tools

### Phase 4 (3 months)

- Per-tenant secret rotation
- Plugin manifest for new tool packages
- Hot reload support (if not yet)

---

## 5. Specific files to add

```
src/app/cb_services/cb_chat/
├── cb_state.py             # NEW: ConversationState
├── cb_prompt.py            # NEW: build_system_prompt
├── cb_runtime.py           # NEW: Runtime interface + Anthropic/OpenAI
├── cb_compaction.py        # NEW: sanitize + compact
├── cb_memory.py            # NEW: tenant + customer memory
├── cb_hooks.py             # NEW: audit / metric hooks
└── cb_governance.py        # NEW: permission + approval

src/app/cb_services/cb_tools/
└── _base.py                # NEW: CrmToolBase
```

7 new files. ~1000 LOC total addition.

---

## 6. Specific files to refactor

```
src/app/cb_services/cb_chat/cb_graphs/cb_registry.py
    # change registration to use BaseTool pattern

src/app/cb_services/cb_chat/cb_graphs/*.py
    # each graph: add _messages to state, sanitize at LLM nodes

src/app/cb_api/v2/chat/web.py
src/app/cb_api/v2/chat/fanpage.py
src/app/cb_api/v2/chat/sms.py
    # channel adapters: convert to event-based streaming
```

---

## 7. Backward compat

While refactoring, support old + new:

```python
class HybridChat:
    def __init__(self):
        self.legacy_workflow = load_legacy()
        self.new_engine = NewEngine()
    
    async def respond(self, req):
        if req.tenant_id in MIGRATED_TENANTS:
            return await self.new_engine.respond(req)
        return await self.legacy_workflow.respond(req)
```

Migrate tenant-by-tenant. Verify each.

---

## 8. Risk analysis

| Risk | Mitigation |
|------|-----------|
| Tool migration breaks existing flows | Snapshot tests + canary tenants |
| Performance regression | Benchmark before/after each phase |
| Audit log volume explosion | Sample logs in early phase |
| Multi-provider cost increase | Keep failover off initially |
| Memory migration loses data | Manual MEMORY.md curation |

---

## 9. Metrics to track

Before / after each phase:

- p99 chat latency
- Tokens per session (input + output)
- Cost per session
- Tool call success rate
- Compaction events / day
- Tool registration count

Aim: no regression.

---

## 10. Quick wins (1 week)

If short on time, do this first:

1. Add `_messages` to graph state (1 day)
2. Add `sanitize` at API boundary (1 day)
3. Add `before_tool_call` audit hook (1 day)
4. Per-tenant memory MD bootstrap (2 days)

These 4 changes: better debugging, less cost, traceability. Low risk.

---

## 11. What NOT to do

> Don't rewrite from scratch. Amoiq has domain knowledge in 170 tools. Reuse.

> Don't drop LangGraph. Works fine as loop runtime.

> Don't add OC plugin process model. Overkill for in-process FastAPI.

> Don't drop multi-tenant header pattern. Just add layer-level validation.

---

## 12. Related

- [introduction-to-blueprint](./introduction-to-blueprint.md)
- [minimal-loop-300-loc](./minimal-loop-300-loc.md)
- [extension-roadmap](./extension-roadmap.md)
- All previous chapters apply
