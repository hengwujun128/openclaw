# 消息完整生命周期：从 Channel 到 Agent 再回 Channel

本文用流程图 + 代码路径说明「用户在某 Channel 发一条消息 → 收到 AI 回复」的完整链路。

## 时序图（高层）

```mermaid
sequenceDiagram
    participant User as 用户 (WhatsApp)
    participant Channel as Channel 适配器
    participant Router as Gateway Router
    participant Auth as Auth 验证
    participant Agent as Pi Agent
    participant LLM as AI 模型 (OpenAI)

    User->>Channel: 发送消息 "帮我查天气"
    Channel->>Router: inbound message event
    Router->>Auth: 验证用户是否已配对或授权
    Auth-->>Router: 通过
    Router->>Agent: 派发给绑定的 Agent
    Agent->>LLM: 构造 prompt 与 tools
    LLM-->>Agent: AI 回复与 tool_calls
    Agent->>Agent: 执行 tool (如搜索天气)
    Agent->>LLM: 返回 tool 结果
    LLM-->>Agent: 最终回复文本
    Agent->>Router: 回复消息
    Router->>Channel: 出站发送
    Channel->>User: 收到回复
```

## 代码路径追踪

### 1. Channel 收到平台消息

各 Channel 在各自进程内（Gateway 内）监听平台 API（如 Telegram Bot API、Discord API、WhatsApp 等），收到消息后：

- 解析发送者、会话、thread 等，构造内部 **MsgContext**（或等价结构）。
- 调用 **dispatchInboundMessage**，把「入站消息」交给统一派发层。

**典型入口：**

- Discord：`extensions/discord/src/monitor/message-handler.process.ts` 等，在收到 Discord 消息后组好 context，调用 `dispatchInboundMessage`。
- Slack：`extensions/slack/src/monitor/message-handler/dispatch.ts` 中调用 `dispatchInboundMessage`。
- 其他 Channel：在各自 monitor/handler 里组 context 后同样调用 `dispatchInboundMessage`。

### 2. 统一入站派发：dispatchInboundMessage

**文件：** `src/auto-reply/dispatch.ts`

- `dispatchInboundMessage({ ctx, cfg, dispatcher })` 接收：
  - `ctx`：消息上下文（Channel、会话、用户、正文等）。
  - `cfg`：配置。
  - `dispatcher`：用于把最终回复发回 Channel 的「回复分发器」。
- 内部先 `finalizeInboundContext(ctx)`，再调用 `dispatchReplyFromConfig`，进入「按配置取回复」的流程。

### 3. 按配置派发回复：dispatchReplyFromConfig

**文件：** `src/auto-reply/reply/dispatch-from-config.ts`

- 根据 `ctx`、`cfg` 解析出用哪个 Agent、会话键等，再调用 **getReplyFromConfig**（即实际执行「要回复」的逻辑）。
- 这里会做路由与 session 解析（依赖 `src/routing/` 的解析结果），决定把请求交给哪个 Agent 实例/会话。

### 4. 获取回复（执行 Agent）：getReplyFromConfig

**文件：** `src/auto-reply/reply/get-reply.ts`、`dispatch-from-config.ts` 等与 reply 相关的模块

- 这里真正发起 **Agent 调用**：构造 prompt、调用 Pi/LLM、执行 tools、流式或非流式拿到回复。
- Agent 侧核心在 `src/agents/`，例如嵌入式 Pi 在 `src/agents/pi-embedded-runner/`。
- 若通过 Gateway 的 WebSocket 由客户端发起的 `agent` 请求，则入口在 **Gateway 的 agent 方法**：`src/gateway/server-methods/agent.ts`，内部会调用 `dispatchAgentRunFromGateway`，最终也是跑同一套 Pi/Agent 逻辑。

### 5. 路由与会话解析

**文件：** `src/routing/resolve-route.ts`，`src/routing/session-key.ts`

- **resolveAgentRoute**：根据 channel、accountId、peer（用户/群/thread）等解析出 `agentId`、`sessionKey`、`accountId`。
- **sessionKey**：唯一标识一次会话（如某 Channel 的某 thread 某用户），用于历史、记忆、并发控制。

路由结果决定「这条消息交给哪个 Agent、哪个 session」。

### 6. Agent 执行与 LLM/Tools

**目录：** `src/agents/`

- **Pi 嵌入式运行**：`src/agents/pi-embedded-runner/`（如 `run.ts`、`attempt.ts`）负责 session 创建、调用 Pi 的 `createAgentSession()`、跑对话循环。
- 调用 LLM：通过 Pi 的 Model/Provider 抽象（对接 `src/providers/` 或 Pi 内置的 provider）。
- Tools：Pi 执行 tool_calls，部分 tool 会再调回 Gateway（如发消息、读配置），由 Gateway 或 Channel 侧完成实际副作用。

### 7. 回复写回 Channel

- 在 **dispatchInboundMessage** 调用链里传入的 **dispatcher** 负责「把最终回复发到哪里」。
- dispatcher 由各 Channel 在调用 `dispatchInboundMessage` 前创建，实现「把回复发回当前 Channel 的该会话」的逻辑（例如 Discord 发回原 channel/thread，Slack 发回原 channel/thread_ts）。
- 出站时可能再次经过 **resolveRoute** 或等价逻辑，确定目标 channel/account/thread，然后由对应 Channel 的「发消息」接口发出。

## 小结表

| 阶段           | 说明                       | 主要代码位置                                            |
| -------------- | -------------------------- | ------------------------------------------------------- |
| Channel 收消息 | 平台 API → 内部 MsgContext | 各 `extensions/<channel>/src/**` 的 monitor/handler     |
| 入站派发       | 统一入口                   | `src/auto-reply/dispatch.ts` → `dispatchInboundMessage` |
| 按配置派发     | 选 Agent、session          | `src/auto-reply/reply/dispatch-from-config.ts`          |
| 路由/会话      | agentId、sessionKey        | `src/routing/resolve-route.ts`，`session-key.ts`        |
| Agent 执行     | Pi + LLM + tools           | `src/agents/`（如 `pi-embedded-runner/`）               |
| 回复发出       | dispatcher 写回 Channel    | 各 Channel 的 send/reply 实现                           |

## 延伸阅读

- 架构总览：[03-core-architecture.md](03-core-architecture.md)
- Channel 实现细节：[06-channel-deep-dive.md](06-channel-deep-dive.md)
- Agent/Pi 细节：[07-agent-deep-dive.md](07-agent-deep-dive.md)
