# 个人 AI 记忆与经验总索引（MEMORY）

## 核心偏好
- **沟通与文档**：聚焦整体框架、方向、功能范围与实际使用体验；禁止复杂术语和过度冗长的底层细节；保持冷静、客观、简练。
- **PPT 汇报**：先定唯一核心结论与不可调换的叙事线；标题用判断句；版式留白克制，拒绝满屏卡片与廉价渐变。
- **版本与记录**：每次重要代码或功能修改后，同步更新项目说明文档并递增版本号。

## 高频踩坑
- **只改提示词不跑测评**：系统提示词或规则改动后，必须用代表性样本实测验证，避免引发连锁回归。
- **多通道重复数据导致反馈震荡**：云端自动对账若存在重复副本，必须做防翻转保护，避免污染分类学习库。

## 近期重点经验与架构沉淀（第二类精选）
- [企业 AI 落地的八层架构与测评](./lessons/enterprise-ai-8-layer-architecture.md) — 从模型接入到权限、护栏、成本路由与改动前测评的完整对照清单
- [本地知识库路线对比：SAG2 vs WeKnora](./lessons/local-kb-sag2-vs-weknora.md) — 纯关键词轻量方案与混合检索+权限管理方案的选型边界
- [本地文档解析备选：PaddleOCR-VL-1.8 评估](./lessons/paddleocr-vl-1.8-doc-parsing.md) — 轻量开源解析模型的能力亮点与评论区实测局限
- [减少 AI Agent 浪费 Token 的 4 个插件](./lessons/ai-agent-token-saving-plugins.md) — 写前查复用（Ponytail）与项目图谱化（Graphify）的省额度思路
- [微信本地只读接入方案：wechat-readonly-mcp](./lessons/wechat-readonly-mcp-notes.md) — 纯本地只读解码微信 4.x 聊天/语音/截图的未来接入备选
