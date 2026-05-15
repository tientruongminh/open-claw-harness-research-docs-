# OpenClaw -- Agent Binding to Channels

> **TL;DR**
>
> Agent binding = config "agent X reachable via channel Y peer Z". Vidu: `customer-bot` qua Telegram bot `@support`. 1 agent co the binding many channel (multi-channel). 1 channel co the binding to many agent (different peer). Binding lifecycle: install plugin -> declare in config -> gateway route message. Binding la **routing rule**, khong la "agent moi" -- agent doc lap voi channel.

---

## 1. Cau truc

```yaml
agents:
    - id: customer-bot
      bindings:
        - channel: telegram
          peer: "@customer-support-bot"
        - channel: slack
          peer: "workspace-xyz/channel-support"
        - channel: web
          peer: "widget-customer-site-com"
        - channel: cli
          # no peer needed for CLI
```

Agent customer-bot reachable qua 4 channel.

---

## 2. Channels

Built-in channels:
- `cli` -- terminal
- `web` -- HTTP/WebSocket widget
- `slack` -- Slack workspace
- `telegram` -- Telegram bot
- `discord` -- Discord bot
- `email` -- IMAP/SMTP

Each channel = plugin. Adds:
- Inbound handler (receive message)
- Outbound handler (send message)
- Format conversion (Markdown -> Telegram, etc.)

---

## 3. Peer

Peer = specific endpoint in channel:

- Telegram: bot username `@xyz_bot`
- Slack: workspace + channel ID
- Discord: server ID + channel ID
- Email: address `support@example.com`
- Web: widget URL or session ID

Each binding has 1 peer.

---

## 4. Inbound flow

```
1. Message arrives at channel (Telegram, Slack, ...)
2. Channel plugin parse -> standard MessageEnvelope
3. Gateway look up binding -> match agent
4. Gateway start session (or resume existing) for agent
5. Loop process message
6. Loop emit assistant response stream
7. Channel plugin send back via channel API
```

---

## 5. Session per binding?

Question: Does each binding have own session, or 1 session per agent?

Answer: **Session per binding-peer-user triplet**.

Vi du:
- Alice in Telegram -> session A
- Alice in Slack -> session B (separate)
- Bob in Telegram -> session C

Same agent, different sessions. Why? Different conversation contexts.

---

## 6. Multi-channel coalesce (optional)

For VIP users, link channels:

```yaml
agent:
    bindings:
        - channel: telegram
        - channel: slack
    crossChannelMemory: true     # share MEMORY across channels for same user
```

Memory shared, conversation history separate.

---

## 7. Binding pluralism

1 channel can bind multiple agents (with different peer):

```yaml
agents:
    - id: customer-bot
      bindings:
        - channel: telegram
          peer: "@customer-bot"

    - id: dev-bot
      bindings:
        - channel: telegram
          peer: "@dev-bot"
```

Same channel (Telegram), 2 different bots -> 2 different agents.

---

## 8. Disable / enable

```yaml
- channel: slack
  peer: "..."
  enabled: false      # temporarily off
```

Gateway skip routing. Useful for maintenance, A/B test.

---

## 9. Channel capability detection

Channel exposes:

```typescript
channel.capabilities() = {
    supportsImages: true,
    supportsFiles: true,
    supportsButtons: true,
    maxMessageLength: 4000,
    formats: ["markdown", "plain"],
}
```

Agent prompt include channel hint:

```
You are on Telegram. Max message 4000 char. Use plain text or Markdown.
```

OC volatile suffix carries channel context.

---

## 10. Test binding

```typescript
test("customer-bot reachable via Telegram", async () => {
    const envelope = new MessageEnvelope({ channel: "telegram", peer: "@customer-bot", text: "hi" });
    await gateway.routeInbound(envelope);
    expect(gateway.activeAgent.id).toBe("customer-bot");
});
```

Mock channel, fake message, assert routing.

---

## 11. So sanh OH

OH primary CLI / API direct:

```python
engine = QueryEngine(...)
async for event in engine.submit_message(user_input):
    print(event)
```

No formal binding. 1 channel (CLI), 1 agent.

For server, wrap in HTTP handler:

```python
@app.post("/chat")
async def chat(msg: str):
    async for event in engine.submit_message(msg):
        yield event
```

Manual. No multi-channel built-in.

---

## 12. Pattern phai theo

### PATTERN -- Binding as routing rule

Don't conflate with agent identity.

### PATTERN -- Per-binding session

Different conversation context per channel.

### PATTERN -- Channel hint in prompt

Agent know what UI it's on.

---

## 13. Anti-pattern

> WARNING -- Hard-code channel in agent prompt:
>
> `"You're a Telegram bot..."` in static prompt. Agent on web/slack confused. Dynamic suffix.

> WARNING -- Single session multi-channel:
>
> User talk in 2 channels simultaneously -> conflict. Per binding session.

> WARNING -- Forget enable/disable:
>
> Old plugin keep routing dead messages.

---

## 14. Related

- [concept-multi-agent](./concept-multi-agent.md)
- [openclaw-agent-identity](./openclaw-agent-identity.md)
- [openclaw-session-lifecycle](./openclaw-session-lifecycle.md)
- [chapter 9 gateway-routing](../09-gateway-channels/gateway-tool-routing.md)
- [chapter 9 channel-plugins](../09-gateway-channels/channel-plugins.md)

---

## Source pins

- `oc/docs/concepts/agent.md` -- bindings field
- `oc/docs/concepts/multi-agent.md`
- `oc/docs/concepts/channels.md`
