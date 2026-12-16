# 番茄聊天室

番茄聊天室 Windows x64 版的程序下载、发布记录与更新文件。
当前版本：**v1.2.2**，内部发布编号 **3**，发布标签 `release-003`。

## 下载

- [下载 TomatoChat.exe](https://github.com/TT-101-k/TomatoChat-Updates/releases/latest/download/TomatoChat.exe)
- [查看发布记录与更新日志](https://github.com/TT-101-k/TomatoChat-Updates/releases)
- [下载文件校验信息](https://github.com/TT-101-k/TomatoChat-Updates/releases/latest/download/SHA256SUMS.txt)

## 使用

在 Windows x64 上打开程序。一个窗口建房，其余成员填写房主的局域网 IPv4 和相同端口后加入；每个房间最多 16 人（含房主）。

首次打开时，昵称默认为“番茄”、IP 为 `127.0.0.1`、端口为 `48726`，均可修改。之后自动恢复上次填写的有效信息。

支持中文、Emoji、图片和 GIF、拖入与剪贴板图片发送、在线成员列表、一分钟内撤回、大图缩放，以及带未读提示的番茄悬浮窗。

连接信息保存在当前 Windows 用户的 `%LOCALAPPDATA%\TomatoChat\connection-settings.txt`。聊天文字和图片只在本次会话中缓存；手动另存的图片保留在所选位置。

该版本用于可信局域网，房间通信不加密。

## 在线更新

从 v1.2.2 起，点击标题旁的“检查更新”，即可查看更新内容、下载进度，并在确认后更新重启。临时更新助手自动生成，无需用户另放一个助手文件。

内部发布编号 3 修复了“检查更新”按钮看不见的问题，界面版本仍为 v1.2.2。使用此前 v1.2.2 且看不到按钮的用户，可先手动下载本次修复版。

更新信息固定入口：

```text
https://github.com/TT-101-k/TomatoChat-Updates/releases/latest/download/update.json
```

客户端通过 HTTPS 获取信息，验证 `update.sig` 发布签名，并检查程序哈希、大小、内置版本与发布编号。下载文件指向具体发布标签，避免混用批次。

确认更新会退出当前房间；昵称、IP 和端口配置继续保留。若还有其他同路径聊天窗口，请先退出它们。替换失败或新版启动失败时保留或恢复原程序。

旧 v1.2.1 首次需手动下载 v1.2.2，之后即可使用软件内更新。

## 发布管理

每次发布上传五个公开附件：`TomatoChat.exe`、`update.json`、`update.sig`、`SHA256SUMS.txt`、`CHANGELOG.md`，完成后将 Release 设为最新。

软件界面版本仅在维护者明确要求时递增；内部发布编号用于识别同一界面版本下的新构建。
