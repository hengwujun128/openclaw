# Step 00：环境与第一次断点

## 目标

- 你能把项目跑起来，并在调试器里命中第一个断点（不是“看日志”，而是“单步走代码”）。

## 预计时间

- 30–60 分钟（取决于环境与首次依赖安装/构建）

## 前置条件

- Node 22+（仓库要求）
- pnpm
- 建议 VS Code / Cursor

## 动手操作

### 1) 安装依赖

在仓库根目录：

```bash
pnpm install
```

### 2) 构建一次（建议）

```bash
pnpm build
```

### 3) 先跑一个“最短命令”验证环境

```bash
pnpm openclaw --help
```

### 4) 配置调试器（推荐两种入口）

#### 方案 A：调试 CLI（最通用）

用 node 启动：

```bash
node scripts/run-node.mjs -- help
```

> 你也可以改成：`node scripts/run-node.mjs --dev models list`，方便配合 dev profile。

#### 方案 B：调试一次 Agent 调用（能更快看到核心逻辑）

```bash
pnpm openclaw agent --message "hi" --thinking low
```

如果你要走本地 Ollama，先看 `study/08-local-ollama-dev.md` 把环境设好，再用同样命令发一条消息。

## 建议断点位置（按命中概率排序）

1. `src/entry.ts`（进程入口，负责初始化环境并进入 CLI 主流程）
2. `src/cli/run-main.ts`（CLI argv 解析、profile/env 应用、program parse）

你命中断点后，做两件事：

- 看清楚当前 `argv`（你到底在跑哪个命令）
- 看清楚当前环境（尤其是 `OPENCLAW_PROFILE`、`OPENCLAW_CONFIG_PATH`、`OPENCLAW_AGENT_DIR`）

## 你应该搞清楚的 3 个关键事实（80/20）

1. `pnpm openclaw ...` 实际是跑 `node scripts/run-node.mjs ...`（源码开发入口）
2. `openclaw.mjs` 是发布后的 wrapper（跑 `dist/entry.*`），源码调试优先用 `scripts/run-node.mjs`
3. `--dev` 会切到 dev profile（默认把配置放到 `~/.openclaw-dev/openclaw.json`，端口 19001）

## 延伸阅读

- Git 工作流（如何和 upstream 同步）：`study/01-git-workflow.md`
- 项目全貌与术语：`study/02-what-is-openclaw.md`
- 本地 Ollama 源码调试：`study/08-local-ollama-dev.md`
