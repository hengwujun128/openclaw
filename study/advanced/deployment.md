# 延后专题：部署方式

OpenClaw 常见部署形态：本机安装、Docker、VPS/云主机。此处仅作索引，具体以官方文档为准。

## 本机安装

- 推荐：`curl -fsSL https://openclaw.ai/install.sh | bash` 或 npm 全局安装后 `openclaw onboard --install-daemon`。
- 见 [Getting Started](https://docs.openclaw.ai/start/getting-started)、[Install](https://docs.openclaw.ai/install)。

## Docker

- **可选**：仅在你需要容器化 Gateway 或做流水线验证时使用。
- 快速：仓库根目录 `./docker-setup.sh`；Compose 与镜像用法见 [Docker](https://docs.openclaw.ai/install/docker)。
- Agent 沙箱可单独用 Docker，不要求整个 Gateway 跑在 Docker 里；见 [Sandboxing](https://docs.openclaw.ai/gateway/sandboxing)。

## VPS / 云主机

- 绑定与防火墙：注意 `gateway.bind`、端口、防火墙规则；远程访问建议 Tailscale/SSH 隧道，见 [Security](https://docs.openclaw.ai/gateway/security)、[Remote](https://docs.openclaw.ai/gateway/remote)。
- 各平台（Fly、GCP、Hetzner、DigitalOcean 等）有单独短文，见 `docs/install/`、`docs/platforms/`。

适合在本地跑通、理解架构后，再按需求选部署方式并查阅对应文档。
