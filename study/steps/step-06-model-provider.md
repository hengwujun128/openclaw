# Step 06：模型与 Provider（以本地 Ollama 为例）

## 目标

- 你能回答：**OpenClaw 如何选择模型？Provider 如何被调用？本地 Ollama 的请求是怎么发出去的？**
- 你能在断点里看到一次真实的 `/api/chat` 请求（Ollama native API）。

## 预计时间

- 45–150 分钟

## 前置（推荐）

先把本地 Ollama 源码调试跑通：`study/08-local-ollama-dev.md`\n
你至少需要：\n

- Ollama 可访问：`curl http://127.0.0.1:11434/api/tags`\n- OpenClaw 能看到 `ollama/<model>`：`pnpm openclaw --dev models list`\n

## 动手：发一条消息并追到 `/api/chat`

（你可以先开着 `pnpm gateway:dev`）\n
然后在另一个终端：\n

```bash
pnpm openclaw --dev agent --message "hi" --thinking low
```

## 断点建议（按关键性排序）

1. `src/agents/model-selection.ts`：模型 ref 解析（`provider/model`）与默认模型选择\n2. `src/agents/model-auth.ts`：provider auth 解析（本地 provider 会走“synthetic local key/marker”逻辑）\n3. `src/agents/ollama-stream.ts`：\n+ - `createOllamaStreamFn(...)`\n+ - `resolveOllamaChatUrl(...)`（你会看到它拼出 `http://127.0.0.1:11434/api/chat`）\n4. `src/agents/ollama-models.ts`：模型发现与 contextWindow 探测（`/api/tags`、`/api/show`）\n

## 你要特别避免的坑（很重要）

- **不要把 baseUrl 写成 `http://127.0.0.1:11434/v1`**。\n OpenClaw 对 Ollama 推荐走 native API；`/v1` 是 OpenAI 兼容层，工具调用与流式可能不可靠。\n

## 延伸阅读

- 本地 Ollama 源码调试完整步骤：`study/08-local-ollama-dev.md`\n- 官方 provider 文档（Ollama）：`docs/providers/ollama.md`\n- 模型提供商概览：`docs/concepts/model-providers.md`\n
