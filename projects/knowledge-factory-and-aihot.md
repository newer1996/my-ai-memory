# Knowledge Factory（知识工厂）与 AIHOT（Thermal 情报站）

## 1. 项目定位与当前运行架构
两者均作为 WSL2 用户级 `systemd` 服务常驻运行在 `/home/dtdl-thermal/services/aiapp/`：
- **AIHOT（端口 3000）**：Thermal 行业资讯采集、精选、热点事件排行、日报与只读 MCP（`/api/mcp`）服务；模型分析对接本机 Copilot API（`gpt-6-luna`）。
- **Knowledge Factory（端口 8765）**：知识入库、自动评分、去重与分拣工厂（独立 Redis `6385` + PostgreSQL 16 + MinerU `8001` 解析 + 每日备份定时器 `factory-backup.timer`）。

## 2. 核心设计决策
- **评分体系升级（KGS-V2）**：正式启用 `direct` 模式与 V2 门槛（`admission=72`、`thermal=71`、`weknora=91`），升级时严格保留历史原始分数，不做破坏性覆盖。
- **人机分工原则（双向钢人论证沉淀）**：
  - 正常流程全自动跑完，**只在必须由人做决定的例外时找人**；
  - 界面只聚焦回答三件事：工厂是否在正常工作、有哪些待人决定的例外、有哪些值得读的高价值知识。
- **研究层分阶段演进**：Phase 1 已验收封存，Phase 2 严格按架构不变量推进（范围外不擅自扩展新服务，遇到真实数据或破坏性风险立即暂停确认）。

## 3. 高频踩坑与注意边界
- **WeKnora 自动投递开关**：Knowledge Factory 向 WeKnora 自动投递需在 WSL `.env` 中配置专用 `WEKNORA_API_KEY` 与 `WEKNORA_KNOWLEDGE_BASE_ID` 后再开启。
- **8765 局域网访问失效**：若出现 `Connection refused`，多为 Windows `iphlpsvc` 端口代理未监听，管理员运行 `D:\AIapp\deployment\enable-lan.ps1 -RefreshOnly` 即可恢复。
