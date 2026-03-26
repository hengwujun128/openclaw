# 核心架构与模块职责

本文结合代码路径说明 OpenClaw 的核心架构与各模块职责，便于按图索骥读代码。

## 整体架构图

```mermaid
flowchart TB
    subgraph channels [消息频道 Channels]
        WA[WhatsApp]
        TG[Telegram]
        DC[Discord]
        SL[Slack]
        IM[iMessage]
        MORE["...20+ 频道"]
    end

    subgraph gateway [Gateway 网关]
        Router[Router 路由器]
        Pairing[Pairing 配对系统]
        Auth[Auth 权限验证]
    end

    subgraph agent [Agent 智能体]
        Pi[Pi 核心智能体]
        Tools[Tools 工具集]
        Memory[Memory 记忆系统]
    end

    subgraph providers [AI 模型提供商]
        OpenAI[OpenAI]
        Anthropic[Anthropic]
        Gemini[Google Gemini]
        Ollama[Ollama 本地]
    end

    channels -->|消息入站| Router
    Router --> Auth
    Auth --> Pi
    Pi --> Tools
    Pi --> providers
    providers -->|AI 回复| Pi
    Pi -->|出站回复| Router
    Router --> channels
```

## 核心模块与代码路径

| 模块           | 职责                                                       | 主要代码路径                                                                                                                                                                               |
| -------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **CLI 入口**   | 解析参数、调用子命令                                       | `src/entry.ts`，`src/cli/program.ts`                                                                                                                                                       |
| **Gateway**    | 常驻进程、WebSocket 服务、连接所有 Channel、处理客户端请求 | `src/gateway/`                                                                                                                                                                             |
| **Router**     | 入站消息路由、会话解析、出站派发                           | `src/routing/`（如 `resolve-route.ts`，`session-key.ts`）                                                                                                                                  |
| **Channels**   | 各渠道接入与收发消息                                       | 实现主要在 `extensions/<channel>/`（随包 bundled：如 `telegram`、`discord`、`slack`、`whatsapp`、`signal`、`imessage`）；与 `src/channels/` 的注册/加载配合；第三方频道也在 `extensions/*` |
| **Agent / Pi** | 对话循环、调用 LLM、执行 tools、session 管理               | `src/agents/`（如 `pi-embedded-runner/`，`auth.ts`，`call.ts`）                                                                                                                            |
| **Config**     | 配置读写、工作区                                           | `src/config/`                                                                                                                                                                              |
| **Pairing**    | 用户配对（DM 策略）、设备配对（Node 连接）                 | `src/pairing/`，Gateway 内配对逻辑；文档：`docs/gateway/pairing.md`                                                                                                                        |
| **Plugin SDK** | 插件/扩展开发接口                                          | `src/plugin-sdk/`                                                                                                                                                                          |
| **Providers**  | 对接各 LLM 服务（OpenAI、Anthropic 等）                    | `src/providers/`，Agent 侧通过 Pi/Model 使用                                                                                                                                               |

## 客户端与 Gateway 的关系

- **控制面客户端**（Mac 应用、CLI、Web 管理界面）：通过 WebSocket 连到 Gateway（默认 `127.0.0.1:18789`），发 `connect` 握手后发 `health`、`status`、`agent`、`send` 等请求。
- **Node**（Mac/iOS/Android 或 headless）：同样连同一 WebSocket，但带 `role: node`，提供 canvas、camera、screen、location 等能力，需设备配对。
- **Channel**：由 Gateway 进程内直接加载（内置或插件），不通过 WebSocket；它们把「平台消息」转为内部事件交给 Router。

## 数据流简述

1. 用户在某个 Channel（如 Telegram）发消息。
2. 该 Channel 适配器收到后，产生入站事件交给 Gateway 内的 Router。
3. Router 解析出 session/account，经 Auth/Pairing 校验后，派发给对应 Agent。
4. Agent（Pi）调用 LLM 与 tools，生成回复。
5. 回复经 Router 再交给对应 Channel，由 Channel 发回用户。

详细消息生命周期见 [04-message-flow.md](04-message-flow.md)。

## 关键文件速查

| 用途                        | 文件或目录                                                   |
| --------------------------- | ------------------------------------------------------------ |
| CLI 启动入口                | `src/entry.ts`                                               |
| 子命令注册                  | `src/cli/program.ts`                                         |
| Gateway 主逻辑              | `src/gateway/`                                               |
| 路由与 session 解析         | `src/routing/resolve-route.ts`，`src/routing/session-key.ts` |
| Agent 运行入口（嵌入式 Pi） | `src/agents/pi-embedded-runner/`                             |
| 配置                        | `src/config/`                                                |
| 随包 Channel 示例           | `extensions/telegram/src/`，`extensions/discord/src/`        |
| 插件开发                    | `src/plugin-sdk/`                                            |

官方架构说明见 [Gateway Architecture](https://docs.openclaw.ai/gateway/index)（对应仓库 `docs/gateway/`）。
