# 延后专题：Plugin SDK

插件（Plugin/Extension）用于扩展 OpenClaw：新 Channel、新工具、Provider、hooks、HTTP 路由、CLI 子命令等。核心通过 **Plugin SDK** 与 Gateway 交互。

## 要点

- 插件与 Gateway **同进程** 运行，无独立沙箱；加载后与核心代码同一信任边界。
- 发现与启用：通过 manifest（`openclaw.plugin.json`）、配置路径、workspace 等发现；由核心决定是否启用、是否独占某槽位（如 memory）。
- 运行时：通过 jiti 加载插件模块，调用 `register(api)` 向中央 registry 注册能力。
- 安装：`openclaw plugins install @openclaw/<name>`（仅支持 npm 包名 + 可选精确版本或 dist-tag）。

## 代码与文档

- **SDK 与类型**：`src/plugin-sdk/`
- **插件实现示例**：`extensions/` 下各子目录
- **官方文档**：[Plugins](https://docs.openclaw.ai/tools/plugin)、[Plugin SDK refactor](https://docs.openclaw.ai/refactor/plugin-sdk)（若存在）

适合在掌握 Gateway、Channel、Agent 之后，再学插件开发与扩展机制。
