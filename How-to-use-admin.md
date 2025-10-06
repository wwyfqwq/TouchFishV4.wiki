Welcome to TouchFish wiki!\
*本页面编辑者：Piaoztsdy,编辑时间：2025/10/05 14:47开始*

[备用链接](https://www.piaoztsdy.cn/2025/10/05/TouchFish-Admin-%E5%B8%AE%E5%8A%A9/)

# Touchfish 管理员端使用指南
> v2.0.0 版本中，更新了文件收发功能，会出现兼容性问题。server 也无法完全规避此现象。因此，这里建议各位在主聊天室中，如果无法确定机房中所有人均使用 v2.0.0，[禁止文件传输功能](https://github.com/2044-space-elevator/TouchFish/wiki/How-to-use-chat#如何禁止文件传输功能)。（详见server页面）
## Getting started
首先，你需要现有一个 TouchFish 服务端，戳这条：[TouchFish 服务端使用方法](https://github.com/2044-space-elevator/TouchFish/wiki/How-to-use-chat)，我们默认你已经完全掌握了使用方法，以下是教程。
### 1. 打开管理员功能
使用命令：
```
admin on
```

### 2. 添加管理员
可以打开管理员平台，但是这个时候启动 admin(.exe) 还是不行的，我们需要将管理员 IP 添加到管理员 IP 列表。
> **Pro Tip**: 可以使用命令 `search online` 来查看在线人员的 IP
然后使用命令
```
admin add <添加的 IP> <可以添加多个 IP> <跟前面的字一样> <...>
```
即可添加为管理员。

### 3. 移除管理员
如果想要移除某 IP 的管理员权限，请使用
```
admin remove <移除的 IP> <可以添加多个 IP> <跟前面的字一样> <...>
```
就可以移除这些入的管理员权限。

## 服务端命令
[看这个wiki](https://github.com/2044-space-elevator/TouchFish/wiki/How-to-use-chat)

这里除了`help`被干成了废物，`flush`没用，没有`admin`以外，其他都是同样的操作方法。

命令列表及常用方法 (由Piaoztsdy整理)：
```plain
Commands List:
=====================================================
accept  ban        cmd     exit   help    req     set
admin   broadcast  enable  flush  reject  search

Usage:
=====================================================
- ban
  - ban words <word1> <word2> ... <wordn>
  封禁词语
  - ban ip <ip1> <ip2> ... <ipn>
  封禁IP
  - ban length <max_length>
  拒绝分发长度大于 max_length 的内容
- req
  (self)
  查看请求加入聊天室的队列
- exit
  (self)
  exit the program
- enable
  - enable words <word1> <word2> ... <wordn>
  解禁词语
  - enable ip <ip1> <ip2> ... <ipn>
  解禁IP
- flush
  (self)
  将buf中的数据输出到 log.txt
- broadcast
  - broadcast <msg>
  向所有在线用户广播消息
- set
  - set EAP on/off
  开启/关闭准许后进入
  - set SEM on/off
  开启/关闭进入后提示
  - set ARO on/off
  开启/关闭收发消息时删去离线接口（建议开启）
- accept & reject
  - accept/reject <rid1> <rid2> ... <ridn>
  允许这些请求 ID 进入聊天室，搭配 req 指令使用。
```