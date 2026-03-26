# Step 08：二八总结（场景 → 入口 → 断点 → 排查）

## 目标

- 把你前面跑过的“关键链路”收口成一张可查表：遇到任何场景，都知道从哪里进、去哪里下断点、如何排查。

## 预计时间

- 30–90 分钟（建议写成你自己的笔记）

## 二八速查表

| 场景                     | 你会用的入口                                | 关键文件（从哪开始下断点）                                                               | 常见排查                                                           |
| ------------------------ | ------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| CLI 命令解析             | `openclaw <cmd>` / `pnpm openclaw <cmd>`    | `src/entry.ts`、`src/cli/run-main.ts`、`src/cli/program.ts`                              | 确认你跑的是源码入口还是全局安装；确认 `--dev` 是否生效            |
| 配置加载                 | 任意命令                                    | `src/config/config.ts`、`src/config/paths.ts`、`src/agents/agent-paths.ts`               | 看清 `Config` 路径与 `Agent dir`，是否被 `--dev`/env 覆盖          |
| Gateway 启动             | `pnpm gateway:dev` / `openclaw gateway run` | `src/cli/gateway-cli/dev.ts`、`src/cli/gateway-cli/run.ts`、`src/gateway/server.impl.ts` | 端口占用、token mismatch、是否跳过 channels                        |
| Agent 对话               | `openclaw agent --message ...`              | `src/commands/agent*`、`src/agents/pi-embedded-runner/`                                  | 模型没配/没 auth；session 写入失败；工具执行失败                   |
| 消息入站（真实 Channel） | 平台发消息                                  | `extensions/<channel>/src/**`（Channel handler）→ `src/auto-reply/dispatch.ts`           | 先确认 Channel 自己收到了事件，再看是否被 DM policy/配对挡住       |
| 路由与会话               | 入站派发时必经                              | `src/routing/resolve-route.ts`、`src/routing/session-key.ts`                             | 看 agentId/sessionKey 是否符合预期；allowlist 是否拦截             |
| 模型调用（Ollama）       | Agent 需要 LLM                              | `src/agents/ollama-stream.ts`、`src/agents/model-auth.ts`                                | 不要用 `/v1`；先 `curl /api/tags`；用 `models status --probe` 验证 |
| 回复出站                 | Agent 生成回复后                            | dispatcher + Channel 发消息实现                                                          | 检查目标 thread/channel id；检查消息长度限制与格式                 |

## “彻底了解每个功能/场景”的正确姿势

你不需要一上来覆盖 100% 功能；建议按层推进：

1. **先搞懂核心三角**：Gateway / Channel / Agent（`study/02`）
2. **跑通最短链路**：CLI → Agent → LLM（`step-00~04`）
3. **跑通真实入站**：Channel → dispatchInboundMessage → Agent → Channel（`step-05~07`）
4. **按场景扩展**：
   - 模型 provider（Ollama、本地代理、云模型）
   - pairing / allowlist / 权限
   - 插件/扩展
   - memory、tts、canvas

## 下一步建议（按需）

- 想写插件：看 `study/advanced/plugin-sdk.md`
- 想搞懂协议：看 `study/advanced/acp-protocol.md`
- 想部署：看 `study/advanced/deployment.md`
- 想把本地模型跑稳：看 `docs/gateway/local-models.md` + `docs/providers/ollama.md`
