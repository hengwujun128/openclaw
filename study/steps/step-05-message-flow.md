# Step 05：消息完整链路（入站 → 路由 → Agent → 出站）

## 目标

- 你能回答：**一条消息从哪里进来？在哪里做路由/鉴权？最终怎么发回去？**
- 你能在调试器里命中 3 个关键断点：入站派发、路由解析、拿到回复并回写。

## 预计时间

- 60–180 分钟

## 两种练习方式（推荐从 A 开始）

### 方式 A：不配任何 Channel，用 CLI 模拟“消息→回复”

用 CLI 直接发给 agent：

```bash
pnpm openclaw agent --message "帮我总结一下 OpenClaw 的数据流" --thinking low
```

这能让你先看清“Agent 侧”链路，不会被 Channel 配置拖慢。

### 方式 B：配一个真实 Channel 或 Control UI（更贴近真实消息入站）

- Control UI：`openclaw dashboard`（由 Gateway 提供 UI 入口）
- 或 Telegram/Discord 等：配好 bot/token 后，从平台发一条消息

> 如果你还没跑通 Gateway，请先完成 `step-03-gateway.md`。

## 断点建议（最重要的 3 个）

1. `src/auto-reply/dispatch.ts`：`dispatchInboundMessage`（统一入站派发入口）
2. `src/routing/resolve-route.ts`：路由解析（决定 agentId/sessionKey/account）
3. `src/auto-reply/reply/dispatch-from-config.ts`：按配置派发回复（选 agent/session 并进入拿回复的逻辑）

如果你做了方式 B（真实 Channel），还建议加一个断点：

- 你选择的 Channel 的 message handler（在 `extensions/<channel>/src/**`，它在调用 `dispatchInboundMessage` 之前会组好 ctx）

## 你要搞清楚的“最小链路图”（80/20）

```mermaid
sequenceDiagram
    participant Inbound as Inbound
    participant Router as Router
    participant Agent as Agent
    participant Outbound as Outbound

    Inbound->>Router: dispatchInboundMessage(ctx)
    Router->>Router: resolveRoute(agentId/sessionKey)
    Router->>Agent: dispatchReplyFromConfig(...)
    Agent->>Agent: run Pi loop (LLM + tools)
    Agent-->>Router: reply
    Router-->>Outbound: dispatcher send
```

## 延伸阅读

- 高层时序与更完整代码路径：`study/04-message-flow.md`
- Router/sessionKey 概念：`study/02-what-is-openclaw.md`
- Channel 深入：`study/06-channel-deep-dive.md`
