# Agent / Pi 系统深入（80/20 必掌握）

本文聚焦「理解 OpenClaw 里 AI 对话与执行是怎么跑的」：Agent 是什么、谁在调、Session 与模型从哪来、工具如何注入。细节实现（Pi SDK 内部、compaction、failover 等）可延后查 [Pi 集成架构](https://docs.openclaw.ai/pi) 与 `src/agents/` 源码。

## Agent 是什么、谁在调

- **Agent**：在 OpenClaw 里就是「处理用户消息、调 LLM、执行 tools、生成回复」的那一层逻辑；实现上主要用 **Pi**（[pi-coding-agent](https://github.com/badlogic/pi-mono)）嵌入式跑，不另起子进程。
- **谁在调**：
  1. **Channel 入站**：用户在某 Channel 发消息 → 该 Channel 调用 `dispatchInboundMessage` → 内部 `getReplyFromConfig` / 派发逻辑会跑 Agent（Pi）。
  2. **Gateway 的 `agent` 请求**：客户端（CLI、Control UI、Mac 应用）通过 WebSocket 发 `agent` 请求 → `src/gateway/server-methods/agent.ts` 里 `dispatchAgentRunFromGateway` → 同样跑同一套 Pi/Agent 逻辑。

所以无论是「用户在 Telegram 发一句」还是「你在 Control UI 里发一句」，最后都进同一套 Agent 执行路径。

## 核心代码路径（80% 用得上）

| 用途                              | 位置                                                                                                                     |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Gateway 侧发起一次 Agent 运行     | `src/gateway/server-methods/agent.ts`（`agentHandlers`，内部 `dispatchAgentRunFromGateway`）                             |
| 嵌入式 Pi 单次运行入口            | `src/agents/pi-embedded-runner/run.ts`（`runEmbeddedPiAgent`）                                                           |
| 单次 attempt（建 session、调 Pi） | `src/agents/pi-embedded-runner/run/attempt.ts`                                                                           |
| 模型解析（用哪个 LLM）            | `src/agents/pi-embedded-runner/model.ts`，配合 `src/agents/model-auth.ts`、`auth-profiles.ts`                            |
| 系统 prompt 构建                  | `src/agents/pi-embedded-runner/system-prompt.ts`，`src/agents/system-prompt.ts`                                          |
| OpenClaw 注入的 tools             | `src/agents/pi-tools.ts`（`createOpenClawCodingTools`），`openclaw-tools.ts`，`channel-tools.ts`，`bash-tools.ts` 等     |
| Session 持久化目录                | `~/.openclaw/agents/<agentId>/sessions/<sessionId>.jsonl`（见 [Agent Runtime](https://docs.openclaw.ai/concepts/agent)） |

## Session 与 workspace

- **Session**：一次对话或一个「会话键」（channel + thread + user 等）对应一个 session；有唯一 **sessionKey**，历史、记忆、并发都按 session 来。Session 文件在 `~/.openclaw/agents/<agentId>/sessions/` 下。
- **Workspace**：Agent 执行 tools 时的「当前工作目录」等，默认由 `agents.defaults.workspace` 配置；bootstrap 文件（如 `AGENTS.md`、`SOUL.md`、`IDENTITY.md`）在 workspace 里，首次或新 session 时会注入到上下文中。详见 [Agent workspace](https://docs.openclaw.ai/concepts/agent-workspace)。

## 模型与认证（Provider）

- 用哪个模型由配置 + auth profile 决定；多账号/多 provider 时有 failover。解析在 `model.ts`、`model-auth.ts`、`auth-profiles.ts`。
- Provider（OpenAI、Anthropic、Gemini、Ollama 等）在 `src/providers/` 或通过 Pi 的 Model 抽象对接；Agent 不直接写死某一家，通过配置和 ModelRegistry 解析。

## Tools 注入与策略

- **内置/OpenClaw 工具**：读文件、执行命令、发消息、浏览器、canvas 等，在 `pi-tools.ts`、`openclaw-tools.ts`、`channel-tools.ts`、`bash-tools.ts` 等里注册，经 **createOpenClawCodingTools** 等注入到 Pi 的 session。
- **策略**：哪些 tool 允许用、是否允许 exec、apply_patch 等，由配置与 `tool-policy.ts`、`pi-tools.policy.ts` 等控制；Channel 相关工具可能按 channel 或会话做限制。

## 一次调用的简要流程

1. 入站消息或 `agent` 请求带 **message、sessionKey、agentId、deliver 等**。
2. 路由/配置解析出 **agentId、sessionKey**，决定用哪个 workspace、哪套 auth。
3. **runEmbeddedPiAgent** 被调用：加载或创建 session、构建 system prompt、解析模型、注入 tools。
4. Pi 的 **AgentSession** 跑对话循环：发消息给 LLM、处理 tool_calls、执行 tools、再回给 LLM，直到得到最终回复。
5. 回复通过 **dispatcher** 写回：或给 Channel 发回用户，或给 Control UI/CLI 流式返回。

## 延后深入（20%）

- Pi SDK 内部（`createAgentSession`、SessionManager、compaction、branching）。
- 多账号 failover、auth profile 轮换、cooldown。
- Session 压缩、context pruning、cache TTL。
- 子 agent、spawned run、lane 等高级用法。
- 以上可查 `docs/pi.md` 与 `src/agents/` 下对应文件。

## 延伸阅读

- [02-what-is-openclaw.md](02-what-is-openclaw.md) — Agent、Pi、Provider、Session 术语。
- [04-message-flow.md](04-message-flow.md) — 消息如何从 Channel 进到 Agent 再回去。
- 官方：[Agent Runtime](https://docs.openclaw.ai/concepts/agent)、[Pi Integration](https://docs.openclaw.ai/pi)、[Agent workspace](https://docs.openclaw.ai/concepts/agent-workspace)。
