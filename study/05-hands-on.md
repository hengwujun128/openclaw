# 上手实践：安装、配置与第一条消息

按本教程可从零完成安装、配置 Gateway、并发送第一条与 AI 的对话（或通过 Channel 发消息）。官方详细文档见 [Getting Started](https://docs.openclaw.ai/start/getting-started)。

## 环境要求

- **Node**：建议 Node 24；Node 22 LTS（22.16+）仍支持。
- 可用 `node --version` 自检。

## 步骤一：安装 OpenClaw

**macOS / Linux：**

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows（PowerShell）：**

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

其他安装方式（npm/pnpm 全局安装、从源码构建）见官方 [Install](https://docs.openclaw.ai/install)。

## 步骤二：运行引导向导

```bash
openclaw onboard --install-daemon
```

向导会引导你：

- 配置 **认证**（如 OpenAI API Key 或 OAuth）。
- 配置 **Gateway**（端口、绑定地址等）。
- 可选：添加 **Channel**（Telegram、Discord、Slack 等）。

若选择 `--install-daemon`，会安装系统服务（如 launchd/systemd），使 Gateway 常驻运行。详细选项见 [Onboarding Wizard](https://docs.openclaw.ai/start/wizard)。

## 步骤三：确认 Gateway 在跑

若已安装 daemon，Gateway 通常已在运行：

```bash
openclaw gateway status
```

若未装 daemon，可前台启动（便于看日志）：

```bash
openclaw gateway --port 18789
```

## 步骤四：第一次和 AI 对话

**方式 A：用 Control UI（无需先配 Channel）**

```bash
openclaw dashboard
```

浏览器打开后，在网页里直接和助手对话。详见 [Dashboard](https://docs.openclaw.ai/web/dashboard)、[Control UI](https://docs.openclaw.ai/web/control-ui)。

**方式 B：用 CLI 直接发一条给 Agent**

```bash
openclaw agent --message "你好，介绍一下你自己" --thinking low
```

回复会打在终端；不加 `--deliver` 则不会发到任何 Channel。

**方式 C：通过 Channel 发消息（需先在该 Channel 完成配对/配置）**

例如向某个已配置的号码或会话发一条测试消息：

```bash
openclaw message send --to <目标标识> --message "Hello from OpenClaw"
```

`<目标标识>` 依 Channel 而定（如 Telegram 的 chat id、Slack 的 channel、电话号码等）。需先在 onboard 或 `openclaw channels` 下配置好对应 Channel 并完成配对。

## 配置与目录

- **配置**：`openclaw config set <key> <value>`，或直接编辑配置文件。
- **配置/状态目录**：默认在 `~/.openclaw/`（可用环境变量 `OPENCLAW_HOME`、`OPENCLAW_STATE_DIR`、`OPENCLAW_CONFIG_PATH` 覆盖）。详见 [Environment vars](https://docs.openclaw.ai/help/environment)。

## 常见问题

- **Gateway 起不来**：看端口是否被占用；是否已安装/启动 daemon；`openclaw doctor` 可做基础检查。
- **Agent 没回复**：检查是否已配置模型与 API Key（onboard 或配置里）；看 Gateway 日志是否有报错。
- **Channel 收不到/发不出**：确认该 Channel 已在 onboard 中配置并完成配对/授权；参考 `docs/channels/` 下对应 Channel 文档。

## 下一步

- 理解项目与术语：[02-what-is-openclaw.md](02-what-is-openclaw.md)
- 理解架构与消息流：[03-core-architecture.md](03-core-architecture.md)、[04-message-flow.md](04-message-flow.md)
- 深入 Channel：[06-channel-deep-dive.md](06-channel-deep-dive.md)
- 深入 Agent：[07-agent-deep-dive.md](07-agent-deep-dive.md)
