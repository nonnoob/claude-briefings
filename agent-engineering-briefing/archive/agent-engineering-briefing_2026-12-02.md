# 🛠️ AI Agent 工程简报 · 2026-12-02

> 覆盖窗口：2026-12-01 10:07 UTC 至 2026-12-02 10:07 UTC（常规）

今日要闻：Claude Code v2.1.334 把 1M 上下文模型的 auto-compact 默认阈值从 1M 降到约 400K，长会话的上下文管理行为随之改变。

## 开发者工具与工作流

- Claude Code 发布 v2.1.334：1M 上下文模型 auto-compact 默认阈值降至约 400K（可用 `/autocompact 1M` 恢复）、`/model` 列表超 25 项时带搜索框、云端定时任务支持单次与自定义 cron、本地 /code-review 同时读取上层目录的 REVIEW.md，并修复 Code Mode 子 agent 10 分钟卡死与 worktree 起始分支错误。升级后长会话压缩更早触发，依赖完整 1M 窗口的工作流需显式调回；REVIEW.md 可按目录分层放审查规则。来源：Claude Code Changelog (X) https://x.com/ClaudeCodeLog/status/2127893013254844850
- Claude Code v2.1.334 为 Bedrock 等提供方新增缓存断点：在 `--system-prompt` 中写入 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__`，其前的固定文本单独成缓存前缀；另加强账号邮箱校验（拒绝 git 邮箱作客户端标识）。自建网关或走 Bedrock 时，把静态提示词放边界之前能提高缓存命中、降低成本。来源：Classmethod https://dev.classmethod.jp/en/articles/20261202-cc-updates-v2-1-334/
- 【续报】Codex rust-v0.173.0 稳定版发布：默认共享 MCP 连接并兼容要求 `initialize` 为首个请求的旧本地服务器、同步命令与 MCP 工具 hook 可设为失败即阻断（PreToolUse 检查失败则不执行工具）、管理员可禁用 daemon 自动与手动更新、自动发现配置服务器发布的 OAuth 端点；说明未提及 Pierre Code Storage 集成。hook 失败即阻断与 Claude Code 的 `onFailure: "block"` 趋同，安全类 hook 可按同一思路跨工具编写。来源：OpenAI Codex GitHub Releases https://github.com/openai/codex/releases/tag/rust-v0.173.0
