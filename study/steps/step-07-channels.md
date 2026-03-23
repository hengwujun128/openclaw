# Step 07：按需深入 Channel（从平台消息到 dispatchInboundMessage）

## 目标

- 你能回答：**某个 Channel（比如 Telegram/Discord）收到平台消息后，如何转成 OpenClaw 的内部消息上下文并派发？**
- 你能找到：该 Channel 的“入站 handler”在哪里、它如何调用 `dispatchInboundMessage`。

## 预计时间

- 60–240 分钟（取决于你选哪个 Channel、是否已有 token）

## 推荐选择（从最容易开始）

1. Telegram（Bot API 简单、资料多）\n2. Discord（事件多但也很常见）\n3. Slack（涉及 workspace 授权）\n

## 动手路径（通用）

1. 按 `openclaw onboard` 或对应 docs 配好该 Channel\n2) 启动 Gateway（建议 dev）：\n

```bash
pnpm gateway:dev
```

3. 从平台发一条测试消息（例如发给你的 bot）\n4) 在代码里追踪入站：\n

- 先命中 `src/auto-reply/dispatch.ts` 的 `dispatchInboundMessage`\n- 再回溯调用栈，找到是哪一个 Channel 的 handler 调用它\n

## 断点建议

必下：\n

1. `src/auto-reply/dispatch.ts`：`dispatchInboundMessage`\n
   可选（你选的 Channel 相关）：\n

- Telegram：`src/telegram/**` 内的 message handler（看它如何组 ctx）\n- Discord：`src/discord/**` 内的 message handler\n- Slack：`src/slack/**` 内的 message handler\n

## 你应该最终回答的 3 个问题（80/20）

1. 这个 Channel 的“platform event”长什么样？（消息、用户、thread/channel id）\n2. OpenClaw 内部 ctx 里有哪些关键字段？（account、peer、thread、text）\n3. 这条消息最终会落到哪个 `agentId/sessionKey`？（看 routing）\n

## 延伸阅读

- Channel 深入说明：`study/06-channel-deep-dive.md`\n- 消息全链路：`study/04-message-flow.md`\n
