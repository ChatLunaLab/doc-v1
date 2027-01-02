# 总览

基于 Koishi 和 LangChain 强大的 API。ChatLuna 提供了一套强大简洁的 API，帮助各位开发者基于 ChatLuna 开发自己的插件。

这里包含了官方或者社区，个人开发者维护的与 ChatLuna 相关的插件。

**提示**

ChatLuna 插件同时也是 Koishi 插件。

## 聊天模式 /  Agent 模式工具

为 ChatLuna 提供其他聊天模式或 Agent 模式可用工具的插件。

- [koishi-plugin-chatluna-service-search](https://v1.chatluna.chat/ecosystem/plugin/search-service.md): 搜索服务插件，为 ChatLuna 提供浏览聊天模式和网页搜索能力（工具）。
- [koishi-plugin-chatluna-plugin-common](https://v1.chatluna.chat/ecosystem/plugin/common.md): ChatLuna Agent 模式的基础工具合集。提供文件浏览，画图等工具。
- [koishi-plugin-chatluna-long-memory](https://v1.chatluna.chat/ecosystem/plugin/long-term-memory.md): ChatLuna 长期记忆插件。提供基于向量数据库的长期记忆能力。
- [koishi-plugin-chatluna-agent](https://v1.chatluna.chat/ecosystem/plugin/extension-agent.md): ChatLuna Agent 扩展框架。提供 MCP、Skills、Computer、Sub-Agent、Trigger 和工具权限管理能力。
- [koishi-plugin-chatluna-multimodal-service](https://v1.chatluna.chat/ecosystem/plugin/multimodal-service.md): ChatLuna 多模态服务插件。提供上下文图像/语音描述、GIF 处理与 `read_files` 文件读取工具。

## 回复渲染器

为 ChatLuna 提供其他回复渲染的能力的插件。

- [koishi-plugin-chatluna-image-renderer](https://v1.chatluna.chat/ecosystem/renderer/image.md): ChatLuna 的图片渲染器。

## 能力扩展

为 ChatLuna 扩展提供某些能力的插件。

- [koishi-plugin-chatluna-knowledge](https://v1.chatluna.chat/ecosystem/extension/knowledge.md): ChatLuna 知识库实现。对聊天模式和浏览模式提供知识库支持。
- [koishi-plugin-chatluna-character-card](https://v1.chatluna.chat/ecosystem/extension/character-card.md): 让 ChatLuna 兼容加载 SillyTavern 的角色卡。

## 娱乐插件

基于 ChatLuna 实现的一些偏娱乐向，工具向的插件。

- [koishi-plugin-chatluna-group-analysis](https://v1.chatluna.chat/ecosystem/fun/group-analysis.md): ChatLuna 群聊分析插件。
- [koishi-plugin-chatluna-smash-or-pass-ai](https://v1.chatluna.chat/ecosystem/fun/smash-or-pass.md): 此插件提供了基于大语言模型的图片评价和判断功能。

## 其他插件

基于 ChatLuna API 的其他插件。

- [koishi-plugin-chatluna-character](https://v1.chatluna.chat/ecosystem/other/character.md): 让大语言模型进行角色扮演，伪装成群友。
- [koishi-plugin-chatluna-translator](https://v1.chatluna.chat/ecosystem/other/translator.md): 由 ChatLuna 中的大语言模型驱动提供的翻译服务。
- [koishi-plugin-chatluna-preset-market](https://v1.chatluna.chat/ecosystem/other/preset-market.md): 为 ChatLuna 提供一站式预设仓库服务搜索，下载的插件。

## 非官方插件

其他非 ChatLuna 官方维护的，但使用了或者扩展了 ChatLuna 能力的 Koishi 插件。

**提示**

这里应该有一个列表，但是还没有人 PR 呢...

## 其他资源

其他 ChatLuna 相关的资源。

- [ChatLuna 插件开发指南](https://v1.chatluna.chat/development/getting-started.md): 为 ChatLuna 开发插件的指南。
- [ChatLuna 预设编辑器](https://preset.chatluna.chat): ChatLuna 预设编辑器。编辑你自己的预设！也可以浏览他人的预设。
