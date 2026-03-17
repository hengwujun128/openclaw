# Git 同步工作流：学习时保持与官方同步

本文档说明如何 clone OpenClaw 用于学习，在本地加注释、做实验的同时，随时拉取官方最新代码并清晰对比差异。

## 目标

- 自由在本地加注释、编辑、实验，不影响官方仓库。
- 随时同步官方 `main` 的最新提交。
- 能清楚看到「官方更新了哪些」「我本地多了哪些改动」。

## 两种方式概览

| 方式                   | 适用情况                           | 官方代码从哪拉               | 学习分支备份到哪               |
| ---------------------- | ---------------------------------- | ---------------------------- | ------------------------------ |
| **A：直接 clone 官方** | 已直接 clone 官方仓库，没有 Fork   | `origin`（就是官方）         | 仅本地，或自建一个 remote 推送 |
| **B：Fork 后 clone**   | 希望把 study 分支推到自己的 GitHub | `upstream`（另加的官方远程） | `origin`（你的 Fork）          |

- **main**：本地用来跟踪「官方最新」的分支，作为 rebase 基础。
- **study**：你的学习分支，所有注释、实验都在这里，不要直接在 `main` 上改。

---

## 方式 A：直接 clone 官方仓库（无 Fork）

适合你已经执行过 `git clone https://github.com/openclaw/openclaw.git` 的情况。

### 初次设置步骤

1. **确认当前 remote**

   ```bash
   git remote -v
   # origin  https://github.com/openclaw/openclaw.git (fetch) (push)
   ```

   此时 `origin` 就是官方，**不要向 origin 推送**（你没有写权限）。

2. **创建学习分支**

   ```bash
   git checkout -b study
   ```

   之后所有加注释、改代码的实验都在 `study` 上做，不要直接在 `main` 上改。

3. **（可选）备份 study 到自己的仓库**  
   若希望把 `study` 推到 GitHub 备份，在 GitHub 上新建一个空仓库（如 `my-openclaw-study`），然后：
   ```bash
   git remote add my-backup https://github.com/你的用户名/my-openclaw-study.git
   git push -u my-backup study
   ```
   之后同步并 rebase 后若要再推送：`git push my-backup study --force-with-lease`。

---

## 方式 B：Fork 后 clone 自己的 Fork

适合你希望「origin 就是自己 Fork、官方用 upstream」的经典三角工作流。

```
官方 upstream (openclaw/openclaw)
        ↓  git fetch upstream
你的 origin (your-github/openclaw)
        ↓  git push origin
本地 clone  ─── study 分支 (注释/实验)
              ── main 分支 (镜像官方)
```

### 初次设置步骤

1. 在 GitHub 上 Fork 官方仓库 → 得到 `https://github.com/你的用户名/openclaw`
2. Clone **你自己的 Fork**（不要 clone 官方）：
   ```bash
   git clone https://github.com/你的用户名/openclaw.git
   cd openclaw
   ```
3. 添加官方为 upstream：
   ```bash
   git remote add upstream https://github.com/openclaw/openclaw.git
   ```
4. 创建学习分支：
   ```bash
   git checkout -b study
   ```

## 日常同步官方更新

当官方仓库有新的提交时，按你用的方式选一套执行即可。

**方式 A（直接 clone 官方，origin 就是官方）：**

```bash
git fetch origin
git checkout main
git merge origin/main
git checkout study
git rebase main
```

**方式 B（Fork 后 clone，upstream 是官方）：**

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main    # 可选：同步到你 Fork 的 main
git checkout study
git rebase main
```

这样你的 `study` 分支始终基于官方最新代码，你之前的注释/改动会「挪」到最新提交之上。若 rebase 时出现冲突，解决冲突后执行 `git rebase --continue`，解决不了可 `git rebase --abort` 暂时取消。

## 对比「官方 vs 本地」的差异

比较前先拉取：方式 A 执行 `git fetch origin`，方式 B 执行 `git fetch upstream`。

| 需求                            | 方式 A（origin 即官方）                      | 方式 B（upstream 即官方）                      |
| ------------------------------- | -------------------------------------------- | ---------------------------------------------- |
| 看官方最近 20 条提交            | `git log origin/main --oneline -20`          | `git log upstream/main --oneline -20`          |
| 看本地 study 比官方多了哪些提交 | `git log origin/main..study --oneline`       | `git log upstream/main..study --oneline`       |
| 看官方比本地 main 多了哪些提交  | `git log main..origin/main --oneline`        | `git log main..upstream/main --oneline`        |
| 看当前分支相对官方的文件差异    | `git diff origin/main -- src/`               | `git diff upstream/main -- src/`               |
| 只看某文件差异                  | `git diff origin/main -- src/cli/program.ts` | `git diff upstream/main -- src/cli/program.ts` |

## 注意事项

1. **直接 clone 官方时不要向 origin 推送**  
   `origin` 就是官方仓库，你没有写权限。若备份 study，请自建 remote（如 `my-backup`）并推送到自己的仓库。

2. **方式 B 不要向 upstream 推送**  
   `git push upstream` 会失败，所有 push 只到 `origin`（你的 Fork）。

3. **study 分支 rebase 后若已推过，需 force push**  
   rebase 会改写历史，同步后若要把 study 推回自己的远程：

   ```bash
   git push <你的远程名> study --force-with-lease
   ```

   `--force-with-lease` 比 `--force` 更安全。

4. **冲突时先保证 main 干净**  
   在 `git rebase main` 时若冲突太多，可以先把当前 study 的改动存起来，再 rebase：

   ```bash
   git stash push -m "study WIP"
   git rebase main
   git stash pop
   ```

   然后再解决冲突。

5. **多设备学习**  
   方式 A：每台机器各自 clone 官方、建 study，或把 study 推到同一自建仓库再各台 pull。方式 B：多台电脑都 clone 同一 Fork，各自建 study 分支，按同样流程 fetch upstream、merge 到 main、rebase 到各自分支即可。

## 使用场景速查

| 场景                                | 方式 A（直接 clone 官方）                                                                                   | 方式 B（Fork 后 clone）                                       |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| 初次设置                            | 已 clone 官方 → 直接 `git checkout -b study`                                                                | Fork → clone 自己的 Fork → add upstream → 新建 study          |
| 官方有更新，拉最新                  | `git fetch origin` → `checkout main` → `merge origin/main` → `checkout study` → `rebase main`               | `git fetch upstream` → 同上，把 origin 换成 upstream          |
| 看官方最近提交                      | `git fetch origin` 后 `git log origin/main --oneline -20`                                                   | `git fetch upstream` 后 `git log upstream/main --oneline -20` |
| 看自己在 study 上的改动（相对官方） | `git diff origin/main` 或 `git log origin/main..study`                                                      | `git diff upstream/main` 或 `git log upstream/main..study`    |
| 备份 study 到 GitHub                | 自建仓库后 `git remote add my-backup <url>`，`git push my-backup study`（rebase 后用 `--force-with-lease`） | `git push origin study`（rebase 后用 `--force-with-lease`）   |

下一步可阅读 [02-what-is-openclaw.md](02-what-is-openclaw.md) 了解项目全貌与术语。
