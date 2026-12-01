# 🛠️ AI Agent 工程简报 · 2026-12-01

> 覆盖窗口：2026-11-30 10:07 UTC 至 2026-12-01 10:07 UTC（常规）

今日要闻：Claude Code v2.1.333 发布，/code-review 可读取仓库根 REVIEW.md，同时 --allowedTools/--tools 解析变更可能让现有 CI 脚本启动即失败。

## 开发者工具与工作流

- Claude Code v2.1.333（11-30，共 268 项变更）：本地 /code-review 遵循默认分支根目录 REVIEW.md，workflow 可单独停止某个 agent 而其余继续，/plugin 新增 Built-in 标签，并扩展 mod API（session/HTTP/OTel 等）；另有可能破坏现有用法的变更：--allowedTools/--tools 须以单个值传入（如 "Read,Edit,Write"），压缩后不再重新附带上传文件与已存工具结果，SDK 会话在宿主退出且无子 agent 时终止后台命令（可设 CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0 退出）。值得关注：把团队审查规范写进 REVIEW.md 即可约束本地审查，升级前先检查 CI 里的工具列表传参方式。来源：claudeupdates.dev https://www.claudeupdates.dev/version/2.1.333
- 【续报】Claude Code v2.1.333 变更日志仍未见 settings.local.json 密钥脱敏与剥离模型上下文邮箱两项，相关事件继续等待 v2.1.334+。来源：claudeupdates.dev https://www.claudeupdates.dev/version/2.1.333

## 案例与最佳实践复盘

- 【单源】Anthropic 工程师 Anmol Tukrel 在面向约千名创始人的演讲中给出构建 eval 的五点建议：用 /claude-api build-eval 与 hillclimb 两个 skill 生成并逐步优化评估、按结果（数据库/文件状态）而非 agent 自述打分、优先代码校验并配清晰 rubric、分设能力与回归两套评测、同时衡量成本与延迟。值得关注：可直接套用"能力评测达标后转入回归集"的分层做法；消息出自第三方转述，演讲日期与场合未确认。来源：Sulat https://news.sulat.com/2026/12/01/anthropic-evals-talk/
