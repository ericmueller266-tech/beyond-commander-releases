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

## 常用功能

| 功能 | 使用方式 |
| --- | --- |
| 工作区 | 集中管理多个浏览器窗口和 Signal 账号，按分组切换并查看未读提醒 |
| 聊天翻译 | 翻译聊天气泡和输入内容，设置翻译快捷键，发送前核对原文和译文 |
| 客户跟进 | 在会话中查看跟进记录与常用回复 |
| Signal 桌面端 | 使用本机官方客户端，支持桌面快捷方式、未读预览和聊天记录导出 |
| 工具栏 | 右键取消固定，在「更多」里重新固定。全部固定后，「更多」自动隐藏 |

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