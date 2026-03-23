# 用源码启动 OpenClaw（gateway dev）并连接本地 Ollama

本文面向“已在本机安装 Ollama 并拉好了模型，同时也跑过 `ollama launch openclaw`，现在希望用 **下载的 OpenClaw 源码**启动并连接本地模型，方便学习/断点调试”的场景。

## 目标

- 用 **仓库源码**运行 OpenClaw（gateway 开发模式），并连接本机 `http://127.0.0.1:11434` 的 Ollama。
- 强制走 **Ollama native API**（`/api/chat`），避免 `/v1` OpenAI 兼容模式带来的 tool calling/流式问题。

## 核心思路：隔离一套“源码调试环境”

你通过 `ollama launch openclaw` 跑起来的 OpenClaw 会有自己的一套状态/配置/凭据。为了不互相影响，建议在源码调试时：

- 用独立的 `OPENCLAW_AGENT_DIR` 隔离 **agent 相关数据**（例如 `auth-profiles.json`、`models.json`）。
- 用 `--dev` profile 让 OpenClaw 的 **dev 配置**写到 `~/.openclaw-dev/openclaw.json`（dev 端口默认 19001）。

### 为什么要隔离 `OPENCLAW_AGENT_DIR`

这不是“必须”，但对学习/调试很友好：

- **安全试错**：调试时你会频繁跑 `onboard`、`models set`、改配置、重启 gateway；隔离后就算写坏了，直接删掉该目录重来，不会影响你原本能用的环境。
- **分层更清晰**：`openclaw.json` 是“配置层”，`auth-profiles.json` / `models.json` 更像“运行数据层”。隔离 `OPENCLAW_AGENT_DIR` 等于给运行数据一个明确边界。
- **多套实验并行**：你可以同时做“本地 Ollama / 云模型 / 风险工具测试”多套实验，互不污染，只要切不同的 `OPENCLAW_AGENT_DIR`。

### `--dev` profile 的作用是什么

`--dev` 会把 OpenClaw 切到一套“开发默认值”，主要是：

- **把开发配置与日常配置分开**：dev 配置默认写入 `~/.openclaw-dev/openclaw.json`，避免污染默认的 `~/.openclaw/`。
- **避免端口冲突**：dev gateway 默认用 19001（而常规默认端口通常是 18789），更适合你本机反复启停调试。
  - 在源码调试场景里，`pnpm gateway:dev` 会配合 dev profile 使用。

## 1) 前置检查：Ollama 必须可访问

确认 Ollama 在跑（必要时 `ollama serve`），并验证 API 可达：

```bash
curl -fsS "http://127.0.0.1:11434/api/tags"
```

如果你没看到任何模型，请先 `ollama pull <model>` 拉一个（例如 `ollama pull qwen2.5-coder:7b`）。

## 2) 安装依赖（仓库根目录）

```bash
pnpm install
```

## 3) 设置隔离环境变量（推荐原样复制）

```bash
export OPENCLAW_AGENT_DIR="$HOME/.openclaw-dev-agent"
export OLLAMA_API_KEY="ollama-local"
```

说明：

- `OPENCLAW_AGENT_DIR`：隔离源码调试用 agent 数据（不会污染你原本的环境）。
- `OLLAMA_API_KEY`：任意值即可，它在 OpenClaw 里主要用于“启用/探测/配置标记”；本机 Ollama 通常不强制真实 key。

## 4) 用源码启动 gateway（dev 模式）

```bash
pnpm gateway:dev
```

这会启动 dev gateway（默认 `ws://127.0.0.1:19001`），并跳过消息渠道（更适合专注调试模型/工具链）。

## 5) 让 dev profile 使用 Ollama（两种方式，选一种）

### 方式 A：non-interactive onboarding 写入 dev 配置（推荐）

用向导把 Ollama provider 写进 dev 配置，并选一个你本机已有的模型作为默认模型：

```bash
pnpm openclaw --dev onboard --non-interactive \
  --auth-choice ollama \
  --custom-model-id "qwen2.5-coder:7b" \
  --accept-risk
```

如果它提示 gateway 健康检查失败（通常是“没在跑 gateway”或 token 变化导致的短暂不一致），按提示：

- 先启动 `pnpm gateway:dev` 再重跑这条命令，或
- 在你明确只想写配置时加 `--skip-health`。

然后确认模型可见并设置默认：

```bash
pnpm openclaw --dev models list
pnpm openclaw --dev models set ollama/qwen2.5-coder:7b
```

### 方式 B：显式配置（适合你要强控模型列表/参数）

把 `models.providers.ollama` 显式写入配置时，务必注意：

- `baseUrl` 用 `http://127.0.0.1:11434`（不要加 `/v1`）
- `api` 设为 `"ollama"`（走 native `/api/chat`）

> 显式配置会跳过“自动发现模型”，你需要自己维护 models 列表/元信息。

## 6) 验证：真正调用一次 Ollama（推荐 probe）

比 `models list` 更硬核的验证：会实际发起一次最小推理调用。

```bash
pnpm openclaw --dev models status \
  --probe \
  --probe-provider ollama \
  --probe-timeout 15000 \
  --probe-concurrency 1 \
  --probe-max-tokens 8
```

看到 `Auth probes` 里对应 `ollama/<model>` 是 `ok`，就说明链路打通。

## 7) 断点/学习调试入口（建议从这里看）

- **请求发送 / 流式解析 / tool calling 拼装**：`src/agents/ollama-stream.ts`（`createOllamaStreamFn()`）
- **模型发现与 contextWindow 探测**：`src/agents/ollama-models.ts`（`fetchOllamaModels()` / `queryOllamaContextWindow()`）
- **向导写配置 / 拉模型逻辑**：`src/plugins/provider-ollama-setup.ts`

## 8) 常见坑

- **不要用 `http://127.0.0.1:11434/v1`**：那是 OpenAI 兼容模式，容易出现 tool calling/流式不可靠的问题。请用 Ollama native 根地址 `http://127.0.0.1:11434`。
