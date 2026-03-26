# Channel 系统深入

本文说明 OpenClaw 中 **Channel（消息频道）** 的职责、通用流程，以及以 Telegram、Discord 为例的代码结构，便于阅读和调试。

## Channel 的职责

每个 Channel 负责：

1. **接入**：连接该平台（如 Telegram Bot API、Discord Gateway、WhatsApp Baileys）。
2. **入站**：把平台消息转成内部 **MsgContext**，再交给统一派发 **dispatchInboundMessage**。
3. **出站**：把 Agent/系统要回复的内容，通过该平台 API 发回对应用户或群/thread。
4. **配对与鉴权**：DM 策略（如 pairing）、allowlist、token 等，按 Channel 文档配置。

Gateway 在启动时加载已启用的 Channel；Channel 运行在 Gateway 进程内，不单独起进程。

## 通用流程（入站 → 回复）

```mermaid
flowchart LR
    subgraph Platform [平台 API]
        API[Telegram/Discord/... API]
    end
    subgraph Channel [Channel 代码]
        Recv[接收消息]
        Ctx[构造 MsgContext]
        Dispatch[dispatchInboundMessage]
        Send[发送回复]
    end
    subgraph Core [核心]
        Router[路由/会话]
        Agent[Agent]
    end
    API --> Recv
    Recv --> Ctx
    Ctx --> Dispatch
    Dispatch --> Router
    Router --> Agent
    Agent --> Send
    Send --> API
```

- **入站**：Recv → Ctx → Dispatch（`src/auto-reply/dispatch.ts` 的 `dispatchInboundMessage`）。
- **出站**：Agent 通过传入的 **dispatcher** 把最终回复交给 Channel 的 Send 实现，由 Channel 调平台 API 发送。

## Telegram（`extensions/telegram/src/`）

- **根目录**：`extensions/telegram/`（随包 bundled 插件，不是可选第三方包）。
- **Bot 与更新**：`bot.ts`、`bot-handlers.ts`、`bot-updates.ts` 等负责创建 grammY bot、拉取/处理 updates（长轮询或 webhook）。
- **消息上下文**：`bot-message-context.ts` 及同目录 `bot-message-context.*.ts` 把 Telegram 的 message 转成内部 session、sessionKey、channel 等，供路由和 Agent 使用。
- **派发**：在 bot handler 里组好 context 后调用 **dispatchInboundMessage**（或带 typing 的 `dispatchInboundMessageWithBufferedDispatcher`），入口在 `bot-message-dispatch.ts` 等。
- **发送**：`send.ts`、`draft-stream.ts`、`lane-delivery.ts` 等负责把回复发回 Telegram（发消息、编辑、回复某条等）。
- **配置与策略**：`dmPolicy`、`groups.*.requireMention` 等见 `docs/channels/telegram.md`；配对用 `openclaw pairing list/approve telegram`。

官方文档：[Telegram](https://docs.openclaw.ai/channels/telegram)。

## Discord（`extensions/discord/src/`）

- **根目录**：`extensions/discord/`。
- **连接与事件**：`monitor.ts`、`monitor.gateway.ts` 连接 Discord Gateway，接收 MESSAGE_CREATE 等事件。
- **消息处理**：`monitor/message-handler.process.ts` 等把 Discord 消息转成内部 context，调用 **dispatchInboundMessage**。
- **发送**：`send.ts`、`send.messages.ts`、`send.guild.ts`、`send.outbound.ts` 等负责发到 DM、频道、thread，以及 components、reactions 等。
- **账号与权限**：`accounts.ts`、`resolve-allowlist-common.ts`、`send.permissions.ts` 等处理多账号、allowlist、权限。

官方文档：[Discord](https://docs.openclaw.ai/channels/discord)。

## 其他随包 Channel 与第三方扩展

- **Slack**：`extensions/slack/src/`，入口与派发在 `monitor/message-handler/dispatch.ts`。
- **WhatsApp**：`extensions/whatsapp/src/`（Baileys、`auto-reply/monitor` 等）；配对多为 QR。
- **Signal、iMessage**：`extensions/signal/`、`extensions/imessage/`。
- **仅第三方或额外频道**：如 `extensions/matrix`、`extensions/msteams` 等，同样通过 plugin 机制加载，模式仍是「入站 → dispatchInboundMessage → 出站」。

## 路由与 Session 键

Channel 在构造 MsgContext 时会带上：

- **channel**：如 `telegram`、`discord`。
- **accountId**：多账号时的账号标识。
- **peer**：用户/群/thread 等（依平台而定）。
- **sessionKey**：由路由层（`src/routing/session-key.ts`、`resolve-route.ts`）解析或生成，唯一标识会话，用于历史、记忆和并发。

路由决定这条消息交给哪个 **agentId**、哪个 **session**；详见 [04-message-flow.md](04-message-flow.md)。

## 学习与调试建议

1. **读一条真实消息路径**：在 Telegram 或 Discord 发一条，在 `dispatchInboundMessage` 或对应 Channel 的 handler 里打断点，看 `ctx` 和 `sessionKey` 如何生成。
2. **读发送路径**：在 Channel 的 send 实现（如 `extensions/telegram/src/send.ts`、`extensions/discord/src/send.messages.ts`）打断点，看回复如何从 dispatcher 写到平台 API。
3. **对照文档**：各 Channel 的配置、DM 策略、配对方式见 `docs/channels/` 下对应文档。

## 延伸阅读

- [02-what-is-openclaw.md](02-what-is-openclaw.md) — 术语表里的 Channel、Pairing、Router。
- [04-message-flow.md](04-message-flow.md) — 消息完整生命周期与 `dispatchInboundMessage`。
- [Channels 总览](https://docs.openclaw.ai/channels/index)、[Channel 故障排查](https://docs.openclaw.ai/channels/troubleshooting)。
