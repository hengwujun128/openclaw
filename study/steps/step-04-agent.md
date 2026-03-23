# Step 04：Agent 与 Pi 对话循环（从一条消息到一条回复）

## 目标

- 你能回答：**`openclaw agent --message \"hi\"` 的代码从哪开始？如何调用模型与 tools？**
- 你能在调试器里看到：组 prompt → 调 LLM →（可选）tool calling → 生成最终回复。

## 预计时间

- 60–150 分钟

## 动手：跑一次最小 Agent 调用

最简单的命令（不需要 Channel）：\n

```bash
pnpm openclaw agent --message "hi" --thinking low
```

如果你想强制使用 dev profile：\n

```bash
pnpm openclaw --dev agent --message "hi" --thinking low
```

> 如果你要走本地 Ollama，请先按 `study/08-local-ollama-dev.md` 配好，然后再跑这条命令。

## 断点建议（按“越核心越靠前”）

1. `src/commands/agent*`：找到 `agent` 命令的 action，观察它如何构造一次 run\n2. `src/agents/pi-embedded-runner/`：嵌入式 Pi 的运行入口（session 创建、attempt、重试/超时等）\n3. `src/agents/model-auth.ts`：模型的认证/Key 解析（本地 provider 也会过这里）\n4. `src/agents/*stream*.ts`：流式输出与 tool calling 适配（不同 provider 不同实现）\n
   你单步时要特别观察这些“状态”：

- 当前使用的 modelRef（例如 `ollama/qwen2.5-coder:7b`）\n- 当前 sessionId / session 文件路径\n- tools 列表是否被注入（以及哪些工具会真的执行副作用）\n

## 小白理解 Pi 的最短模型（80/20）

把 Pi 想象成一个循环：\n

1. 把历史消息 + system prompt + tools 组装成一次模型调用\n2) LLM 返回：\n - 直接给最终文本，或者\n - 给 tool calls（要你执行工具）\n3) 执行工具，把结果当作“tool result message”再喂回 LLM\n4) LLM 给最终文本 → 输出/回写\n

## 延伸阅读

- Agent 深入：`study/07-agent-deep-dive.md`\n- 消息流里“执行 Agent”的位置：`study/04-message-flow.md`\n
