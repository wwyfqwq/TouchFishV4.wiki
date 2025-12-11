Welcome to the TouchFish wiki!\
*本页面编辑者：细数繁星、Piaoztsdy*

# 注意！由于 TouchFish v4 的发布，本协议的部分内容失效，仅作存档。

### 欢迎您使用 TouchFish！

这是本软件的 wiki 章节目录
- 本页
- [如何使用服务端？](https://github.com/2044-space-elevator/TouchFish/wiki/How-to-use-chat)
- [如何使用管理员端？](https://github.com/2044-space-elevator/TouchFish/wiki/How-to-use-admin)

如果加载很慢，或者无法加载，可以尝试访问 wiki 镜像站（By Piaoztsdy）
- [如何使用服务端？](https://www.piaoztsdy.cn/2025/10/05/TouchFish-%E5%B8%AE%E5%8A%A9/)
- [如何使用管理员端？](https://www.piaoztsdy.cn/2025/10/05/TouchFish-Admin-%E5%B8%AE%E5%8A%A9/)

### 使用前的注意事项

有一个尴尬的问题，因为本软件一般都是在机房里用的~~出了机房就用OICQ和Wechat了~~，所以下面是几个注意事项：

> [!WARNING]
> 本文档以下内容针对极域 2016(6.0) 版编写！

你也许已经看到了，没错——极域（~~快骂起来！~~）。

首先，极域会限制你的 U 盘，但是这很轻松就能解决。
1. 先卡出极域的全屏广播，或者是黑屏安静（可以按五下 Shift，然后**依次**按下 Ctrl, Alt, Delete）
2. 打开一个**有管理员权限**的命令行窗口（Windows Vista之前的没有这个问题）
3. 输入下面的命令：
```batch
net stop TDFileFilter
```

现在大家就可以愉快的插 U 盘了。

但是，问题又来了，老师还会限制你的网络啊！这个东西如果你用
```batch
net stop TDNetFilter
```
会发现，无法阻止，所以你需要使用工具。

> **多嘴几句**：\
> 部分机房可以用下面的命令：
```batch
taskkill /f /im MasterHelper.exe && net stop TDNetFilter
```
> 来暂时除去极域的网络限制，但是有一些不行~~比如我们机房~~

当然，这工具不是什么打制石器或者其他的（~~历史学疯了，我不是元谋人~~），你可以使用[这个项目](https://github.com/pztsdy/JiyuNetFilterFilter)

额，先写到这里，明天再写，拜！