# Freefall Windows 11 桌面 Agent

基于 [Freefall](https://github.com/walidboulanouar/freefall) 的 MIT 开源项目，使用 Rust 操作 Windows 桌面，使用 Python Brain 和视觉模型规划任务。

当前 Windows 版本为 **0.3.14**。

## 功能

- 通过自然语言操作已安装的应用、鼠标、键盘和本地文件夹，提供预演与实际操作模式。
- 一次授权全自动执行，也可选择逐项风险确认。
- 支持 OpenAI 及其他视觉模型服务和本机兼容端点，API 密钥可通过 Windows DPAPI 加密保存。
- 支持指定应用的屏幕共享范围、执行日志、中文输入及回读核验、暂停恢复和紧急停止。
- 会话历史使用 Windows 当前用户加密保存，支持连续对话和 Agent 操作状态提示。
- 支持独立保存各模型服务的连接配置，以及 Windows 10 兼容采集模式（详见使用说明）。

## 快速开始

1. 在 Windows 11 x64 上安装发行包中的当前用户版 MSI，从开始菜单打开 **Freefall**。也可按[构建说明](docs/windows-11-usage.zh-CN.md)从源码生成安装包。
2. 打开右上角 **模型设置**，选择可用的视觉模型服务，填写模型 ID、密钥和所需端点，使用 **测试图片识别连接** 验证连接后保存。
3. 选择 **预演（Dry-run）** 熟悉任务，或选择 **实际操作（Drive）**，按需要勾选 **一次授权，全自动执行**。开始前确认操作范围和屏幕共享接收方。
4. 输入清晰的任务目标。例如「打开计算器，计算 17 × 23，核对结果」。任务中按两次 Esc 或点击紧急停止可以结束操作。

## 文档

- [详细使用和构建说明](docs/windows-11-usage.zh-CN.md)
- [版本及测试说明](docs/windows-11-validation.zh-CN.md)

## 许可证

本项目沿用 [MIT License](LICENSE)，保留原 Freefall 贡献者的版权声明与许可文本。
