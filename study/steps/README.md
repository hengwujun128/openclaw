# OpenClaw 小白学习路径（Steps）

这是一套“从 0 开始、边跑边断点”的渐进式教程。每一步都包含：

- 你要达成的 **目标**
- 需要的 **前置条件**
- 可复制的 **动手命令**
- 推荐的 **断点位置（关键文件/函数）**
- **延伸阅读**（指向 `study/01-08` 和官方 `docs/`）

## 前置要求（建议）

- Node 22+（仓库要求）
- pnpm（仓库使用）
- 建议用 VS Code / Cursor 方便断点调试

## 推荐学习方式（按二八定律）

- 先把 `step-00` 到 `step-06` 跑通，你会覆盖项目 80% 的核心：CLI 入口、配置、Gateway、Agent、消息流、模型 Provider。
- `step-07`（Channels）按需深入；`step-08` 用来收口总结与查表。

## 步骤索引

| Step | 文档                                                   | 一句话                                    |
| ---: | ------------------------------------------------------ | ----------------------------------------- |
|   00 | [step-00-setup.md](step-00-setup.md)                   | 搭环境、跑源码、下第一个断点              |
|   01 | [step-01-cli-entry.md](step-01-cli-entry.md)           | 搞懂 CLI 入口与命令路由                   |
|   02 | [step-02-config.md](step-02-config.md)                 | 搞懂配置加载与目录结构                    |
|   03 | [step-03-gateway.md](step-03-gateway.md)               | 搞懂 Gateway 启动与 WebSocket             |
|   04 | [step-04-agent.md](step-04-agent.md)                   | 搞懂 Agent/Pi 对话循环                    |
|   05 | [step-05-message-flow.md](step-05-message-flow.md)     | 跑通“消息入站→Agent→出站”的完整链路       |
|   06 | [step-06-model-provider.md](step-06-model-provider.md) | 理解模型选择与 Provider（含 Ollama 本地） |
|   07 | [step-07-channels.md](step-07-channels.md)             | 按需：深入某个 Channel 的收发实现         |
|   08 | [step-08-summary.md](step-08-summary.md)               | 二八总结：场景→入口→断点→排查             |

## 快速入口（你只想先跑起来）

- 本地 Ollama 源码调试：`study/08-local-ollama-dev.md`
- 本地 Ollama → gateway/agent 全链路（源码断点）：`study/09-ollama-to-gateway-agent-flow.md`
- 上手实践（安装/向导/第一条消息）：`study/05-hands-on.md`
