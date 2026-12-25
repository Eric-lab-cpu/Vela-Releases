# Vela · Windows 4.3.0 与 Linux 0.8.0

EricStudio 开发的中文桌面终端。可以直接用 Vela Shell 处理文件、表格和脚本，也可以选择接入模型，逐步审阅项目修复。

| 平台 | 程序与安装包 | 哈希与版本说明 |
| --- | --- | --- |
| Windows x64 | [Vela.exe](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/v4.3.0/Vela.exe) · [独立 vesh.exe](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/v4.3.0/vesh.exe) · [离线 ZIP](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/v4.3.0/Vela-4.3.0-win-x64.zip) | [SHA-256](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/v4.3.0/SHA256SUMS.txt) · [4.3.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/v4.3.0) |
| Linux x64 预览 | [DEB](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.8.0/vela_0.8.0_amd64.deb) · [便携版](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.8.0/Vela-0.8.0-linux-x64.tar.gz) | [SHA-256](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.8.0/Linux-SHA256SUMS.txt) · [0.8.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/linux-v0.8.0) |
| Linux ARM64 预览 | [DEB](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.8.0/vela_0.8.0_arm64.deb) · [便携版](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.8.0/Vela-0.8.0-linux-arm64.tar.gz) | [SHA-256](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.8.0/Linux-SHA256SUMS.txt) · [0.8.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/linux-v0.8.0) |

[Windows 最新稳定版](https://github.com/Eric-lab-cpu/Vela-Releases/releases/latest) · [全部版本](https://github.com/Eric-lab-cpu/Vela-Releases/releases)

## 三个可以立即尝试的操作

- 在 Vela Shell 输入 `最大文件 5 | table name size`，列出占用空间最大的五个文件。
- 输入 `range 1..10 | running-total` 查看累计求和。Windows 可按 Ctrl+Shift+K 分步试跑管道。
- Windows 命令失败后按 Ctrl+Shift+U，核对附件后再发送。使用支持原生工具调用的模型可选择「协作」，逐次确认源码、差异和测试。项目复测需要已配置的 WSL2。建议先提交或备份工作，只对可信项目运行测试。逐文件替换可能留下部分修改，请核对后选择保留或撤销。

软件管理 `pkg` 会显示操作草稿。离线 ZIP 附带签名扩展示例，可在解压目录内运行 `plugin inspect examples/harvest.vela` 查看声明。系统运行时、WSL、包管理器和模型权重需另行准备。

## Windows 脚本、测试与调试

离线 ZIP 自带一个计价模块和两个测试。在解压目录打开 Vela Shell，按顺序试用下面四条命令。

```text
检查脚本 examples/receipt.vesh
脚本 examples/receipt.vesh
测试脚本 examples/receipt.vesh
调试脚本 examples/receipt.vesh
```

调试会停在第一条可执行语句。输入 `break 4`、`continue` 和 `print total`，可看到合计 50。再用 `continue` 完成。输入 `step` 进入函数，`next` 跨过调用，`stack` 查看调用栈，`locals` 查看局部变量名。`break money.vesh:3` 可指定模块中的语句，`delete 4` 取消断点，`quit` 停止。调试器使用标准输入，建议在独立终端运行，避免脚本同时读取输入。断点按文件名和行号匹配，不同目录的同名模块可能同时命中。

模块使用 `import money.vesh as money` 导入。路径相对当前脚本，只允许子目录内的普通 .vesh 文件，顶层只允许定义和导入。函数可用 int、decimal、text、bool 约束参数。`call money.subtotal 12.5 4 into total` 接收 `return` 返回的值。也可用「导入、为、定义、调用、存入、返回、尝试、抛出、捕获、结束」。try / catch 捕获运行错误、显式 throw 和非零命令结果。退出与用户中断仍会结束脚本。

独立程序支持 `--check-script`、`--debug`、`--test` 和 `--format-script`。格式化只向标准输出写入调整了块缩进的脚本。结构检查不会运行脚本中的命令。测试只执行当前脚本中以 `test_` 或 `测试_` 开头的无参函数，每个用例使用独立进程。失败或未发现测试均返回非零状态。脚本、调试和测试以当前用户身份运行，共享磁盘和网络权限，请先审阅脚本及其依赖。

## Windows 命令与诊断

在 Vela Shell 输入 `命令规范 筛选` 查看命令别名、参数、示例和类型提示。`语法树 'seq 5 | sum'` 只解析文字。独立程序提供 `--spec`、`--ast` 和 `--complete`，供编辑器和助手获取同一份信息。类型未确定时标为 dynamic。外部程序和含变量的参数需到执行时再确认。

中文脚本可写 `遍历 数 在 1..5`、`打印 $数`、`结束`，每句占一行。管道试用 `seq 5 | from-lines n | 筛选 n 大于等于 3`。输入 `from-lines 姓名 | select 姓` 后按 Tab 补全字段。

## Windows 类型流与原始字节

`rows --csv --schema 价格:decimal,数量:int 销售.csv | 筛选 数量 大于 0 | sum 价格` 只转换指定字段，文本编号可保留前导零。默认输入为逐行 JSON，也支持 `--tsv`。可选类型有 int、decimal、bool、text、time、bytes 和 json。时间用 ISO 8601，缺省时区按 UTC，字节字段用 Base64。JSON 的 null 保留，缺列或转换失败会报告位置。

以 rows 起始的筛选、选列、截取、跳过、排序、计数和数值聚合可保留进程内类型。sort-by 最多收集十万行。接其他工具时使用逐行 JSON，时间与字节按上面的文本格式传递。`bytes image.png | byte-slice 0 8 | hex` 检查文件头，`bytes image.png | byte-count` 统计大小。原始字节请接二进制工具或写入文件。

## Linux 预览

解压对应便携包后运行 `./Vela` 或 `./vesh`，或在 Debian 系系统安装对应架构的 DEB。桌面端依赖 GTK 3、VTE 2.91、Python 3 和 PyGObject。工作区支持项目索引、补丁草稿、审阅与复测。Linux 撤销快照以用户私有权限保存明文，敏感项目请评估存储风险。通过 `./Vela --check-update` 检查预览更新，下载并核对后手动替换。x64 已在 WSL2 和 WSLg 中测试。ARM64 仅做了 QEMU 命令行抽测。原生设备、系统级安装回退和 ARM64 桌面待验证。

## Windows 第一次使用

需要 Windows x64、.NET Framework 4.8 和 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。将单个 EXE 保存到自己有写入权限的目录。F1 搜索命令，F2 检查命令，Ctrl+Shift+K 打开管道试跑。

当前为 EricStudio **自签名版本**，Windows 默认不信任该证书。请核对来源与发布摘要，无需向系统导入根证书。自签名证书的 SHA-256 指纹为 `27AAD89695E905E1B17157899A63464FD4FFF2949D6916258957A2289622721C`。仅凭同一站点提供的哈希无法独立证明发布者身份。

## 助手与手册

Windows 输入 /kb 查本地语法，/web 预览搜索词、选择服务及来源。助手会提示当前引擎，嵌套或远端会话可手动调整。Vela 内输入 syntax 或 lookup 关键词，查看语法和命令示例。

## 模型连接

如果刷新模型正常，但生成时提示 404，请打开模型连接，勾选兼容切换，选用能聊天的模型，点击「测试生成」。确认 POST 验证成功后点击「应用连接」。兼容切换只对同一 API 前缀下的 Chat Completions 和 Responses 尝试一次，可能产生费用。

## 更新

首次启用请使用 1.6.1 或更高版本。1.5.0 及更早版本需要手动下载一次新版，1.6.0 若无法连接也请手动升级。普通会话默认每天检查一次 GitHub Releases。设置中可关闭自动检查，也可手动检查。检查过程无需登录，不上传终端内容或 AI 对话。GitHub 会收到正常的网络请求。

有更新时点击“下载更新”，核对说明，保存工作并关闭其他 Vela 窗口后选择“重启并安装”。确认后当前窗口的会话会结束。更新会验证签名清单、文件大小、SHA-256、版本和证书。独立安装的 vesh.exe 不会被替换。启动超时会保留旧版本备份，请按提示核对。

Windows 稳定版提供桌面程序、独立命令行、校验清单和说明。update.json 为客户端验证签名所需的清单，无需手动下载。第三方组件声明随程序内嵌，首次启动释放到本地运行目录。

Copyright © 2026 EricStudio. All rights reserved.
