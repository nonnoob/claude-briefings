# 🛠️ AI Agent 工程简报 · 2026-12-07

> 覆盖窗口：2026-12-06 10:06 UTC 至 2026-12-07 10:06 UTC（常规）

今日要闻：有工程师发文指出长会话中的"上下文腐烂"会让 agent 丢失约束，建议用小型 scout agent 只取回相关知识。

## Prompt 与 Context 工程

- 【单源】一篇工程师博文（经 dailyai.report 转述，原文未核）提出长会话里模型会逐渐忘记早先约束（context rot），建议派小型"scout"子 agent 只检索并回传相关知识，而不是把全部资料塞进主上下文；值得在设计长任务 agent 时试用，把检索与主推理拆开。（发布时间未确认）来源：dailyai.report https://dailyai.report/story/41561046-c385-41e2-999c-d91682f67f21
