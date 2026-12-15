# 常见问题

[English](../faq.md) · [Français](../fr/faq.md) · **中文**

## 1. yumi-code 就是 Claude Code 吗？

不是。yumi-code 是一个用 Go 编写的独立程序。它实现了与 Claude Code 相同的智能体框架，发送相同的请求，因此可以使用任何模型，而不仅限于 Claude。

## 2. 应该用哪个模型？

任何支持工具调用的模型。工作质量取决于模型；yumi-code 为所有模型提供相同的工具。

## 3. 可以使用我的 Claude 或 ChatGPT 订阅吗？

即将推出。目前 yumi-code 通过 API 密钥和本地模型连接。

## 4. 它会发送使用统计吗？

不会。

## 5. 没有网络能用吗？

可以，使用[本地模型](providers.md)。

## 6. 服务商设置保存在哪里？

保存在 `~/.yumi/config.env`，每行一个 `NAME=value`。服务商编辑器也写入这里。

## 7. 可以在工作中使用吗？

非商业使用免费。商业使用需要有效的 Yumi 订阅：见[许可与商业使用](licence.md)。
