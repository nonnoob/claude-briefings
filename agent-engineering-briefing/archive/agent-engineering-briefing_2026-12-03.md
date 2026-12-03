# 🛠️ AI Agent 工程简报 · 2026-12-03

> 覆盖窗口：2026-12-02 10:07 UTC 至 2026-12-03 10:07 UTC（常规）

今日要闻：Claude Code v2.1.335 新增 `/claude-api harness-audit`，可扫描为旧模型写的 agent harness 并给出 diff 修复建议。

## 开发者工具与工作流

- Claude Code v2.1.335 发布：新增 `/claude-api harness-audit`（查找为旧模型编写的 agent harness 代码并以 diff 提出修复）、`claude mcp add --web`（从终端把远程 MCP 服务器添加为 claude.ai connector，限付费计划）、`/model` `/effort` `/mcp` 等参数 Tab 补全，并修复云端/Remote Control 会话重启后权限提示回复被重复执行的问题。升级模型后可先跑 harness-audit 清理过时的提示词与重试逻辑；发布日期各源在 12-02 与 12-03 之间不一致。来源：Claude Code Changelog (X) https://x.com/ClaudeCodeLog/status/2128285600864252241

## 模型能力与 API 更新

- 【单源】Claude Managed Agents 在 Amazon Bedrock 上线 beta（出自 Releasebot 的 Anthropic 更新聚合，未核官方页）。已在 Bedrock 上的团队可评估把托管 agent 运行时（沙箱、会话）交给平台而非自建 harness。来源：Releasebot https://releasebot.io/updates/anthropic

## 案例与最佳实践复盘

- 【单源】Substack 文章转述 Pragmatic Engineer 对 Anthropic 平台工程团队的访谈：用“环境型 agent”消化运维杂务，后台 QA agent 持续测试生产环境并自动提 bug 修复 PR（二手转述，未核原访谈）。可参考其“常驻后台 agent + 自动开 PR”的分工思路。来源：Substack https://cosmasonyekwelu.substack.com/p/anthropics-engineering-playbook-for
