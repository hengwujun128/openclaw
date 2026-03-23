# 从本地 Ollama 联调到 gateway/agent 全链路（源码调试）

本文目标：**先把本地 Ollama 模型稳定跑通**，再把视角从“能用”推进到“看懂 gateway/agent 运行链路”，并给出一套可断点跟进的最短路径。

适用场景：

- 你已经装好 Ollama，也能用 `ollama run ...` 或 `ollama launch openclaw` 跑起来
- 你想用 **OpenClaw 仓库源码**联调本地模型，并理解 gateway/agent 的调用链路

## 0) 一句话总览（你会跑哪些命令）

```bash
pnpm install
export OPENCLAW_AGENT_DIR="$HOME/.openclaw-dev-agent"
export OLLAMA_API_KEY="ollama-local"
pnpm gateway:dev
pnpm openclaw --dev onboard --non-interactive --auth-choice ollama --custom-model-id "<你的模型名>" --accept-risk
pnpm openclaw --dev models status --probe --probe-provider ollama --probe-timeout 15000 --probe-concurrency 1 --probe-max-tokens 8
```

## 1) 先把 Ollama 模型“跑通到可 probe”（稳定联调）

### 1.1 确认 Ollama 可访问

```bash
curl -fsS "http://127.0.0.1:11434/api/tags"
```

看到模型列表即可。如果是空的，先：

```bash
ollama pull qwen2.5-coder:7b
```

### 1.2 安装依赖（仓库根目录）

```bash
pnpm install
```

### 1.3 设置“源码调试隔离环境”

```bash
export OPENCLAW_AGENT_DIR="$HOME/.openclaw-dev-agent"
export OLLAMA_API_KEY="ollama-local"
```

为什么要这么做（最核心的 2 点）：

- `OPENCLAW_AGENT_DIR` 用来隔离 **agent 运行数据**（例如 `auth-profiles.json` / `models.json` / sessions），避免和你日常环境互相污染
- `OLLAMA_API_KEY` 在 OpenClaw 里主要是“启用/探测/配置引用”的标记；本机 Ollama 通常不强制真实 key，**任意非空值即可**

对应实现：

- `OPENCLAW_AGENT_DIR`：`src/agents/agent-paths.ts`（`resolveOpenClawAgentDir()`）
- `OLLAMA_API_KEY`：`extensions/ollama/openclaw.plugin.json` → `src/plugins/bundled-provider-auth-env-vars.ts` → `src/agents/model-auth.ts`（`resolveEnvApiKey("ollama")`）

### 1.4 启动 dev gateway（先让链路有“入口服务”）

```bash
pnpm gateway:dev
```

说明：

- dev gateway 默认监听 `ws://127.0.0.1:19001`
- 默认跳过 channels（`OPENCLAW_SKIP_CHANNELS=1`），联调模型更干净

### 1.5 用 non-interactive onboard 写入 Ollama（推荐）

把 Ollama provider 写入 dev 配置，并把你已有模型设成默认候选：

```bash
pnpm openclaw --dev onboard --non-interactive \
  --auth-choice ollama \
  --custom-model-id "qwen2.5-coder:7b" \
  --accept-risk
```

然后检查与设置默认模型：

```bash
pnpm openclaw --dev models list
pnpm openclaw --dev models set ollama/qwen2.5-coder:7b
```

### 1.6 用 probe 做“硬验证”

`models list` 可能只是在列配置；`--probe` 会真的发起一次最小推理调用，更适合判断链路是否通畅：

```bash
pnpm openclaw --dev models status \
  --probe \
  --probe-provider ollama \
  --probe-timeout 15000 \
  --probe-concurrency 1 \
  --probe-max-tokens 8
```

你想看到的信号：Ollama 相关条目 `ok`，并且不会报 auth/provider 未启用。

### 1.7 常见坑（先避开）

- 不要把 `baseUrl` 配成 `http://127.0.0.1:11434/v1`
  - `/v1` 是 OpenAI 兼容层，和 OpenClaw 的“native Ollama API（/api/chat）+ tool calling/流式”组合更容易出边界问题
  - 建议用 `http://127.0.0.1:11434` 根地址，走 native `/api/chat`

## 2) 再看 gateway/agent 运行链路（最短断点路线）

这一段的目标不是“通读架构”，而是：**你能从一条 probe/一次请求出发，断点一路跟到 provider（Ollama）发请求与流式解析。**

### 2.1 入口 1：从 CLI 的 `models status --probe` 开始

你刚跑过的命令：

```bash
pnpm openclaw --dev models status --probe --probe-provider ollama
```

推荐断点（从上到下跟）：

- `src/commands/models/list.probe.ts`
  - 这里组装 probe、决定要测哪些 provider/model
- `src/agents/model-auth.ts`
  - 关注 `resolveEnvApiKey("ollama")` 是否从 `OLLAMA_API_KEY` 拿到值
- `src/agents/models-config.providers.discovery.ts`
  - 你没有显式写 `models.providers.ollama` 时，是否触发了 Ollama 自动发现
- `src/plugins/provider-ollama-setup.ts`
  - 你用 onboard 写配置时，这里负责把 `apiKey: "OLLAMA_API_KEY"` 等内容写入 config

> 如果你更想从“真正聊天一轮”开始（而不是 probe），跳到下面的 2.2。

### 2.2 入口 2：从 Agent（Pi runner）的一次模型调用开始

当请求进入 agent 并需要调用模型时，推荐你从这里切入：

- `src/agents/pi-embedded-runner/run/attempt.ts`
  - 一次 attempt 的核心循环入口（最能看懂“为什么会调用模型/什么时候调用工具/什么时候写入 session”）
- `src/agents/pi-embedded-runner/model.ts`
  - 模型选择、provider 解析、auth 解析、以及把“选中的模型”转换成可执行的 provider 调用

### 2.3 终点：Ollama provider 的流式请求与解析

当你确认 provider 的确是 `ollama` 后，继续往下追：

- `src/agents/ollama-models.ts`
  - 本地模型发现（`/api/tags`）、上下文窗口探测等
- `src/agents/ollama-stream.ts`
  - 发请求到 `/api/chat`，以及流式响应解析、tool calling 相关拼装

### 2.4 你会遇到的两个“目录边界”

理解这两个目录边界，调试会清晰很多：

- **state dir**：配置/状态（profile 会影响默认位置）
- **agent dir**：agent 运行数据（`OPENCLAW_AGENT_DIR` 覆盖这里）

快速定位：

- `OPENCLAW_AGENT_DIR` 的解析：`src/agents/agent-paths.ts`

## 3) 下一步（按你想看的深度）

- 只想把“消息从 gateway 进来 → agent 处理 → 出去”的大链路串起来：看 `study/04-message-flow.md`
- 想系统理解 Gateway：看 `study/steps/step-03-gateway.md` + `study/advanced/acp-protocol.md`
- 想系统理解 Agent/Pi：看 `study/steps/step-04-agent.md` + `study/07-agent-deep-dive.md`
