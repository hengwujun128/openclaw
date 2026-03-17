# 延后专题：ACP 与 Gateway 协议

**ACP**（Agent Communication Protocol）在 OpenClaw 语境下常指：与「外部 Agent 或 ACP 客户端」的通信约定；而 **Gateway 协议** 指客户端/Node 与 Gateway 之间的 WebSocket 约定。

## Gateway WebSocket 协议要点

- 传输：WebSocket，文本帧，JSON。
- 首帧必须是 **connect** 请求；可先收到 `connect.challenge` 再带签名/token 连接。
- 之后：请求 `{ type: "req", id, method, params }` → 响应 `{ type: "res", id, ok, payload|error }`；服务端推送 `{ type: "event", event, payload }`。
- 客户端需声明 **role**（如 `operator`、`node`）、**scopes**、可选 **caps/commands**；Node 配对后带 token。

## 代码与文档

- 协议实现与校验：Gateway 服务端在 `src/gateway/`；帧处理、connect、method 路由等。
- 官方文档：[Gateway protocol](https://docs.openclaw.ai/gateway/protocol)、[Gateway architecture](https://docs.openclaw.ai/gateway/index)。

适合在需要写自定义客户端、Node 或对接外部 Agent 时再深入。
