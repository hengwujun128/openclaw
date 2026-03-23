# Step 03：Gateway 启动与 WebSocket（最重要的常驻进程）

## 目标

- 你能回答：**Gateway 是如何启动的？监听什么地址/端口？谁会连它？**
- 你能在调试器里看到 Gateway 进入 listen，并理解 dev 模式和普通模式的区别。

## 预计时间

- 45–120 分钟

## 动手：用 dev 模式启动（推荐）

源码调试常用：

```bash
pnpm gateway:dev
```

它会做几件对学习很友好的事：

- 使用 dev profile（默认端口 19001）
- 跳过消息渠道（`OPENCLAW_SKIP_CHANNELS=1`），避免你先被 Telegram/Discord 等配置卡住
- 你可以专注理解 Gateway 本体和 agent/tool 调用链

## 断点建议（按顺序）

1. `src/cli/gateway-cli/dev.ts`：dev 启动的入口（你看到的 `pnpm gateway:dev` 最终会走到这里）
2. `src/cli/gateway-cli/run.ts`：普通 `openclaw gateway run` 的入口（了解生产运行更需要它）
3. `src/gateway/server.impl.ts`：Gateway server 监听与 handler wiring（你要命中的“listen”位置）

## 你应该搞清楚的 3 件事（80/20）

1. **Gateway 是控制面**：CLI / Web 控制台 / Mac App 等都会通过 WebSocket 连到它\n2. **Channels 通常由 Gateway 进程加载**：它们把“平台消息”转成内部事件交给 Router\n3. **dev profile vs default profile**：\n - dev 配置通常在 `~/.openclaw-dev/openclaw.json`\n - dev 端口默认 19001（更方便本地反复启动调试）\n

## 实用练习：确认 Gateway 真的在跑

开另一个终端，跑：\n

```bash
pnpm openclaw --dev gateway status --deep
```

如果你用的不是 dev profile，把 `--dev` 去掉即可。\n

## 延伸阅读

- 架构总览：`study/03-core-architecture.md`\n- 消息完整生命周期（Gateway 如何把消息交给 Agent）：`study/04-message-flow.md`\n
