# ADR-014 -- Channel as Plugin

## Status

Accepted (OC). DIY in OH.

## Context

Multiple channels (Telegram, Slack, Web, Email, SMS) need integration. Each has:

- Different inbound format
- Different outbound format / limits
- Different auth (bot token, signing secret, JWT)
- Different capabilities (buttons, files, voice)

Options:

A. Channel-specific code in main app (coupling)
B. Channels in separate microservices (overkill for small)
C. Channels as plugins to gateway

## Decision

**Each channel = plugin implementing common interface. Gateway loads plugins, routes inbound + outbound.**

```typescript
interface ChannelPlugin {
    id: string;
    inbound: AsyncIterable<MessageEnvelope>;
    sendOutbound(env: MessageEnvelope): Promise<void>;
    capabilities(): ChannelCapabilities;
}
```

Gateway agnostic: just routes envelopes.

## Consequences

### Positive

- Add new channel = new plugin, no gateway change
- Test channel in isolation
- Optional channels (don't load if unused)
- Capabilities feed back to agent (max length, format)

### Negative

- Plugin SDK overhead
- IPC between plugin process + gateway (~5ms)
- Plugin must marshal channel quirks

### Capability advertising

```typescript
capabilities() {
    return {
        maxMessageLength: 4096,
        supportsImages: true,
        supportsButtons: true,
        formats: ["markdown_v2"],
    };
}
```

Gateway pass to agent prompt:
"You are on Telegram. Max 4096 char. Use MarkdownV2 escape."

Agent adapt response.

## Stream handling

Outbound stream events -> plugin batch:

```typescript
async sendStream(env, stream) {
    let buffer = "";
    for await (const event of stream) {
        if (event.type === "text_delta") {
            buffer += event.text;
            if (buffer.length >= 50) {
                await this.bot.editMessage(env.peer, buffer);
            }
        }
    }
}
```

Each channel implements stream batching policy.

## Alternatives considered

- **Channels in main app**: coupling, hard to add. Rejected for prod.
- **Channels as microservices**: overkill. Rejected.

## OH approach

OH doesn't have plugin SDK. Channels are wrapped in DIY app code:

```python
@app.post("/webhook/telegram")
async def webhook(update):
    engine = get_engine(...)
    await stream_to_telegram(engine.submit_message_stream(update.text), update.chat_id)
```

Works for 1-2 channels. Multiple = OC pattern better.

## Source pins

- `oc/src/channels/plugin.ts`
- See [chapter 9 channel-plugins](../09-gateway-channels/channel-plugins.md)
