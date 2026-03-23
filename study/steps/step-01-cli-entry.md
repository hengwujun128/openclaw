# Step 01：CLI 入口与命令路由（从 openclaw 到具体 command）

## 目标

- 你能回答：**我在终端输入 `openclaw xxx` 后，代码从哪里开始执行？如何路由到具体命令实现？**
- 你能在调试器里从入口一路单步走到某个子命令的 action（例如 `agent`）。

## 预计时间

- 40–90 分钟

## 关键结论（先记住）

- 源码调试时，入口通常是：`node scripts/run-node.mjs ...`
- CLI 主流程核心：`src/entry.ts` → `src/cli/run-main.ts`

## 动手：用一个命令走完整个 CLI 路由

### 1) 启动方式（推荐）

```bash
node scripts/run-node.mjs -- agent --message "hi" --thinking low
```

### 2) 断点建议（按顺序下）

1. `src/entry.ts`：确认你进入了 CLI 启动流程（并观察它做的环境初始化）
2. `src/cli/run-main.ts`：在 `program.parseAsync(...)` 前后下断点（这里会解析 argv 并分发命令）
3. `src/cli/program.ts`（或 `src/cli/program/*`）：找到 `agent` 子命令注册处，确认 action 对应哪个实现

你在 `run-main.ts` 里要特别关注：

- `parseCliProfileArgs(...)`：是否启用了 `--dev` profile（影响配置路径与端口）
- `applyCliProfileEnv(...)`：哪些环境变量被自动填入（`OPENCLAW_STATE_DIR`、`OPENCLAW_CONFIG_PATH` 等）

## 你应该观察到的调用链（高层）

```text
scripts/run-node.mjs
  →（编译/重启管理）→ dist/entry.js（或直接 ts runtime）
    → src/entry.ts
      → src/cli/run-main.ts
        → buildProgram() / program.parseAsync()
          → 具体命令的 action（例如 agent）
```

> 注意：发布版本的 `openclaw.mjs` 会检查 Node 版本并加载 `dist/entry.*`，源码学习阶段先用 `scripts/run-node.mjs` 更顺。

## 常见问题（小白最容易卡住）

### Q1：为什么我下了断点，没命中？

- 你可能跑的是 **已构建的 dist**，但断点下在 src；或者反过来。\n- 优先用 `node scripts/run-node.mjs -- ...` 跑，确保进入源码开发入口。

### Q2：我想知道某个命令的“真正业务逻辑”在哪里？

- `src/cli/` 负责“命令行外壳”（注册、解析参数、help、调用）\n- `src/commands/` 更接近“把事情做完”的业务逻辑（例如 models、onboard、doctor 等）\n

## 延伸阅读

- CLI vs commands 的解释：`study/02-what-is-openclaw.md`
- 上手命令集合：`study/05-hands-on.md`
