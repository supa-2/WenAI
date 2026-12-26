# WenAI

[**下载 Windows x64 便携版**](https://github.com/supa-2/WenAI/releases/latest/download/WenAI.zip) · [校验值](https://github.com/supa-2/WenAI/releases/latest/download/WenAI.zip.sha256) · [版本记录](https://github.com/supa-2/WenAI/releases)

WenAI 用于在 Windows 上连接闻道服务，支持 Codex 桌面版和命令行。

## 安装与升级

1. 下载 `WenAI.zip`，完整解压到独立文件夹。保留同目录的 `WebView2Loader.dll` 和 `LICENSE`。系统需有 Microsoft Edge WebView2 运行时。
2. 如已在使用旧版，先等待请求结束、断开连接并从托盘退出。
3. 运行 `WenAI.exe`，点击「一键连接」。首次使用需要闻道 API Key。切换连接后请重启 Codex 或新开会话。

在「设置 → 关于 WenAI」可以手动检查更新。程序不会自动安装或重启。

## 文件校验

当前便携版未做 Windows 代码签名。下载 ZIP 和同版本的 SHA-256 校验文件后，在下载目录打开 PowerShell。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\WenAI.zip).Hash -eq (Get-Content -Raw .\WenAI.zip.sha256).Split(' ')[0]
```

结果为 `True` 表示校验值一致。请下载 Release 中的 `WenAI.zip`，GitHub 自动生成的 Source code 压缩包仅包含此仓库的说明文件。

## 数据与许可

连接期间，模型请求中的代码和上下文会发送到闻道服务。服务端按账号组执行请求规则，命中时可能记录账号、密钥编号及脱敏文本片段。请勿提交无权分享的内容。密钥保存在 Windows 凭据管理器中。

本仓库用于分发 Windows 客户端。WenAI 基于 [CC Switch](https://github.com/farion1231/cc-switch) 修改，原作者为 Jason Young，MIT 许可全文随客户端分发。
