# 系统命令

ChatLuna 中还包含其他的二级指令，用于辅助管理。

## 重启 ChatLuna

重启 ChatLuna 插件。遇到任何毛病，可以先重启一下。

以下为命令格式:

```powershell
chatluna.restart
```

以下为例子:

**User** chatluna.restart

 

**Bot** 已成功重启 ChatLuna。

## 重置 Chatluna

重置 ChatLuna 插件，清除所有数据。

**警告**

此命令需要被执行者最低 3 级权限。

以下为命令格式:

```powershell
chatluna.wipe
```

以下为例子:

**User** chatluna.wipe

 

**Bot** 您接下来将要操作的是清除 ChatLuna 的全部相关数据!这些数据包括:  
1\. 所有会话数据  
2\. 其他缓存在数据库的数据  
3\. 本地向量数据库的相关数据  
请输入下列算式的结果以确认删除:11-241。

 

**User** \-230

 

**Bot** 已删除相关数据,即将重启完成更改。
