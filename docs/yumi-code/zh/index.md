# yumi-code

[English](../index.md) · [Français](../fr/index.md) · **中文**

yumi-code 是一款运行在终端里的 AI 编程智能体。它读取你的项目、修改文件、执行命令，并和你一起完成任务，使用你选择的模型。

## 1. 它是什么

- **用 Go 重写的 Claude Code 智能体框架。** 相同的智能体循环和相同的工具，向模型发送与 Claude Code 相同的请求。
- **轻量。** 单个静态二进制文件，无需安装任何运行环境。支持 macOS、Linux 和 32 位 ARM 开发板。
- **兼容一切。** Anthropic、OpenAI、Z.ai、Kimi、DeepSeek、OpenRouter、本地模型，以及任何兼容 OpenAI 的接口。在浏览器页面中添加服务商，无需重新编译。

## 2. 快速开始

1. 一行命令[安装 yumi-code](install.md)。
2. 在服务商编辑器中[添加模型](providers.md)。
3. 在项目文件夹中运行 `yumi-code`。

## 3. 即将推出

| 功能 | 状态 |
|---|---|
| Claude 订阅（Pro、Max），通过本地网关 | 即将推出 |
| ChatGPT 订阅 | 即将推出 |
| 顾问：任何可访问的模型都可作为顾问 | 实验性：见[添加模型](providers.md) |
| 网页界面和桌面应用 | 即将推出 |
| 自动更新 | 即将推出 |

## 4. 本节内容

- [兼容性](compatibility.md)：平台和服务商。
- 与 Claude Code 和 Codex 的[功能对比](../reference/features.md)和[性能测试](../reference/benchmarks.md)（英文）。
- [使用参考](../reference/usage.md)：所有命令和服务商设置（英文）。
- [许可与商业使用](licence.md)，以及 [Yumi 无限智能体](unlimited-agent.md)。
- [常见问题](faq.md)。
