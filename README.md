# Vela · Windows 5.0.0 与 Linux 0.9.0

EricStudio 开发的中文桌面终端。可以直接用 Vela Shell 处理文件、表格和脚本，也可以选择接入模型，逐步审阅项目修复。

| 平台 | 程序与安装包 | 哈希与版本说明 |
| --- | --- | --- |
| Windows x64 | [Vela.exe](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/v5.0.0/Vela.exe) · [独立 vesh.exe](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/v5.0.0/vesh.exe) · [离线 ZIP](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/v5.0.0/Vela-5.0.0-win-x64.zip) | [SHA-256](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/v5.0.0/SHA256SUMS.txt) · [5.0.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/v5.0.0) |
| Linux x64 预览 | [DEB](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.9.0/vela_0.9.0_amd64.deb) · [便携版](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.9.0/Vela-0.9.0-linux-x64.tar.gz) | [SHA-256](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.9.0/Linux-SHA256SUMS.txt) · [0.9.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/linux-v0.9.0) |
| Linux ARM64 预览 | [DEB](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.9.0/vela_0.9.0_arm64.deb) · [便携版](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.9.0/Vela-0.9.0-linux-arm64.tar.gz) | [SHA-256](https://github.com/Eric-lab-cpu/Vela-Releases/releases/download/linux-v0.9.0/Linux-SHA256SUMS.txt) · [0.9.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/linux-v0.9.0) |

[Windows 最新稳定版](https://github.com/Eric-lab-cpu/Vela-Releases/releases/latest) · [全部版本](https://github.com/Eric-lab-cpu/Vela-Releases/releases)

请选择表中的发行附件。GitHub 自动生成的 Source code 压缩包仅包含发行仓库说明。部分包中保留了打包时的候选版说明，发布状态以本页链接的 Releases 为准。

## 本次更新

- **[Windows 5.0.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/v5.0.0)** 在本机 Vela Shell 中按 Ctrl Shift P，打开「项目工作台」。用 `项目检查 | 表格` 查看当前目录及子目录的脚本问题。严格检查可运行 `vesh -c "check-workspace --strict"`。工作台支持打开执行记录和 Agent 审阅草稿。
- **[4.9.0 预发行](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/v4.9.0)** 优化整数排序与 MCP 读取，加入 CommonJS 测试目标识别。
- **[4.8.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/v4.8.0)** 新增声明式扩展 SDK 2、工具单独授权与撤权。可用 `plugin sdk` 查看契约。
- **[4.7.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/v4.7.0)** 新增软件中心、开发环境识别、外部归并排序和 Agent 任务进度。软件中心先生成方案，部分管理器只提供命令草稿。
- **[4.6.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/v4.6.0)** 增强独立窗口、SSH 工作区、脚本符号导航和调试器观察。

- **Windows 4.5.0** 支持后台作业排队、CPU 和内存限制。打开 Agent → 工具 → 工具与授权，可选择本机模型、按工具实测结果自动选模、设置轮数与时间上限，或请求第二个模型复核。自动探测可能产生费用，远程探测和复核均需确认。
- **[Windows 4.4.0](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/v4.4.0)** 新增 `进程树`、`服务列表` 和文件批处理。`batch rename '*.txt' 草稿 定稿` 只生成预演。先用 `batch show 编号` 核对，再用 `batch apply 编号` 执行，`batch undo 编号` 撤销。外部写入可能造成冲突。
- **Linux 0.9.0** 新增任务暂停和恢复、补丁状态核对、桌面密钥库以及 Bash、Zsh、Fish 前台环境识别。前两版分别提供[连接诊断与修复可靠性改进](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/linux-v0.8.1)和[用户安装与版本回退](https://github.com/Eric-lab-cpu/Vela-Releases/releases/tag/linux-v0.8.2)。

在新开的 Windows Vela Shell 窗格中试用后台作业。

```text
jobs --limit 2
bg --timeout 30 --cpu 40 --memory 256 -c 'seq 100000 | sum'
jobs --json | table id state ms queuedMs
wait 1
```

`wait` 后填写实际返回的任务号。CPU 参数为百分比，内存参数为 MiB。作业随会话退出而停止。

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

Linux 通过 GitHub 的 Pre-release 通道提供更新。按架构下载对应的 DEB 或便携包。GTK 界面需要 GTK 3、VTE 2.91、Python 3 和 PyGObject。x64 已在 WSL2、WSLg 与独立 QEMU 客体分项验证，ARM64 仅进行了 QEMU 用户态命令行抽测。

- Debian / Ubuntu 系统安装可用 `sudo apt install ./vela_0.9.0_amd64.deb`，ARM64 换用对应文件名。
- 便携包解压后可直接运行 `./Vela` 或 `./vesh`。先运行 `./Vela --verify-install` 检查内容。普通用户可运行 `./Vela --install-user` 安装，重复安装新版后可通过 `~/.local/bin/vela --rollback-user` 回退到上一份。
- 运行 `./Vela --check-update` 检查新版本，连接问题可运行 `./Vela --diagnose-update`。图形界面可下载并校验更新，安装仍由用户确认和操作。
- 在工作区暂停任务会保存任务名与步骤类型。恢复时需要重新填写参数和授权。退出前核对待处理补丁。撤销快照以用户私有权限保存明文，敏感项目请评估存储风险。
- 密钥默认限应用会话。保存至桌面密钥库需要 Secret Service 和 `gir1.2-secret-1`，可在模型面板中确认保存、读取或删除。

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
