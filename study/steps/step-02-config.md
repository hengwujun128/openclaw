# Step 02：配置加载与目录（openclaw.json / models.json / auth-profiles.json）

## 目标

- 你能回答：**配置从哪里读？默认路径是什么？哪些环境变量会改变它？**
- 你能在调试器里跟到一次“配置加载”，并定位到你当前使用的 `openclaw.json`。

## 预计时间

- 40–90 分钟

## 动手：用 `models status` 观察配置与目录

推荐命令（不依赖任何 channel）：

```bash
pnpm openclaw models status
```

如果你要用 dev profile（常用于源码调试 gateway）：

```bash
pnpm openclaw --dev models status
```

## 你需要知道的 4 个路径概念（80/20）

1. **state dir**：OpenClaw 的状态目录根（默认类似 `~/.openclaw/`；dev profile 是 `~/.openclaw-dev/`）
2. **config path**：配置文件（通常是 `<state dir>/openclaw.json`）
3. **agent dir**：agent 私有数据（例如 `auth-profiles.json`、`models.json`），可用 `OPENCLAW_AGENT_DIR` 隔离
4. **workspace**：agent 的工作区（session、文件等可能在这里）

## 断点建议（按顺序）

1. `src/cli/profile.ts`（当你使用 `--dev` 或 `--profile` 时，会在这里应用 profile env）
2. `src/config/paths.ts`（state dir / config path 的推导）
3. `src/config/config.ts`（实际 load/write config 的地方）
4. `src/agents/agent-paths.ts`（`OPENCLAW_AGENT_DIR` 的解析，隔离调试环境很关键）

## 常见的“我改了配置但没生效”原因

- 你实际跑的是 `--dev`，改的是 `~/.openclaw/openclaw.json`，但程序读的是 `~/.openclaw-dev/openclaw.json`
- 你设置了 `OPENCLAW_AGENT_DIR`，但只改了 state dir 里的文件，没有改 agent dir 里的 `models.json`
- 你用的是 `pnpm openclaw`（源码入口）和 `openclaw`（全局安装）混着跑，读了两套不同的配置/版本

## 实用练习：亲手验证“我到底在用哪个配置”

1. 先跑：

```bash
pnpm openclaw --dev models status
```

2. 观察输出里的 `Config` 路径与 `Agent dir` 路径。\n\n3) 然后试着切换：\n\n- 不带 `--dev` 再跑一次\n- 或临时设置 `OPENCLAW_CONFIG_PATH` 指向一个不同文件再跑\n\n你会看到它明显切换了读取位置。\n\n## 延伸阅读

- 上手实践里对配置/目录的说明：`study/05-hands-on.md`
- 如果你要用本地 Ollama 做源码调试：`study/08-local-ollama-dev.md`
