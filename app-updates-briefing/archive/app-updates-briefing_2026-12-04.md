# 🛠️ 开发工具更新周报 · 2026-12-04

> 覆盖窗口：2026-11-27 至 2026-12-04（常规）

今日要闻：VS Code 1.149 于 12-02 发布，新增内置 PDF 预览与 WebAssembly 加速语法高亮（实验）。

## VSCode 更新

- VS Code 1.149 稳定版（12-02）发布：内置只读 PDF 预览（搜索/缩放/大纲）、实验性 WASM 版 TextMate 高亮（多数语言快 2–3 倍）、实验性 GPU 渲染、Model Routers 可视化编辑器（预览）、Dev Containers 内 Agent 会话可用 Git 凭据与 SSH/GPG agent。来源：Visual Studio Code https://code.visualstudio.com/updates/v1_149
- 【续报】1.149 重申 Local harness 已弃用、2027 年 2 月移除，未见新增迁移工具或日期调整。来源：Visual Studio Magazine https://visualstudiomagazine.com/blogs/release-radar/2026/12/vs-code-1-149-adds-pdf-preview-faster-highlighting-and-model-router-tools.aspx

## Claude App 更新

- Claude Code v2.1.333（11-30）：本地 /code-review 遵循仓库默认分支根 REVIEW.md，可单独停止工作流中的某个 agent，大幅扩展 mod API，并修复 Linux 大量文件增删时内存与 CPU 飙升。来源：GitHub Releases https://github.com/anthropics/claude-code/releases
- Claude Code v2.1.334（12-01）：/model 超过 25 个模型时提供搜索框，Windows Arm 支持 /desktop，新增 claude gateway --check config 配置校验，修复拒绝关闭 thinking 的模型请求失败。来源：GitHub Releases https://github.com/anthropics/claude-code/releases
- Claude Code v2.1.335（12-03）：claude mcp add --web 可把远程 MCP 服务添加为 claude.ai 连接器，新增 Interrupt hook 事件与 /claude-api harness-audit，修复 5 分钟寿命 MCP OAuth 令牌每次请求都刷新的问题。来源：GitHub Releases https://github.com/anthropics/claude-code/releases
- Claude Code v2.1.336（12-03）：组织托管设置可含 hooks 与状态栏，新增 Bedrock/Mantle/Google Cloud/Foundry 的 Base URL 支持与 allowedAdminConsoleOrgUUIDs，修复超大 diff 卡死与部分 HTTP MCP 服务 25 秒加载延迟。来源：GitHub Releases https://github.com/anthropics/claude-code/releases
- 【续报】Opus 4.8 fast mode 已于 11-30 按预告移除，请求 speed 为 fast 将报错，Anthropic 建议去掉该参数或迁移到 Opus 5.5；GitHub Copilot 同日下线 Opus 4.8 (fast)。来源：ai-tldr https://ai-tldr.dev/releases/anthropic-opus-4-8-fast-mode-removed/
- Anthropic 发布首个 Apple Watch 版 Claude（12-01，随 iPhone 应用更新），支持语音模式与切换模型。来源：9to5Mac https://9to5mac.com/2026/12/01/anthropic-just-released-the-first-claude-app-for-apple-watch
- 【续报】【单源】Claude Personal Finance Beta 扩展至全部美国 Pro/Max/Ultra 用户（12-03）。来源：Crypto Briefing https://cryptobriefing.com/anthropic-claude-personal-finance-beta-expands
- 【单源】Claude Projects 以 Beta 形式进入 Team/Enterprise 方案（11-30），支持跨 web/桌面/移动共享项目上下文的并行线程；Managed Agents 于 12-02 以 Beta 登陆 Amazon Bedrock，由 AWS 负责运维、计费与 IAM。来源：Releasebot https://releasebot.io/updates/anthropic

## 生态与社区动向

- 【续报】Skills over MCP：Claude Code v2.1.335 随版本继续补强 MCP 接入（远程 MCP 一键加为 claude.ai 连接器），VS Code 自 1.147 起已默认支持，两端已对齐。来源：AI Agent News https://aiagentnews.io/stories/claude-code-v2-1-335-adds-remote-mcp-server-command-and-interrupt-hook-event
