# 出海指挥舱

Windows 多账号聊天工作台 · 简体中文 · 64 位

**[⬇ 下载最新版安装包](https://github.com/ericmueller266-tech/beyond-commander-releases/releases/latest/download/BeyondCommander-Setup.exe)**　　[更新记录](https://github.com/ericmueller266-tech/beyond-commander-releases/releases)　　[SHA-256 校验文件](https://github.com/ericmueller266-tech/beyond-commander-releases/releases/latest/download/installer-sha256.txt)

> **完全免费，不收取任何费用。**
> 出海指挥舱由「超越3」独立制作。欢迎反馈使用中遇到的问题，恕不提供售后服务。

## 安装与升级

1. 使用 Windows 10 或 11 的 64 位系统，下载 `BeyondCommander-Setup.exe`。安装包未进行数字签名，请先核对文件校验值。
2. 双击安装包。默认安装到当前用户目录，无需管理员权限。如缺少运行环境，可安装 [Microsoft Edge WebView2 运行库](https://developer.microsoft.com/microsoft-edge/webview2/)。
3. 首次打开若提示授权，请按激活页说明操作。不要公开机器码或授权码。
4. 已安装的用户请先备份重要资料，再选择原安装目录覆盖安装，无需先卸载。

## 能做什么

| 功能 | 说明 |
| --- | --- |
| 多开工作区 | 谷歌分身、AdsPower 环境、比特浏览器环境、Signal 账号收进一个窗口，左侧列表切换、分组，显示未读数 |
| 支持的聊天网站 | WhatsApp、Messenger、Facebook 消息、Instagram 私信、Google Voice、TextNow、Snapchat 网页版、POF、Signal |
| 聊天翻译 | 收到的消息自动翻译，输入中文自动译成对方语言，外文也能回翻成中文；支持粤语（香港）和欧洲主流语种 |
| 翻译通道 | 微软、谷歌（免费），本机混元（离线），也能填自己的 AI 密钥；在「设置 → 翻译设置」里可以一次给所有窗口统一通道、语言、语气 |
| 发送前检查 | 防止误发中文，核对原文和译文；支持快捷键翻译；群聊翻译可以单独关闭 |
| 客户跟进 | 在会话旁查看跟进记录、备注和常用回复 |
| 录音转写 | 把语音消息转成文字 |
| Signal | 网页端（在浏览器里用）和桌面端（官方客户端嵌进指挥舱）都能用，支持多开；官方 Signal 自动更新后账号自动恢复，不用重新登录 |
| 绿色模式 | 只要多开、不要翻译等功能的窗口，可以单独设为绿色模式 |
| 其他 | 锁屏、资料加密备份、流畅与省电模式、动态壁纸、侧栏按钮自定义 |

## 下载与使用问题

**如何校验安装包？**
将安装包和校验文件下载到同一文件夹。在该文件夹打开 PowerShell，运行以下命令。显示 `True` 表示安装包与发布文件一致。

```powershell
(Get-FileHash .\BeyondCommander-Setup.exe -Algorithm SHA256).Hash -eq (Get-Content .\installer-sha256.txt -Raw).Trim()
```

**如何获取旧版本？**
在[历史版本](https://github.com/ericmueller266-tech/beyond-commander-releases/releases)中展开对应版本的 Assets，选择 `BeyondCommander-Setup.exe`。请使用同一版本的校验文件。

**如何保护聊天资料？**
复制和导出的文字可能保留在剪贴板历史或同步盘中。反馈问题前请遮挡聊天内容、账号、密钥和二维码。若页面补丁未就绪，请在发送前自行核对输入内容。

本仓库只发布 Windows 正式安装包、校验文件和使用说明。