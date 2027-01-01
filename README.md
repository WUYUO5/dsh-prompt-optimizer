DeepSeek Harness 一键提示词优化

在 DeepSeek Harness 对话输入框的模型选择器左侧添加一个小星芒按钮。输入草稿后点击按钮，插件会用当前对话所选的模型改写提示词，并把结果填回同一个输入框。你可以继续编辑、撤销，或者自行发送。

功能

- 沿用当前对话选择的模型、提供方和推理档位，无需额外配置 API Key。
- 仅将文字草稿交给模型改写，不上传附件或对话历史，不自动发送聊天消息。
- 优化期间如果草稿或模型发生变化，旧结果不会覆盖当前输入；模型调用失败时也会保留原稿。

兼容性

面向官方 DeepSeek Harness 0.4.0-rc.2 的 Desktop / Web 输入框，终端界面不显示此按钮。已通过官方 Host Gateway 和草稿回填逻辑的本地测试，尚未完成 Desktop 界面的端到端验证。

安装

从 GitHub Releases 获取安装包。如果下载的是 ZIP，请先解压，安装其中的 dsh-prompt-optimizer-1.0.0.tgz。如果没有发布资产，可按下方步骤从源码打包。

Desktop：先打开过一次应用以初始化 desktop profile，然后完全退出应用。使用 Desktop 自带的 dsh 执行以下命令，把示例路径换成 .tgz 的实际绝对路径：

dsh plugin --profile desktop add 'C:\解压目录\dsh-prompt-optimizer-1.0.0.tgz'
dsh plugin --profile desktop list

如果 Windows 上未注册 Desktop 命令，可使用安装目录中的 resources\runtime\cli\bin\dsh.cmd。安装后重新打开 Desktop。

Web：把命令中的 desktop 换成 web，或换成实际运行的 profile 名称。安装后刷新页面；如果没有加载插件，重启对应的 Web profile。

使用

1. 打开对话，选择一个可用的模型。
2. 在输入框写下一段草稿，例如「帮我写个 Windows 安装说明，给第一次使用的人看」。
3. 点击模型选择器左侧的星芒图标，等待优化结果回填。可使用 Ctrl+Z（macOS 上为 ⌘Z）撤销。

草稿最长 12,000 字符，暂不支持带斜杠命令、引用标签或引用块的草稿。附件会保留在输入框中。优化会调用一次当前模型，可能产生正常的模型用量。

从源码打包

在包含 package.json 的插件目录中运行：

node build-client.mjs
node --test optimizer.test.mjs
npm pack

打包生成 dsh-prompt-optimizer-1.0.0.tgz，可按上面的步骤安装。

卸载

dsh plugin --profile desktop remove dsh-prompt-optimizer

Desktop 请先完全退出应用；Web 请替换为实际运行的 profile 名称。

问题反馈

欢迎在 GitHub Issues 提交问题。请附上 Harness 版本、使用的界面（Desktop 或 Web）和复现步骤。
