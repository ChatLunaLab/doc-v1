# URL 请求

此工具为模型提供了 HTTP GET 和 POST 请求的能力。

## 配置

- 参考 [介绍](https://v1.chatluna.chat/guide/model-plugin-system/introduction.md) 中的配置方法，启用 `plugin-common` 插件。
- 按照下图配置在 `plugin-common` 插件中启用 `request` 功能。

![image](https://v1.chatluna.chat/images/image-37.png)

## 测试

将当前房间设置为 Agent 模式，即可询问模型请求某个 API。当模型回复的内容包含 API 响应式时，说明网络请求工具配置成功。

例如:

**User** chatluna.chat.text 请求 https://v2.jokeapi.dev/joke/Any 给我讲个笑话

 

**Bot** {  
    tool: 'requests\_get',  
    arg: '{"input":"https://v2.jokeapi.dev/joke/Any"}'  
}

 

**Bot** Why did the programmer jump on the table? Because debug was on his screen.
