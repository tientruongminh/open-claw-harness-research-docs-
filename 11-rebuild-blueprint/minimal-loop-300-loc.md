# Minimal Loop -- The Engine (~300 LOC)

> **TL;DR**
>
> `QueryEngine` ties all pieces together. ~200 LOC + ~100 LOC supporting = ~300 LOC. Methods: `submit_message_stream`, `_run_turn`, `_dispatch_tool`. Max-turns guard. Compaction retry. Pair-safe sanitization. After implementing, you have working harness.

---

## 1. The class

```python
# miniharness/engine.py
import os
from pathlib import Path
from anthropic import AsyncAnthropic

from miniharness.types import (
    ConversationMessage,
    TextBlock,
    ToolUseBlock,
    ToolResultBlock,
    ToolExecutionContext,
)
from miniharness.events import EngineEvent
from miniharness.runtime import AnthropicRuntime
from miniharness.tools import create_default_registry
from miniharness.tools.base import ToolRegistry
from miniharness.permission import PermissionManager, PermissionMode
from miniharness.prompt import build_system_prompt
from miniharness.memory import load_memory
from miniharness.compaction import compact_messages, is_prompt_too_long_error
from miniharness.store import MessageStore


MAX_TURNS_DEFAULT = 25


class QueryEngine:
    def __init__(
        self,
        session_id: str,
        cwd: str | None = None,
        model: str = "claude-3-5-sonnet-20241022",
        permission_mode: PermissionMode = PermissionMode.DEFAULT,
        tool_registry: ToolRegistry | None = None,
        api_client: AsyncAnthropic | None = None,
        max_turns: int = MAX_TURNS_DEFAULT,
        session_dir: Path | None = None,
    ):
        self.session_id = session_id
        self.cwd = cwd or os.getcwd()
        self.model = model
        self.max_turns = max_turns

        api_client = api_client or AsyncAnthropic()
        self.runtime = AnthropicRuntime(api_client, model=model)

        self.tools = tool_registry or create_default_registry()
        self.permission = PermissionManager(mode=permission_mode)

        session_dir = session_dir or (Path.home() / ".miniharness" / "sessions")
        self.store = MessageStore(persist_path=session_dir / f"{session_id}.jsonl")
        self.store.load()

        self.tool_ctx = ToolExecutionContext(cwd=self.cwd)

    def _system_prompt(self) -> str:
        memory = load_memory(cwd=self.cwd)
        return build_system_prompt(cwd=self.cwd, memory_content=memory)

    async def submit_message_stream(self, text: str):
        self.store.append(ConversationMessage(role="user", content=text))

        for turn in range(self.max_turns):
            yield EngineEvent(type="turn_start")

            try:
                async for event in self._run_turn():
                    yield event
            except Exception as e:
                yield EngineEvent(type="error", reason=str(e))
                return

            # check if last assistant message ended without tool_use
            last = self.store.messages()[-1]
            if last.role == "assistant" and not self._has_tool_use(last):
                yield EngineEvent(type="turn_end")
                return

        yield EngineEvent(
            type="turn_end",
            reason=f"max_turns ({self.max_turns}) reached",
        )

    def _has_tool_use(self, msg: ConversationMessage) -> bool:
        if not isinstance(msg.content, list):
            return False
        return any(isinstance(b, ToolUseBlock) for b in msg.content)

    async def _run_turn(self):
        compaction_retries = 0
        while True:
            try:
                async for event in self._stream_once():
                    yield event
                return
            except Exception as e:
                if is_prompt_too_long_error(e) and compaction_retries < 3:
                    yield EngineEvent(type="compaction_started")
                    old = self.store.messages()
                    new = await compact_messages(old, self.runtime.client)
                    self.store.clear()
                    for m in new:
                        self.store.append(m)
                    yield EngineEvent(type="compaction_complete")
                    compaction_retries += 1
                    continue
                raise

    async def _stream_once(self):
        system = self._system_prompt()
        messages = self.store.to_api_messages()
        tools_schema = self.tools.to_api_schema()

        assistant_text = ""
        tool_uses: list[dict] = []

        async for me in self.runtime.stream(system, messages, tools_schema):
            if me.type == "text_delta":
                assistant_text += me.text
                yield EngineEvent(type="assistant_text", text=me.text)
            elif me.type == "tool_use_complete":
                tool_uses.append({
                    "id": me.tool_id,
                    "name": me.tool_name,
                    "input": me.tool_input_final or {},
                })
            elif me.type == "message_stop":
                pass

        # build assistant message
        blocks = []
        if assistant_text:
            blocks.append(TextBlock(text=assistant_text))
        for tu in tool_uses:
            blocks.append(ToolUseBlock(id=tu["id"], name=tu["name"], input=tu["input"]))

        if blocks:
            self.store.append(ConversationMessage(role="assistant", content=blocks))

        if not tool_uses:
            return   # no tools -> turn ends naturally

        # dispatch tools, build user message with tool_results
        tool_results: list[ToolResultBlock] = []
        for tu in tool_uses:
            yield EngineEvent(
                type="tool_call_start",
                tool_name=tu["name"],
                tool_args=tu["input"],
            )

            tool = self.tools.get(tu["name"])
            if tool is None:
                tool_results.append(ToolResultBlock(
                    tool_use_id=tu["id"],
                    content=f"Unknown tool: {tu['name']}",
                    is_error=True,
                ))
                yield EngineEvent(
                    type="tool_call_result",
                    tool_name=tu["name"],
                    tool_result="Unknown tool",
                    tool_is_error=True,
                )
                continue

            decision = self.permission.allows(tool, tu["input"])
            if not decision.allow:
                tool_results.append(ToolResultBlock(
                    tool_use_id=tu["id"],
                    content=f"Permission denied: {decision.reason}",
                    is_error=True,
                ))
                yield EngineEvent(
                    type="permission_denied",
                    tool_name=tu["name"],
                    reason=decision.reason,
                )
                continue

            result = await tool.safe_execute(tu["input"], self.tool_ctx)
            tool_results.append(ToolResultBlock(
                tool_use_id=tu["id"],
                content=result.output,
                is_error=result.is_error,
            ))
            yield EngineEvent(
                type="tool_call_result",
                tool_name=tu["name"],
                tool_result=result.output[:500],
                tool_is_error=result.is_error,
            )

        # append user message with all tool_results
        self.store.append(ConversationMessage(role="user", content=tool_results))
```

~150 LOC. Includes compaction retry, max-turns guard, tool dispatch.

---

## 2. Invariants enforced

Per loop:

1. Every turn yields `turn_start` then `turn_end` (or `error`).
2. Tool dispatch preserves `tool_use` -> `tool_result` pair.
3. Max turns hard cap.
4. Compaction max 3 retries.
5. All exceptions yield `error` event.

---

## 3. CLI entry point

```python
# miniharness/cli.py
import asyncio
import argparse
import uuid

from miniharness.engine import QueryEngine
from miniharness.permission import PermissionMode


async def run(args):
    engine = QueryEngine(
        session_id=args.session or uuid.uuid4().hex,
        permission_mode=PermissionMode[args.mode.upper().replace("-", "_")],
        cwd=args.cwd,
    )

    if args.message:
        await consume(engine, args.message)
    else:
        await repl(engine)


async def consume(engine, text):
    async for event in engine.submit_message_stream(text):
        _render(event)


async def repl(engine):
    print("MiniHarness REPL. Type 'exit' to quit.\n")
    while True:
        try:
            user = input("\n> ").strip()
        except (EOFError, KeyboardInterrupt):
            print()
            return
        if user.lower() in {"exit", "quit"}:
            return
        if not user:
            continue
        async for event in engine.submit_message_stream(user):
            _render(event)


def _render(e):
    if e.type == "assistant_text":
        print(e.text, end="", flush=True)
    elif e.type == "tool_call_start":
        print(f"\n[tool] {e.tool_name}({e.tool_args})")
    elif e.type == "tool_call_result":
        status = "ERROR" if e.tool_is_error else "OK"
        print(f"[result {status}] {e.tool_result[:200]}")
    elif e.type == "permission_denied":
        print(f"\n[denied] {e.reason}")
    elif e.type == "compaction_started":
        print("\n[compacting...]")
    elif e.type == "compaction_complete":
        print("[compact done]")
    elif e.type == "error":
        print(f"\n[ERROR] {e.reason}")
    elif e.type == "turn_end":
        if e.reason:
            print(f"\n[turn end: {e.reason}]")


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--message", "-m", help="Single message mode")
    parser.add_argument("--session", help="Session ID (resume)")
    parser.add_argument("--mode", default="default", choices=["default", "plan", "full-auto"])
    parser.add_argument("--cwd", default=None)
    args = parser.parse_args()
    asyncio.run(run(args))


if __name__ == "__main__":
    main()
```

~50 LOC CLI.

---

## 4. Run it

```bash
# install
pip install anthropic pydantic

# env
export ANTHROPIC_API_KEY="sk-ant-..."

# single message
python -m miniharness --message "list python files here"

# REPL
python -m miniharness

# full-auto mode (no prompts)
python -m miniharness --mode full-auto

# plan mode (read-only)
python -m miniharness --mode plan --message "what files are here?"
```

Working harness.

---

## 5. LOC summary

```
types.py:         ~80 LOC
tools/base.py:    ~75 LOC (BaseTool + Registry)
tools/read_file:  ~30 LOC
tools/write_file: ~30 LOC
tools/bash:       ~40 LOC
tools/memory:     ~50 LOC
store.py:        ~125 LOC
prompt.py:        ~55 LOC
permission.py:    ~55 LOC
memory.py:        ~30 LOC
runtime.py:       ~80 LOC
events.py:        ~25 LOC
compaction.py:    ~80 LOC
engine.py:       ~150 LOC
cli.py:           ~50 LOC
                  -----
Total:           ~955 LOC
```

Over 300. But each file <150 LOC.

Strip if you want closer to 300:

- Remove `MemoryStore.load`
- Remove proactive compaction
- Skip 2 tools
- Skip CLI args
- Skip JSONL loading

Strict 300 = barely functional. 1000 = robust learning artifact.

---

## 6. Architecture recap

```
  CLI / consumer
       |
       v   async for EngineEvent
  QueryEngine.submit_message_stream
       |
       +----> MessageStore (append, sanitize, persist)
       |
       +----> _system_prompt -> build_system_prompt + load_memory
       |
       +----> _run_turn (compaction retry wrapper)
       |       |
       |       v
       |     _stream_once
       |       |
       |       +----> AnthropicRuntime.stream
       |       |       |
       |       |       v
       |       |     Anthropic API
       |       |
       |       +----> ToolRegistry.get
       |       |
       |       +----> PermissionManager.allows
       |       |
       |       +----> Tool.safe_execute
       |               |
       |               v
       |             ToolExecutionContext
       |
       v
   yield EngineEvent
```

7 walls visible: loop, tool, memory (store + MEMORY.md), prompt, runtime, permission, events.

---

## 7. What's missing for production

- Hooks
- Audit log
- Approval flow async
- Multi-tenant
- Multi-provider failover
- Sandbox
- Sub-agent spawn
- Metrics + traces
- Channels (Slack, Telegram)

Cover later in extension roadmap.

---

## 8. Pattern phai theo

### PATTERN -- Engine = thin coordinator

Delegate to subsystems.

### PATTERN -- Max turns hard cap

Prevent infinite loop.

### PATTERN -- Compaction reactive + retry bounded

Self-heal context overflow.

### PATTERN -- Yield events incrementally

Stream UX.

### PATTERN -- Single source of truth = MessageStore

All other code reads / writes via it.

---

## 9. Anti-pattern

> WARNING -- No max_turns:
>
> Infinite loop possible. Cap.

> WARNING -- Engine accesses Anthropic SDK directly:
>
> Couples loop. Runtime abstracts.

> WARNING -- Hooks inline in engine:
>
> No flexibility. Add hook surface (later).

---

## 10. Test

```python
@pytest.mark.asyncio
async def test_engine_simple_message():
    # mock client returning text response with no tool
    mock_client = mock_anthropic_returning("Hello!")
    engine = QueryEngine(
        session_id="test",
        api_client=mock_client,
    )
    events = [e async for e in engine.submit_message_stream("hi")]
    types = [e.type for e in events]
    assert "turn_start" in types
    assert "assistant_text" in types
    assert "turn_end" in types


@pytest.mark.asyncio
async def test_engine_tool_call():
    mock_client = mock_anthropic_returning_tool("read_file", {"path": "/tmp/x"})
    engine = QueryEngine(
        session_id="test",
        api_client=mock_client,
        permission_mode=PermissionMode.FULL_AUTO,
    )
    events = [e async for e in engine.submit_message_stream("read /tmp/x")]
    tool_starts = [e for e in events if e.type == "tool_call_start"]
    assert len(tool_starts) == 1
    assert tool_starts[0].tool_name == "read_file"
```

Integration test with mock client.

---

## 11. Related

- [introduction-to-blueprint](./introduction-to-blueprint.md) -- overview
- [tool-base-class](./tool-base-class.md)
- [message-store-impl](./message-store-impl.md)
- [anthropic-runtime](./anthropic-runtime.md)
- [streaming-events](./streaming-events.md)
- [compaction-impl](./compaction-impl.md)
- [extension-roadmap](./extension-roadmap.md)
