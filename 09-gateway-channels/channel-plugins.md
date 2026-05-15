# Channel Plugins (OC)

> **TL;DR**
>
> Channel plugin = adapter giua external protocol (Telegram, Slack, Discord, Email, Web) va gateway's internal MessageEnvelope format. Plugin has inbound handler (receive from channel, convert, send to gateway) + outbound handler (receive from gateway, convert, send to channel). Provides capabilities flag (supports image, max len, format). Built-in plugins for common channels; custom plugins for proprietary.

---

## 1. Plugin interface

```typescript
interface ChannelPlugin {
    id: string;
    init(api: PluginApi): Promise<void>;

    inbound: AsyncIterable<MessageEnvelope>;   // generator of incoming

    sendOutbound(envelope: MessageEnvelope): Promise<void>;

    capabilities(): ChannelCapabilities;
}

interface MessageEnvelope {
    channel: string;
    peer: string;
    userId: string;
    text: string;
    attachments?: Attachment[];
    metadata?: object;
}
```

---

## 2. Inbound flow (Telegram example)

```typescript
class TelegramPlugin {
    async *inbound() {
        const bot = new TelegramBot(this.config.token);
        for await (const update of bot.poll()) {
            if (update.message) {
                yield {
                    channel: "telegram",
                    peer: this.config.botName,
                    userId: update.message.from.id.toString(),
                    text: update.message.text,
                    metadata: { chatId: update.message.chat.id },
                };
            }
        }
    }
}
```

Plugin poll Telegram, yield envelopes. Gateway consume.

---

## 3. Outbound flow

```typescript
async sendOutbound(envelope: MessageEnvelope) {
    const chatId = envelope.metadata.chatId;
    await this.bot.sendMessage(chatId, envelope.text, {
        parse_mode: "MarkdownV2",
    });
}
```

Gateway emit assistant response -> plugin send via channel SDK.

---

## 4. Capabilities

```typescript
capabilities() {
    return {
        supportsImages: true,
        supportsFiles: true,
        supportsButtons: true,         // inline keyboard
        supportsReactions: true,       // emoji reactions
        maxMessageLength: 4096,
        formats: ["plain", "markdown_v2"],
        groupChatSupport: true,
        voiceSupport: false,
    };
}
```

Gateway pass to agent prompt:

```
You are on Telegram. Max 4096 char. Use MarkdownV2 format.
```

Agent behave appropriately.

---

## 5. Stream handling

Outbound stream events (text_delta, tool_use_complete, ...). Plugin batch:

```typescript
async sendStream(envelope, stream) {
    let buffer = "";
    let messageId = null;

    for await (const event of stream) {
        if (event.type === "text_delta") {
            buffer += event.text;
            if (buffer.length >= 50 || hasSentencePunct(buffer)) {
                if (!messageId) {
                    const msg = await this.bot.sendMessage(envelope.peer, buffer);
                    messageId = msg.message_id;
                } else {
                    await this.bot.editMessage(messageId, buffer);
                }
            }
        } else if (event.type === "tool_use_complete") {
            await this.bot.sendMessage(envelope.peer, `[Using ${event.tool.name}...]`);
        }
    }
    // final
    await this.bot.editMessage(messageId, buffer);
}
```

Channel-specific stream pattern.

---

## 6. Format conversion

Markdown -> Telegram MarkdownV2:

```typescript
function escapeMarkdownV2(text: string): string {
    return text.replace(/([_*\[\]()~`>#\+\-=|{}.!])/g, "\\$1");
}
```

Each channel quirky.

---

## 7. Multi-language support

```typescript
capabilities() {
    return {
        ...
        userLocale: this.detectLocale(update),
    };
}
```

Channel detect user language. Gateway pass to agent.

---

## 8. Webhook vs Polling

Telegram supports both:

- **Polling**: simple, no infra (bot makes requests)
- **Webhook**: HTTP endpoint, push from Telegram, faster, requires HTTPS endpoint

Plugin config picks.

---

## 9. Authentication

Plugin verify message authenticity:

- Telegram: bot token validation
- Slack: signing secret verify
- Web: JWT in cookie

Gateway never trust unsigned. Plugin checks.

---

## 10. Rate limit + retry

Channel APIs have rate limits:

- Telegram: ~30 msg/sec per bot
- Slack: tier-based

Plugin tracks, retries with backoff.

---

## 11. Custom channel plugin

```typescript
// my-custom-channel/index.ts
export const plugin: ChannelPlugin = {
    id: "my-custom",
    async init(api) {
        // ...
    },
    async *inbound() {
        // ...
    },
    async sendOutbound(env) {
        // ...
    },
    capabilities() { ... }
};
```

Install:

```bash
openclaw plugin install ./my-custom-channel
```

Gateway load. Available for binding.

---

## 12. Test channel plugin

```typescript
test("TelegramPlugin converts message", async () => {
    const plugin = new TelegramPlugin(mockConfig);
    const env = await plugin.parseUpdate(mockTelegramUpdate);
    expect(env.text).toBe("Hello");
    expect(env.channel).toBe("telegram");
});
```

Mock external API. Test conversion logic.

---

## 13. So sanh OH

OH no channel plugin. App / framework wraps:

```python
@app.post("/webhook/telegram")
async def telegram_webhook(update):
    response = await engine.submit_message(update.text)
    await bot.send_message(update.chat_id, response)
```

DIY. Less standardized.

---

## 14. Pattern phai theo

### PATTERN -- Channel = adapter

Convert protocol <-> envelope. Don't business logic.

### PATTERN -- Capabilities truthful

Don't claim feature unsupported.

### PATTERN -- Stream-aware

Batch text_delta. Smooth UX.

### PATTERN -- Auth verify inbound

Don't trust raw.

---

## 15. Anti-pattern

> WARNING -- Plugin do business logic:
>
> Plugin format check, validate auth, that's OK. Plugin run RAG, call DB, no.

> WARNING -- Hard-code channel quirk in agent:
>
> Agent agnostic. Plugin adapt.

> WARNING -- Block on send:
>
> Slow channel API -> block gateway. Async + queue.

---

## 16. Related

- [concept-gateway](./concept-gateway.md)
- [gateway-architecture](./gateway-architecture.md)
- [plugin-lifecycle](./plugin-lifecycle.md)
- [chapter 8 openclaw-agent-binding](../08-multi-agent-sessions/openclaw-agent-binding.md)

---

## Source pins

- `oc/docs/concepts/channels.md`
- `oc/docs/plugins/channel-plugin-sdk.md`
