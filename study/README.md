# OpenClaw 学习目录

本目录是面向初学者的 OpenClaw 入门与自研笔记：包含 Git 同步方式、项目全貌、架构、消息流、上手步骤，以及 Channel/Agent 的深入说明；延后专题放在 `advanced/`。

## 使用方式

- **边学边改**：用 [01-git-workflow.md](01-git-workflow.md) 的 Fork 三角工作流 clone、建 `study` 分支，在本地加注释、做实验，并随时与官方同步、对比差异。
- **按二八定律**：先掌握下面「必读」部分（约 20% 内容），即可理解大部分行为；其余按需或延后阅读。

## 学习路径（80/20）

### 必读（建议顺序）

| 序号 | 文档                                                                     | 内容                                                         |
| ---: | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
|    1 | [01-git-workflow.md](01-git-workflow.md)                                 | Git clone、Fork、upstream 同步、study 分支、对比官方差异     |
|    2 | [02-what-is-openclaw.md](02-what-is-openclaw.md)                         | 项目是什么、核心三角（Gateway/Channel/Agent）、术语表        |
|    3 | [03-core-architecture.md](03-core-architecture.md)                       | 架构图、模块职责、代码路径                                   |
|    4 | [04-message-flow.md](04-message-flow.md)                                 | 消息从 Channel 到 Agent 再回 Channel 的完整流程与代码追踪    |
|    5 | [05-hands-on.md](05-hands-on.md)                                         | 安装、onboard、Gateway、第一条消息（CLI/Control UI/Channel） |
|    6 | [06-channel-deep-dive.md](06-channel-deep-dive.md)                       | Channel 职责、Telegram/Discord 代码结构、入站/出站           |
|    7 | [07-agent-deep-dive.md](07-agent-deep-dive.md)                           | Agent/Pi 是什么、谁在调、Session/workspace、模型与 tools     |
|    8 | [08-local-ollama-dev.md](08-local-ollama-dev.md)                         | 用源码启动 gateway dev 并连接本地 Ollama（便于断点调试）     |
|    9 | [09-ollama-to-gateway-agent-flow.md](09-ollama-to-gateway-agent-flow.md) | 先联调 Ollama 再跟 gateway/agent 全链路（最短断点路线）      |

### 延后（按需）

| 文档                                                 | 内容                              |
| ---------------------------------------------------- | --------------------------------- |
| [advanced/plugin-sdk.md](advanced/plugin-sdk.md)     | 插件机制与 Plugin SDK             |
| [advanced/acp-protocol.md](advanced/acp-protocol.md) | Gateway WebSocket 协议与 ACP      |
| [advanced/deployment.md](advanced/deployment.md)     | 部署方式索引（本机、Docker、VPS） |

## 文档与注意点

- **Channel 代码路径**：主流频道（Telegram、Discord、Slack、WhatsApp、Signal、iMessage 等）的实现位于 `extensions/<name>/`，由 Gateway 以随包 bundled 插件加载；统一入站派发仍在 `src/auto-reply/dispatch.ts`（`dispatchInboundMessage`）。上游已移除 `src/` 下的 legacy channel shim，读代码请以 `extensions/*` 为准。
- **方案与注意点**：Git 工作流的注意点（如不向 upstream 推送、rebase 后 force-with-lease）在 [01-git-workflow.md](01-git-workflow.md)；术语与概念在 [02-what-is-openclaw.md](02-what-is-openclaw.md)。
- **使用场景**：各文档末尾有「使用场景」或「延伸阅读」；上手场景集中在 [05-hands-on.md](05-hands-on.md)。
- **官方文档**：本目录会引用 `<https://docs.openclaw.ai>` 的链接；仓库内官方说明在 `docs/`。

## 快速跳转

- 只想同步官方代码并对比差异 → [01-git-workflow.md](01-git-workflow.md)
- 想先搞清楚项目在干什么 → [02-what-is-openclaw.md](02-what-is-openclaw.md)
- 想从零跑起来并发第一条消息 → [05-hands-on.md](05-hands-on.md)
- 想跟一条消息走完整个链路 → [04-message-flow.md](04-message-flow.md)
- 小白按步骤从 0 调试到全链路 → [steps/README.md](steps/README.md)
