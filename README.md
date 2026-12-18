# Vela · Windows x64

EricStudio 开发的中文桌面终端，内嵌 Vela Shell，支持多标签、分屏、数据透镜、管道试跑和可选 AI 助手。

**[下载最新 Vela.exe](https://github.com/Eric-lab-cpu/Vela-Releases/releases/latest/download/Vela.exe)** · [查看版本记录](https://github.com/Eric-lab-cpu/Vela-Releases/releases)

## 第一次使用

需要 Windows x64、.NET Framework 4.8 和 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。将单个 EXE 保存到自己有写入权限的目录。F1 搜索命令，F2 检查命令，Ctrl+Shift+K 打开管道试跑。

当前为 EricStudio **自签名测试版**，Windows 默认不信任该证书。请核对来源与发布摘要，无需向系统导入根证书。自签名证书的 SHA-256 指纹为 `27AAD89695E905E1B17157899A63464FD4FFF2949D6916258957A2289622721C`。仅凭同一站点提供的哈希无法独立证明发布者身份。

## 更新

首次启用请使用 1.6.1 或更高版本。1.5.0 及更早版本需要手动下载一次新版，1.6.0 若无法连接也请手动升级。普通会话默认每天检查一次 GitHub Releases。设置中可关闭自动检查，也可手动检查。检查过程无需登录，不上传终端内容或 AI 对话。GitHub 会收到正常的网络请求。

有更新时点击“下载更新”，核对说明，保存工作并关闭其他 Vela 窗口后选择“重启并安装”。确认后当前窗口的会话会结束。更新会验证签名清单、文件大小、SHA-256、版本和证书。独立安装的 vesh.exe 不会被替换。启动超时会保留旧版本备份，请按提示核对。

这里仅提供桌面版发行文件和更新说明。update.json 为客户端验证签名所需的清单，无需手动下载。第三方组件声明随程序内嵌，首次启动释放到本地运行目录。

Copyright © 2026 EricStudio. All rights reserved.
