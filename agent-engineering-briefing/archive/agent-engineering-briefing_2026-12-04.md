# 🛠️ AI Agent 工程简报 · 2026-12-04

> 覆盖窗口：2026-12-03 10:07 UTC 至 2026-12-04 10:07 UTC（常规）

今日要闻：Codex 0.174.0 发布，云端会话（codex --cloud）与本地/云端任务合并视图（Agent Command Center）上线，本地与云端 agent 工作流开始统一。

## Agent/Skill 设计模式

- Salesforce 发布 Agent Identity（每个 agent 拥有独立身份与按开关授权的细粒度权限，例如可读账户、起草邮件但需用户审核才能发送）和 Agent Memory（把 agent、员工、客户交互中产生的新信息沉淀为跨 agent 共享记忆），并预告可跨平台共享的"context packs"（开发中，未 GA）。落地提示：给 agent 设计"独立身份 + 动作级权限 + 发送前人工审核"与"跨会话共享记忆"时可参照这套边界划分。来源：SiliconANGLE https://siliconangle.com/2026/12/03/salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory

## Prompt 与 Context 工程

- 【单源】一篇 DEV Community 实践帖称，在生产邮件回复 agent 中，把历史先蒸馏为约 4,700 token 的结构化事实，效果优于直接塞入 37,000 token 的原始历史与 JSON。落地提示：长上下文场景可先加一层"事实抽取"再喂给 agent，但这是个人单例，需用自己的 eval 验证。来源：DEV Community https://dev.to/yzh317179958/context-engineering-for-ai-agents-distil-facts-first-k3l

## 开发者工具与工作流

- Codex rust-v0.174.0 稳定版：新增 `codex --cloud` / `codex resume --cloud` 云端会话、本地与云端任务同屏的 Agent Command Center、可选推理摘要档位（Auto/Concise/Detailed/None）、Vertex AI 与自定义网关引导，修复 codex exec 未遵守已配置审批及只读限制恢复后丢失的问题。落地提示：用 codex exec 做无人值守流水线的团队应升级以获得审批与只读沙箱的正确性。来源：GitHub openai/codex https://github.com/openai/codex/releases/tag/rust-v0.174.0
- Claude Code v2.1.336：企业管理控制台可下发 hooks 与状态栏，支持为 Bedrock、Foundry 等配置 base URL，状态栏用量百分比改按 auto-compact 窗口计算，新增 CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS 让无人值守重试在用量上限处停止等待，`claude plugin validate` 对含 bin/ 目录的插件告警（--strict 下失败）。落地提示：发布插件前跑一遍 validate；无人值守任务可用新环境变量避免卡死在限额上。来源：Claude Code Changelog（X） https://x.com/ClaudeCodeLog/status/2128589424736731315
