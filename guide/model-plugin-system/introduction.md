# Agent 工具

Agent 工具是 ChatLuna 的核心功能之一，专为 Agent 模式设计。开发者可以创建并注册自定义工具到 ChatLuna 中，让模型能够在 Agent 模式下调用这些工具，大幅扩展模型的能力。

## 配置

前往 Koishi 的插件市场，搜索 `chatluna-plugin-common`，并安装。

此插件需要进行一些配置后才能使用。

你可以在下面的介绍中选择你喜欢的模型工具，按照其介绍进行配置。

**提示**

建议在主插件中开启 [`showThoughtMessage`](https://v1.chatluna.chat/guide/useful-configurations.html#showThoughtMessage) 选项。可以让 Agent在调用工具时，显示调用过程。

## 可用工具

目前 ChatLuna 支持以下的模型工具：

- [MCP 支持](https://v1.chatluna.chat/guide/model-plugin-system/mcp.md)
- [联网搜索](https://v1.chatluna.chat/guide/model-plugin-system/web-search.md)
- [网页浏览](https://v1.chatluna.chat/guide/model-plugin-system/web-browser.md)
- [URL 请求](https://v1.chatluna.chat/guide/model-plugin-system/specify-api-request.md)
- [OpenAPI 请求](https://v1.chatluna.chat/guide/model-plugin-system/request-web.md)
- [文件读写](https://v1.chatluna.chat/guide/model-plugin-system/file-io.md)
- [Koishi 命令执行](https://v1.chatluna.chat/guide/model-plugin-system/command-execution.md)
- [定时任务](https://v1.chatluna.chat/guide/model-plugin-system/cron.md)
- [文生图](https://v1.chatluna.chat/guide/model-plugin-system/draw.md)
- [思考工具](https://v1.chatluna.chat/guide/model-plugin-system/thinking.md)
- [TODO 工具](https://v1.chatluna.chat/guide/model-plugin-system/todo.md)
- [群管工具](https://v1.chatluna.chat/guide/model-plugin-system/group.md)
- [主动记忆](https://v1.chatluna.chat/guide/model-plugin-system/active-memory.md)
- [简易音频生成](https://v1.chatluna.chat/guide/model-plugin-system/simple-audio-generation.md)

你可以点击上面的链接查看如何配置相应的模型工具。
