# ADR-006 -- Reactive vs Proactive Compaction

## Status

Mixed. OC uses proactive primarily. OH uses reactive. Blueprint recommends both.

## Context

Conversation history grows past LLM context window. Compaction = summarize older messages.

Triggers:

- **Reactive**: catch "prompt too long" error, then compact, retry
- **Proactive**: estimate tokens before send, compact if over threshold
- **Hybrid**: proactive at 70%, reactive as fallback

Trade-offs:

- Reactive: simple, no token estimation needed, but waits for error (latency)
- Proactive: smoother UX, no failed call, but requires accurate estimator
- Hybrid: best of both, more code

## Decision

**Default: Hybrid. Proactive at 70% threshold + reactive on error.**

OC enforces proactive primarily (token estimate cheap with cached context counts).

OH enforces reactive primarily (simple, no estimator needed for haiku/sonnet).

Implementation has both code paths.

## Consequences

### Positive

- Proactive avoids failed API call
- Reactive catches surprises (long single tool result)
- User experience smoother

### Negative

- More code paths to test
- Token estimator can drift from real

### Performance

- Proactive: estimator runs every turn (cheap ~1ms)
- Reactive: failed call + retry (latency penalty ~5s)

Hybrid keeps both costs low.

## When proactive alone

- Cheap, predictable usage
- Token estimator accurate
- High latency tolerance for compaction step

## When reactive alone

- Simple harness, low budget
- Tool results highly variable size (hard to estimate)
- LLM API errors rare due to other limits

## Compaction strategy unchanged

Both reactive + proactive use same summarizer + pair-safe boundary. Only trigger differs.

## Source pins

- `oc/src/compaction/proactive.ts`
- `oh/src/QueryEngine.py:_is_prompt_too_long_error`
- See [chapter 5 openclaw-auto-compaction-triggers](../05-context-memory/openclaw-auto-compaction-triggers.md)
- See [chapter 5 openharness-auto-compaction](../05-context-memory/openharness-auto-compaction.md)
