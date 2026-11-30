# 🛠️ AI Agent 工程简报 · 2026-11-30

> 覆盖窗口：2026-11-29 10:07 UTC 至 2026-11-30 10:07 UTC（常规）

今日要闻：OpenAI Agent Builder 今日正式下线，迁移到 Agents SDK 只是导出代码、并非完整移植，依赖其后端的 ChatKit 应用需自建后端。

## 模型能力与 API 更新

- 【续报】OpenAI Agent Builder 按计划于 11-30 当日下线，增量：ChatKit 与 Agents SDK 保留，但后端跑在 Agent Builder 上的 ChatKit 应用需自托管替代后端（推荐基于 ChatKit Python SDK）；工作流可导出为 Python/TypeScript 的 Agents SDK 代码，但不转换工作流图、不保证行为一致，凭据与连接器需重建；部分场景官方指向 ChatGPT Workspace Agents。迁移后务必重跑评测验证行为，别指望导出即等价（以上均出自第三方解读，未核 OpenAI 官方页）。来源：mlq.ai https://mlq.ai/news/openai-shuts-down-agent-builder-monday-14-months-after-its-agentkit-debut/

## 社区热议与争议

- Simon Willison 11-29 发布其再度做客 Lenny's Podcast 的整理（11-16 录制），回顾过去十二个月编码 agent 普及后软件工程的变化，含"Agents don't have agency"章节。想了解从业者对 agent 自主性与人类责任的最新看法，可直接听该章节。来源：Simon Willison's Weblog https://simonwillison.net/2026/Nov/29/lennys-podcast/
