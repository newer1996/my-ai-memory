# 工作站 AI 基础设施与模型网关（Workstation Infra）

## 1. 项目定位与当前运行架构
- **运行模式**：Windows 宿主机（运行 `Ollama`、`xhs2me`）+ WSL2 `Ubuntu-24.04` 原生 `systemd`（无 Docker），局域网出口 IP `10.119.42.53`。
- **核心在线服务**：
  - **Copilot API（4141）**：模型与预算网关（`aiapp@copilot.service`），统一对外提供 OpenAI 与 Anthropic 兼容接口，按 Source Key 追踪额度。
  - **WeKnora（8081）**：团队知识库与 MCP 检索服务（Nginx + `weknora.service` + DocReader + PostgreSQL + Redis + Neo4j）。
  - **MinerU（8000 / 8001）**：本地文档解析服务（8001 供 WeKnora 与 Knowledge Factory 兼容调用）。
  - **MarkItDown（8004）** & **Scrapling MCP（8003）**：文件转 Markdown 与网页抓取支撑。
  - **Ollama（11434）**：Windows 原生推理与向量服务（`bge-m3` 供知识库检索）。

## 2. 核心设计决策
- **Reranker 独立轻量部署**：Ollama 原生不提供标准 `/v1/rerank` 接口，因此在 WSL 独立虚拟环境使用 FastAPI + Transformers（FP16）部署 `BAAI/bge-reranker-v2-m3` 对接 WeKnora，兼顾显存余量。
- **团队模型全局化但不改默认计费模型**：在 WeKnora 中把本地 Ollama 模型、云端模型与 Reranker 设为平台“内置模型”供全员免配即用，但保持默认不走高价云端模型，防止账单失控。

## 3. 高频踩坑与根治方案
1. **改了 Windows 代码但线上没变化**
   - **根因**：`D:\AIapp\` 大多是源码归档，实际运行目录在 WSL `/home/dtdl-thermal/services/aiapp/`。
   - **解法**：构建后必须同步到 WSL 运行目录并重启对应 systemd 服务；同时移除 Copilot API Dashboard 静态资源的永久内存缓存。
2. **Copilot API 偶发 `HTTP 401: IDE token expired`**
   - **根因**：内存里的短期会话令牌偶发过期，底层的 `~/.local/share/copilot-api/github_token` 依然有效。
   - **解法**：不要急着重新设备码登录，也不要直接 `kill` 后用临时终端启动；直接通过 systemd 重启 `aiapp@copilot.service` 即可自动刷新。若 `systemctl --user` 报 bus 断开，先以 root 重启 `user-runtime-dir@1000.service` 和 `user@1000.service`。
3. **新增模型后 Dashboard 费用缺失**
   - **根因**：旧预算账本不会自动补齐新模型的官方价格。
   - **解法**：启动初始化账本时自动补齐缺失的官方价格，且不覆盖已有自定义价格。
4. **WeKnora 问答卡顿**
   - **根因**：Ollama 显存被后台文档优化/并发任务占满，或检索链路上某个外部模型超时。
   - **解法**：排查 Ollama 显存与并发队列，必要时用 Langfuse 追踪检索/重排/生成各阶段耗时。

## 4. 日常维护速查
- 查看用户级服务：`wsl -d Ubuntu-24.04 -u dtdl-thermal --exec systemctl --user list-units "aiapp*"`
- 查看系统级服务：`wsl -d Ubuntu-24.04 -- systemctl list-units "weknora*" "mineru*" nginx postgresql@16-main`
- 重启模型网关：`wsl -d Ubuntu-24.04 -u dtdl-thermal --exec systemctl --user restart aiapp@copilot.service`
- 刷新局域网端口转发（管理员 PowerShell）：`D:\AIapp\deployment\enable-lan.ps1 -FirewallProfile Public -RefreshOnly`
