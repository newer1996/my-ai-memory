# 个人 AI 记忆与项目经验总索引（MEMORY）

> 本仓库用于跨电脑共享个人协作偏好、分项目避坑经验与高价值架构选型。遵循「四不留原则」：不留一次性事务、不留过时版本细节、不留重复记录、不留任何密钥隐私。

## 一、核心偏好与跨项目铁律
- **沟通与文档**：聚焦整体框架、方向、功能范围与实际使用体验；禁止复杂术语和过度冗长的底层细节；表达冷静、客观、简练。
- **工程原则**：优先精准完整修改、局部严谨整体轻量；修改功能后同步更新说明文档并递增版本号；重要改动必须实测验证再汇报。
- **PPT 汇报**：先定唯一核心结论与不可调换的叙事线；标题用判断句；留白克制，拒绝满屏卡片与廉价渐变。
- **防回归红线**：改提示词或核心规则前先跑验证；后台服务坚持正规守护进程托管，不用临时终端顶替；不把任何密钥/Token 写入仓库。

## 二、分项目经验与避坑档案（`projects/`）
- [工作站 AI 基础设施与模型网关](./projects/workstation-infra.md) — WSL2 systemd 托管、源码与运行分离陷阱、Copilot API 401 刷新、WeKnora 全局模型与 Rerank、Ollama 显存共处
- [xhs2me 个人信息集散中枢](./projects/xhs2me.md) — 小红书 `xsec_token` 抓取、Windows DPAPI 同用户运行铁律、Power Automate 通道隔离、快照防震荡与零废话结构化
- [WeKnora Drop 知识传输助手](./projects/weknora-drop.md) — Tauri v2 双空间隔离、四维智能筛选与防误杀红线、小白化极简交互
- [数字员工项目（ther_DP & more_DP）](./projects/digital-employees.md) — 共享目录直读根治 413 超限、目录路径自动解析元数据、内部系统登录态复用
- [Knowledge Factory 与 AIHOT 情报站](./projects/knowledge-factory-and-aihot.md) — KGS-V2 评分门槛、人机分工原则、Phase 1/2 演进边界
- [内网效率工具与自动化](./projects/internal-automation.md) — 跨网段局域网桥接、纯黑防锁屏挂机（keepscreen）、定时预约避坑与 `rea` 自动化
- [ThermalDB 向 WeKnora 分类知识库迁移](./projects/thermaldb-weknora-migration.md) — 只读盘点与试点验收、关闭图谱/Wiki 防万级队列拥堵、目录结构无损还原
- [DTP_TA 自动化散热测试与 ThermalDesk](./projects/dtp-ta-thermaldesk.md) — 单机离线三步落地、企业杀软拦截下改免编译 PowerShell 本地启动版
- [挥拍日记微信小程序（wx-badmintion-diary）](./projects/wx-badmintion-diary.md) — 同活动按场地分组、赛后费用分摊与草稿同步、清缓存增量恢复与编码防乱码

## 三、跨项目通用技术选型与方法论（`lessons/`）
- [台式机 CPU 与 SSD 风扇温控曲线设计方法论](./lessons/cpu-ssd-fan-curve-design.md) — 开环响应视角、Nuvoton 环温补偿与单曲线折中、按实测功耗与多盘 MAX 控温
- [轴流风扇叶尖间隙物理账本与内部专利交底书评审方法论](./lessons/axial-fan-tip-clearance-and-patent-idf.md) — 3000 rpm PBT 间隙预算拆解、PBT 局部植丝替代 PPS 破局思路、去 AI 味评审交底书与 Word 落盘避坑
- [企业 AI 落地的八层架构与测评](./lessons/enterprise-ai-8-layer-architecture.md) — 模型接入到权限、护栏、成本路由与改动前测评的完整对照清单
- [本地知识库路线对比：SAG2 vs WeKnora](./lessons/local-kb-sag2-vs-weknora.md) — 轻量关键词方案与混合检索+权限管理方案的选型边界
- [本地文档解析备选：PaddleOCR-VL-1.8 评估](./lessons/paddleocr-vl-1.8-doc-parsing.md) — 轻量开源解析模型的能力亮点与评论区实测局限
- [减少 AI Agent 浪费 Token 的 4 个插件](./lessons/ai-agent-token-saving-plugins.md) — 写前查复用（Ponytail）与项目图谱化（Graphify）的省额度思路
- [微信本地只读接入方案：wechat-readonly-mcp](./lessons/wechat-readonly-mcp-notes.md) — 纯本地只读解码微信 4.x 聊天/语音/截图的未来接入备选

## 四、高频命令速查（`snippets/`）
- [工作站高频运维命令速查](./snippets/workstation-commands.md) — WSL 服务管理、局域网端口转发刷新、xhs2me 扫码与跨机同步命令
