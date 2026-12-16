# 番茄聊天室

番茄聊天室 Windows x64 版的程序下载、发布记录与更新文件。

当前软件版本：**v1.2.1**。发布标签 `release-001` 和内部发布编号 `build: 1` 用于管理下载文件，与软件界面版本分别管理。

## 下载

- [下载 TomatoChat.exe](https://github.com/TT-101-k/TomatoChat-Updates/releases/latest/download/TomatoChat.exe)
- [查看全部发布记录](https://github.com/TT-101-k/TomatoChat-Updates/releases)
- [下载文件校验信息](https://github.com/TT-101-k/TomatoChat-Updates/releases/latest/download/SHA256SUMS.txt)

## 使用

在 Windows x64 上打开程序。一个窗口建房，其余成员填写房主的局域网 IPv4 和相同端口后加入；每个房间最多 16 人（含房主）。

首次打开时，昵称默认为“番茄”、IP 为 `127.0.0.1`、端口为 `48726`，均可修改。之后自动恢复上次填写的有效信息。

支持中文、Emoji、图片和 GIF，支持拖入与剪贴板图片发送、在线成员列表、一分钟内撤回，以及可缩放的大图预览。最小化后可使用番茄悬浮窗查看未读状态。

连接信息保存在当前 Windows 用户的 `%LOCALAPPDATA%\TomatoChat\connection-settings.txt`。聊天文字和图片只在本次会话中缓存；手动另存的图片保留在所选位置。

该版本用于可信局域网，房间通信不加密。

## 更新文件

后续客户端接入的固定更新信息地址：

```text
https://github.com/TT-101-k/TomatoChat-Updates/releases/latest/download/update.json
```

`update.json` 提供软件版本、内部发布编号、程序下载地址、大小、SHA-256 和发布说明地址；程序地址指向具体发布，避免不同批次的下载文件混用。

当前 v1.2.1 客户端尚未包含“检查更新”功能，现阶段请从发布页下载程序。此仓库先提供文件发布与下载入口。

## 发布

准备测试通过的程序、`update.json`、`SHA256SUMS.txt` 和更新日志后，创建新的 Release，上传全部附件，再发布并设为最新。

软件版本由维护者明确决定是否递增；同一界面版本下重新发布时，使用新的发布标签与内部发布编号。
