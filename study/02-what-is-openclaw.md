# OpenClaw 是什么：项目全貌与术语表

## 一句话概括

**OpenClaw** 是一个你在自己设备上运行的**个人 AI 助手**：它接入你已经在用的聊天渠道（WhatsApp、Telegram、Slack、Discord 等），在这些渠道里和你对话，并调用 AI 模型（OpenAI、Anthropic、本地 Ollama 等）完成任务。产品形态是「助手」，技术核心是 **Gateway（网关）**：把多通道消息统一进来，再交给 **Agent（智能体）** 处理并回写。

## 核心三角

| 概念            | 含义                                                                                            |
| --------------- | ----------------------------------------------------------------------------------------------- |
| **Gateway**     | 网关：常驻进程，持有所有消息渠道连接，对外提供 WebSocket API，是唯一的「控制面」。              |
| **Channels**    | 频道：一个个消息渠道的适配器（Telegram Bot、WhatsApp、Discord、Slack 等），负责收消息、发消息。 |
| **Agent（Pi）** | 智能体：基于 Pi SDK 的对话与工具执行引擎，调用 LLM、执行 tools、可选记忆等，产生回复。          |

用户在某 Channel 发消息 → Gateway 收到 → 路由与鉴权 → 交给 Agent → Agent 调 LLM/工具 → 回复再经 Gateway 发回该 Channel。

## 专业术语表

按「必须掌握」和「可延后」分类，便于按二八定律优先学。

### 必须掌握（入门 80% 理解）

| 术语          | 英文      | 解释                                                                                                                                                                                        |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Gateway**   | Gateway   | 网关进程，一个主机上一个。维护所有 Channel 连接，暴露 WebSocket API 给 CLI、Mac 应用、Web 控制台等客户端。默认端口 18789。                                                                  |
| **Channel**   | Channel   | 消息渠道适配器。如 Telegram、WhatsApp、Discord、Slack、Signal、iMessage 等。每个 Channel 负责该平台的接入、收消息、发消息。                                                                 |
| **Agent**     | Agent     | 智能体，处理用户消息、调用 LLM、执行工具、生成回复的逻辑核心。OpenClaw 里主要用 Pi（见下）实现。                                                                                            |
| **Pi**        | Pi        | 嵌入式 AI 引擎，来自 [pi-coding-agent](https://github.com/badlogic/pi-mono)。OpenClaw 通过 `createAgentSession()` 等直接嵌入，而非以子进程方式调用。负责对话循环、tool 执行、session 管理。 |
| **Pairing**   | Pairing   | 配对。有两类：(1) **用户/会话配对**：陌生用户先拿配对码，验证后才允许和 Bot 对话（DM 策略）；(2) **设备配对**：Node/客户端首次连 Gateway 需在配对列表里批准，获得 device token。            |
| **Router**    | Router    | 路由器。Gateway 内把「入站消息」解析成会话、账号，决定交给哪个 Agent/会话处理；出站时把回复送到对应 Channel。                                                                               |
| **Session**   | Session   | 会话。一次对话或一个会话键（如 channel + thread + user）对应的上下文，包含历史消息、可选记忆等。                                                                                            |
| **Workspace** | Workspace | 工作区。一组配置与资源的逻辑边界，和 Gateway 的配置/目录对应，例如 `~/.openclaw/` 下的默认工作区。                                                                                          |

### 建议掌握（深入看代码时常用）

| 术语                   | 英文                         | 解释                                                                                                                                            |
| ---------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Node**               | Node                         | 节点。连接 Gateway 的另一种客户端，声明 `role: node`，可提供能力如 canvas、camera、screen、location 等，用于 Mac/iOS/Android 或 headless 设备。 |
| **Provider**           | Provider                     | 模型提供商。如 OpenAI、Anthropic、Google（Gemini）、Ollama。Agent 通过 Provider 调用具体 LLM。                                                  |
| **Skill**              | Skill                        | 技能。可挂到 Agent 上的能力包（如一组工具或提示），从 Clawhub 或本地安装。                                                                      |
| **Plugin / Extension** | Plugin, Extension            | 插件/扩展。扩展 Gateway 能力（如新 Channel、新工具）。核心代码在 `extensions/*`，通过 plugin-sdk 与 Gateway 交互。                              |
| **ACP**                | Agent Communication Protocol | 智能体通信协议。Gateway 与外部 Agent 或 ACP 客户端之间的通信约定（如 over WebSocket）。                                                         |
| **DM policy**          | DM policy                    | 私信策略。如 `pairing` 表示陌生人私信先要走配对流程；`open` 表示直接接受。按 Channel 配置（如 `channels.telegram.dmPolicy`）。                  |

### 可延后（做专项时再查）

| 术语           | 英文           | 解释                                                                             |
| -------------- | -------------- | -------------------------------------------------------------------------------- |
| **Plugin SDK** | Plugin SDK     | 插件开发接口，位于 `src/plugin-sdk/`。开发新 Channel 或扩展时使用。              |
| **Canvas**     | Canvas         | 由 Gateway 提供的可编辑网页视图（如 `/__openclaw__/canvas/`），Agent 可渲染 UI。 |
| **TTS**        | Text-to-Speech | 文本转语音，用于语音回复。                                                       |
| **Memory**     | Memory         | 持久化记忆（如 LanceDB 等），供 Agent 跨会话使用。                               |
| **Clawhub**    | Clawhub        | 技能/资源的发布与发现平台。                                                      |

## 项目在仓库中的大致分布

- **核心逻辑**：`src/`（CLI 在 `src/cli/`，命令在 `src/commands/`，Gateway 在 `src/gateway/`，路由在 `src/routing/`，Agent 在 `src/agents/`）；Channel 的加载、配对 glue 多在 `src/channels/`。
- **随包 Channel 实现（bundled extensions）**：主流频道代码在 `extensions/` 下，例如 `extensions/telegram`、`extensions/discord`、`extensions/slack`、`extensions/whatsapp`（WhatsApp）、`extensions/signal`、`extensions/imessage` 等，由 Gateway 作为内置插件加载，并不等于第三方“可选插件”。
- **其他扩展 Channel**：同一 `extensions/` 机制下的第三方或可选频道（如 `extensions/matrix`）见各扩展目录与 `docs/channels/`。
- **配置与数据**：默认在 `~/.openclaw/`（配置、凭证、会话等）。
- **官方文档**：`docs/`，在线版：https://docs.openclaw.ai

## Q&A

### Q：CLI 在 `src/cli/`，命令在 `src/commands/`，两者有什么区别？我理解 CLI 不就是 command。

**A：在 OpenClaw 里它们是两层：**

- **`src/cli/`（CLI 框架层）**：负责命令行“外壳”，比如解析 argv、注册子命令、路由到对应实现、打印 help/错误、准备运行环境（配置、插件加载等），然后**调用**业务实现。
- **`src/commands/`（业务命令实现层）**：负责“把事情做完”，例如 `agent`、`onboard`、`doctor`、`models` 等的核心逻辑。设计上通常尽量不绑死 CLI 框架，便于被多入口复用（CLI、Gateway、测试、ACP 等）。

**怎么定位代码（实用技巧）：**

- 想看“这个命令有哪些参数/子命令怎么注册” → 先看 `src/cli/`。
- 想看“这个命令到底做了什么” → 优先找 `src/commands/<name>.ts` 或 `src/commands/<name>/...`。

### Q：Node 是什么？`role: node` 有什么用？（使用场景、运行逻辑、注意事项）

**A：Node 是“连接到 Gateway 的设备端”，向 Gateway 报告自己的能力（caps/commands/permissions），并提供可被调用的设备动作。**

- **使用场景（常见）**
  - **iOS/Android/macOS 节点**：把手机/电脑当成“可执行的设备”，让 Agent 调用相机、屏幕录制、定位、语音等能力。
  - **Canvas / A2UI**：节点或 Gateway 侧把可视化界面能力提供出来，便于任务中展示或操作。
  - **Headless 节点**：在服务器/树莓派上提供某些设备能力（取决于该节点实现支持的命令）。

**高层运行逻辑（简化）**

```mermaid
sequenceDiagram
    participant Node as Node(设备)
    participant Gateway as Gateway(WS)
    participant Agent as Agent(Pi)

    Node->>Gateway: connect(role:\"node\", caps/commands/permissions, token)
    Gateway-->>Node: hello-ok + deviceToken(若首次/重配对)
    Agent->>Gateway: 请求执行节点命令(如 camera.snap)
    Gateway->>Node: event/req: 调用节点命令
    Node-->>Gateway: res: 返回结果(图片/文本/错误)
    Gateway-->>Agent: tool_result / 事件回传
```

- **注意事项（安全与运维）**
  - **需要配对**：Node 首次接入通常需要设备配对批准并拿到 token（配对是“明确的 owner 批准”）。
  - **权限最小化**：只开启你需要的 caps/permissions（例如屏幕录制、相机属于高风险能力）。
  - **远程访问要加固**：Gateway 暴露到非本机网络前，务必按安全文档配置 token / TLS / 防火墙（不建议裸露公网）。

深入阅读入口：`docs/gateway/protocol.md`（Node connect 示例）、`docs/channels/pairing.md`（Node pairing）。

**结合代码怎么追（从连接到可调用）**

- **WebSocket 连接与 challenge**：Gateway 在 `src/gateway/server/ws-connection.ts` 里对每个连接先发 `connect.challenge`，然后交给消息处理器。
- **connect 握手解析 + role=node 处理**：核心逻辑在 `src/gateway/server/ws-connection/message-handler.ts` 的 `attachGatewayWsMessageHandler(...)`：这里会校验 `validateConnectParams`，解析 `role`，并走设备 token/配对流程（你能看到它调用 `verifyDeviceToken` / `requestDevicePairing` / `approveDevicePairing` 等）。
- **设备配对 CLI 的 Gateway 方法名**：`openclaw devices approve` 最终会调用 Gateway 方法 `device.pair.approve`（见测试 `src/cli/devices-cli.test.ts` 里对 `callGateway({ method: "device.pair.approve" ... })` 的断言）。

你可以按这个顺序读：\n`src/gateway/server/ws-connection.ts` → `src/gateway/server/ws-connection/message-handler.ts`（connect 流程）→ `docs/channels/pairing.md`（状态存储与 runbook）。

### Q：ACP 是什么？什么时候用 ACP，什么时候用 OpenClaw 的 sub-agent？

**A：ACP（Agent Client Protocol）用于让 OpenClaw 通过“ACP 后端插件”运行外部 harness（如 Codex、Claude Code、Gemini CLI 等）的会话。**

- **使用场景**
  - 你想“在某个线程里开一个 Codex/Claude Code 会话”，并让后续消息都路由到同一个外部 harness。
  - 你想把某个对话绑定为长期的外部编码助手会话（persistent），而不是一次性回答。

- **运行逻辑（高层）**
  - OpenClaw 选择 `runtime: "acp"`，解析目标 harness（如 `codex`）。
  - 通过 ACP 后端插件创建 session，并可（在支持的 Channel 上）绑定 thread/topic，使后续同线程消息持续路由到该 ACP session。

- **注意事项**
  - **依赖插件与开关**：通常需要 `acp.enabled=true`，并安装/启用 ACP 后端插件（例如 `acpx`）。
  - **Thread 绑定是“适配器能力”**：不是所有 Channel 都支持 thread/topic 绑定；不支持时会提示不可用。
  - **这是外部运行时**：ACP session 的行为、工具集、隔离性，取决于所选 harness + 后端配置。

深入阅读入口：`docs/tools/acp-agents.md`（ACP vs sub-agents、thread-bound sessions、/acp runbook）。

**结合代码怎么追（从 /acp 到 session 绑定）**

- **/acp 命令生命周期**：`src/auto-reply/reply/commands-acp/lifecycle.ts` 处理 `/acp spawn` 等指令，里面会做 policy 检查、spawn、以及（可选）thread 绑定。
- **ACP spawn 的主入口**：`src/agents/acp-spawn.ts`（例如 `resolveAcpSpawnRuntimePolicyError(...)` 里明确了：sandbox 里的 session 不能 spawn ACP，因为 ACP 跑在 host 上）。
- **thread 绑定能力判断**：在 `commands-acp/lifecycle.ts` 中通过 `getSessionBindingService().getCapabilities(...)` 判断 adapter 是否支持，把 ACP session 绑定到 Discord thread 或 Telegram topic 等。

读代码的顺序建议：\n`docs/tools/acp-agents.md`（概念）→ `src/auto-reply/reply/commands-acp/lifecycle.ts`（命令）→ `src/agents/acp-spawn.ts`（spawn 细节）→ `src/acp/*`（更底层运行时/映射）。

### Q：DM policy 是什么？为什么要有 `pairing`？

**A：DM policy 决定“陌生人私信（DM）时，OpenClaw 是否会处理消息”。这是默认安全阀。**

- **常见策略**
  - **`pairing`（推荐默认）**：陌生人 DM 时，机器人只回一个短配对码；在你批准前，这条消息不会被 Agent 处理。
  - **`open`（谨慎）**：直接处理所有私信（风险高，容易被 prompt injection/骚扰/资源耗尽）。

- **使用场景**
  - 你把 bot 加进多个群/服务器，但只希望自己能私信控制它。
  - 你需要把“谁能 DM”与“谁能群聊里触发”分开管理。

- **注意事项**
  - 配对码与 allowlist 属于敏感状态（决定谁能和你的助手对话），不要随意共享。
  - 多账号/多 Channel 时，allowlist 文件可能按 accountId 分开存储（见配对文档）。

深入阅读入口：`docs/channels/pairing.md`（DM pairing、存储位置、approve 命令）。

**结合代码怎么追（DM policy 如何决定“放行/配对/拒绝”）**

- **策略决策函数**：`src/security/dm-policy-shared.ts`。\n - `resolveDmGroupAccessDecision(...)`：根据 `dmPolicy`、allowlist 是否命中，返回 `decision: "allow" | "pairing" | "block"`。\n - `readStoreAllowFromForDmPolicy(...)`：当 `dmPolicy !== "allowlist"` 时才会读 pairing-store（见代码里对 `dmPolicy === "allowlist"` 的短路）。\n- **配对状态与 allowlist 存储**：`src/pairing/pairing-store.ts`。\n - pairing 请求文件：`<channel>-pairing.json`\n - allowlist 文件：`<channel>-allowFrom.json` 或 `<channel>-<accountId>-allowFrom.json`\n - 位置：在 credentials/state 目录下（文档里写的是 `~/.openclaw/credentials/`，代码里通过 `resolveStateDir`/`resolveOAuthDir` 解析）。\n- **CLI 操作入口**：`src/cli/pairing-cli.ts`（实现 `openclaw pairing list/approve`，调用 `listChannelPairingRequests` / `approveChannelPairingCode`）。\n+
  最推荐的阅读路径：\n`docs/channels/pairing.md`（行为）→ `src/security/dm-policy-shared.ts`（决策）→ `src/pairing/pairing-store.ts`（数据落盘）→ `src/cli/pairing-cli.ts`（命令行封装）。

## 下一步

- 看整体架构与模块划分：[03-core-architecture.md](03-core-architecture.md)
- 看一条消息从发到收到回复的完整路径：[04-message-flow.md](04-message-flow.md)
