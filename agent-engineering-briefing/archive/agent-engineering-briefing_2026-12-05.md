# 🛠️ AI Agent 工程简报 · 2026-12-05

> 覆盖窗口：2026-12-04 10:07 UTC 至 2026-12-05 10:06 UTC（常规）

今日要闻：Claude Code v2.1.337 让 skill 可在云端/桌面后台运行，并且 `claude -p`/SDK 在 auto 模式无法核查动作时改为退出码 1，CI 脚本需留意。

## 开发者工具与工作流

- Claude Code v2.1.337：skill 可在 Desktop、云端与 Remote Control 中后台运行（frontmatter 配置）、终端 `/plugin install` 支持 git 地址一步安装并启用、hook 收到的 MCP 服务器信息新增 `built_in` 字段、修复压缩后 git 分支丢失并降低内存占用；`claude -p`/SDK 在 auto 模式无法核查动作时现在报错退出码 1（可设 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 关闭）。长耗时 skill 可挂后台跑，CI 里用 `-p` 的脚本升级前先评估这条行为变更。来源：ClaudeCodeLog（X） https://x.com/ClaudeCodeLog/status/2128938020690645469
- 【单源】Copilot CLI v1.0.118：工具调用连续段默认折叠为单行（Ctrl+O 切换视图）、新增 `COPILOTALLOWPROCESSSPAWN=0` 禁止运行时派生子进程（含 shell 与 Git）、`/after` `/every` `/loop` 支持自然语言调度；需要锁死 agent 执行面的场景可直接用该开关。消息出自第三方聚合 AGI Hunt，其 -0 至 -2 预发布已于 11-28 报过，正式版日期各源不一（发布时间未确认）。来源：AGI Hunt https://agihunt.info/en/p/1a2319d501d90223d895bde1f50
