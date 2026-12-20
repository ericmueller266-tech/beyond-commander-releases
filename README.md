# 出海指挥舱

Windows 10 / 11 · 64 位 · 简体中文

把多个聊天账号放进一个窗口，在左侧切换账号、查看未读消息。收到外文时，可以对照原文看译文。回复时，先把中文翻成对方的语言，核对后再发送。

**[⬇ 下载最新版安装包](https://github.com/ericmueller266-tech/beyond-commander-releases/releases/latest/download/BeyondCommander-Setup.exe)**　　[历史版本](https://github.com/ericmueller266-tech/beyond-commander-releases/releases)　　[SHA-256 校验文件](https://github.com/ericmueller266-tech/beyond-commander-releases/releases/latest/download/installer-sha256.txt)

> **出海指挥舱免费使用。** 选用第三方付费翻译或 AI 服务时，费用由服务商按你的账号用量收取。
>
> 出海指挥舱由「超越3」独立制作。欢迎反馈使用中遇到的问题，恕不提供售后服务。

## 安装与升级

1. 使用 Windows 10 或 11 的 64 位系统，下载 `BeyondCommander-Setup.exe`。安装包未进行数字签名，请先核对文件校验值。
2. 双击安装包。默认安装到当前用户目录，无需管理员权限。如缺少运行环境，可安装 [Microsoft Edge WebView2 运行库](https://developer.microsoft.com/microsoft-edge/webview2/)。
3. 首次打开若提示授权，请按激活页说明操作。不要公开机器码或授权码。
4. **已有旧版**可在程序中点「检查更新」，下载完成后选择「现在安装」或「稍后安装」。更新前请保存草稿并备份重要资料。手动更新时，选原安装目录覆盖安装即可，无需先卸载。

## 账号和聊天

- **多账号工作区**　支持 Chrome 分身、AdsPower、比特浏览器和 Signal 多开。账号可以分组，点击新消息通知可跳到对应窗口。只需要多开的窗口，可以单独开启绿色模式，关闭翻译等辅助功能。
- **聊天网站**　支持 WhatsApp、Messenger、Facebook 消息、Instagram 私信、Google Voice、TextNow、Snapchat 网页版和 POF。各网站可用的翻译、转写和跟进功能有所不同。
- **客户跟进**　在会话旁查看备注、标签、跟进状态和常用回复。可以给不同窗口设置时区，联系客户前先看对方的当地时间。
- **语音和视频**　在 WhatsApp 等支持的网站上，先播放一下消息，等内容加载后点「转写」，再翻译文字。
- **工作区设置**　支持锁屏、资料加密备份、流畅与省电模式。可以自定义侧栏按钮、壁纸和桌宠。

## 翻译怎么用

1. **选通道**　在「设置 → 翻译设置」里统一设置多个窗口的通道、语言和语气。可选微软、谷歌、DeepL，也可以填写自己的 AI 密钥或配置自定义接口。想在本机翻译，可先联网下载腾讯混元（Hy-MT2）模型，下载完成后可离线翻译。
2. **看双语气泡**　原文和译文对照显示。网页和 Signal 切换目标语言时，当前气泡会自动重译。只换翻译通道时，已有译文会保留。群聊翻译可单独关闭。
3. **核对后发送**　输入中文后，用快捷键翻译，再回翻成中文检查意思。开启发送前检查后，输入框里还有中文或译文尚未核对时，程序会提醒你。发现翻译不准，可以用「修正并记住」保存常用说法。

## Signal 使用提示

- **选择使用方式**　在账号面板管理多个账号。可以把官方桌面客户端嵌入指挥舱，也可以通过本机网页桥在浏览器里使用。
- **更新后恢复账号**　更新时，指挥舱会尝试重新打开之前运行的账号。网页端启动需要一点时间。若账号没有恢复，请打开 Signal 账号面板查看状态并重试。
- **查看和导出消息**　未打开网页端时，也能从桌面端已显示的会话查看未读预览。导出长对话时可以切到其他 Windows 程序，切换 Signal 会话或账号会取消导出。已删除、已过期和阅后即焚的内容不会导出。
- **管理本地资料**　各账号会定期清理较早的本地译文，重新查看时可能需要再次翻译。迁移存储目录前请备份资料，迁移完成后再启动账号或修改设置。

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