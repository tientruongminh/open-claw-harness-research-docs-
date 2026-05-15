# OpenClaw -- 3-Layer Prompt Assembly

> **TL;DR**
>
> OC tach prompt build thanh 3 layer rieng: (1) **`buildAgentSystemPrompt`** -- pure renderer; (2) **`resolveAgentSystemPromptConfig`** -- gather config knobs; (3) **Runtime adapters** -- gather live facts (tools, sandbox, channel). Pattern nay tach **render** (deterministic, testable) khoi **resolve** (config-bound) khoi **gather** (runtime side-effect). Day la kien truc giup snapshot test work va plugin contribute mot cach co kiem soat.

---

## 1. 3 layer

`oc/docs/concepts/system-prompt.md:14-22`:

```
+----------------------------------+
| Layer 3: Runtime adapters        |
| (embedded, CLI, command-preview) |
| Gather tools, sandbox, channel,  |
| context files, provider prompts  |
+----------------------------------+
              |
              | passes inputs to
              v
+----------------------------------+
| Layer 2: resolveAgentSystemPrompt|
| Config                           |
| Resolve config-backed knobs:     |
| owner display, TTS hints, model  |
| aliases, citation mode, delegate |
| mode for specific agent          |
+----------------------------------+
              |
              | passes inputs to
              v
+----------------------------------+
| Layer 1: buildAgentSystemPrompt  |
| Pure renderer                    |
| - Input: explicit params         |
| - No config read                 |
| - No I/O                         |
| - Output: prompt string          |
+----------------------------------+
```

---

## 2. Layer 1: Pure renderer

```typescript
function buildAgentSystemPrompt(input: PromptInput): string {
    // input has everything needed
    // no global config access
    // no fs I/O
    return assembleFromTemplates(input);
}
```

**Pure**: same input -> same output. Test:

```typescript
test("prompt structure for telegram direct", () => {
    const result = buildAgentSystemPrompt(fixtureInput);
    expect(result).toMatchSnapshot();
});
```

Snapshot diff = drift detect.

---

## 3. Layer 2: Resolve config

```typescript
function resolveAgentSystemPromptConfig(agentId: string): ResolvedConfig {
    const cfg = readGlobalConfig();
    const agent = cfg.agents[agentId];
    return {
        ownerDisplay: agent.ownerDisplay || cfg.ownerDisplay,
        ttsHints: agent.ttsHints,
        modelAliases: agent.modelAliases,
        memoryCitationMode: agent.memoryCitationMode || "inline",
        subAgentDelegationMode: agent.subAgentDelegationMode || "explicit",
        // ... 10+ knobs
    };
}
```

Map config -> normalized form. Bridges OC config (YAML) and renderer (typed input).

---

## 4. Layer 3: Runtime adapters

Different entry points (embedded SDK, CLI, command-preview, compaction) all gather facts:

```typescript
class EmbeddedRuntimeAdapter {
    async buildPrompt(sessionContext): Promise<string> {
        const cfg = resolveAgentSystemPromptConfig(sessionContext.agentId);
        const facts = await this.gatherFacts(sessionContext);
        // facts: tools, sandbox state, channel caps, context files, provider prompts

        return buildAgentSystemPrompt({
            ...cfg,
            ...facts,
            workspace: sessionContext.workspace,
        });
    }

    async gatherFacts(ctx) {
        return {
            tools: await this.toolList(),
            sandboxState: await this.sandboxState(),
            channelCaps: ctx.channel.capabilities,
            contextFiles: await this.bootstrapFiles(ctx),
            providerContribution: await this.askProvider(),
        };
    }
}
```

Different adapter for different scenario. Compaction adapter gathers different facts (no channel info, focus on summary).

---

## 5. Why 3 layers?

| Goal | Layer |
|------|-------|
| Test prompt output deterministically | 1 (pure) |
| Per-agent customization | 2 (config) |
| Per-channel / per-session live data | 3 (runtime) |

Tach -> change one without breaking others.

---

## 6. Provider contribute

`oc/docs/concepts/system-prompt.md:24-31`:

> "Provider plugins can contribute cache-aware prompt guidance without replacing the full OpenClaw-owned prompt. The provider runtime can:
> - replace a small set of named core sections (`interaction_style`, `tool_call_style`, `execution_bias`)
> - inject a **stable prefix** above the prompt cache boundary
> - inject a **dynamic suffix** below the prompt cache boundary"

Provider plugin (Anthropic, OpenAI, etc.) co the chen prompt **vao slot** -- khong override entire prompt.

Pattern: Provider runtime returns:

```typescript
return {
    interactionStyleOverride: "...",  // replace named section
    stablePrefix: "...",              // before cache boundary
    dynamicSuffix: "...",             // after cache boundary
};
```

Runtime adapter pass to Layer 1 via input.

---

## 7. Test pattern

```typescript
import fixture from "./fixtures/codex-runtime-happy-path.json";

test("codex runtime prompt unchanged", () => {
    const prompt = buildAgentSystemPrompt(fixture);
    expect(prompt).toMatchInlineSnapshot(/* ... */);
});

// Update: pnpm prompt:snapshots:gen
// Check: pnpm prompt:snapshots:check
```

Multiple fixtures cover different scenarios: Telegram direct, Discord group, heartbeat enabled, etc.

---

## 8. So sanh OH

OH layer compose:

```python
build_system_prompt(custom_prompt, env, cwd) -> string
```

1 function. Gathers env inside (impure, but trivial).

OC complex setup -> handle production scenarios (multi-channel, plugin, snapshot). OH simple -> 1 user, 1 channel.

---

## 9. Pattern phai theo

### PATTERN -- Pure renderer

Test it.

### PATTERN -- Config resolve separately

Allow per-agent / per-deployment customization.

### PATTERN -- Runtime adapter per context

CLI vs server vs compaction handle different inputs.

### PATTERN -- Snapshot tests with fixture

Multiple fixtures = coverage.

---

## 10. Anti-pattern

> WARNING -- Render call config:
>
> ```typescript
> function build(input) {
>     const cfg = readConfig();  // ANTI
>     ...
> }
> ```
>
> Mat purity. Test phai mock config.

> WARNING -- Runtime gather inside render:
>
> ```typescript
> function build() {
>     const tools = listTools();  // I/O
> }
> ```
>
> Same problem.

> WARNING -- Plugin replace entire prompt:
>
> Lose OC intent. Always slot-based contribution.

---

## 11. Related

- [concept-system-prompt](./concept-system-prompt.md)
- [openclaw-stable-volatile-boundary](./openclaw-stable-volatile-boundary.md)
- [openclaw-prompt-modes](./openclaw-prompt-modes.md)
- [openclaw-snapshot-tests](./openclaw-snapshot-tests.md)

---

## Source pins

- `oc/docs/concepts/system-prompt.md:14-22` -- 3 layer
- `oc/docs/concepts/system-prompt.md:24-31` -- provider contribute
