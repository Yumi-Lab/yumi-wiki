# 添加模型

[English](../providers.md) · [Français](../fr/providers.md) · **中文**

## 1. 服务商编辑器

```sh
yumi-code providers
```

该命令会在浏览器中打开一个本地页面，仅本机可访问。填写服务商的基础地址和密钥，让页面发现它提供的模型，勾选需要的模型并测试密钥。下一次 `yumi-code` 会话即可使用新模型，无需重新编译。

在远程机器上，运行 `yumi-code providers --no-open`，并通过 SSH 转发显示的端口。

## 2. 支持哪些服务商

[兼容性](compatibility.md)页面中的所有服务商都用同样的方式添加。编辑器为每个服务商写入的设置见[使用参考](../reference/usage.md)（英文）。

- **API 密钥**：Anthropic、OpenAI、Z.ai、Kimi、DeepSeek、OpenRouter、Yumi。
- **本地模型**：在编辑器中填写本地兼容 OpenAI 的服务器的基础地址（Ollama、LM Studio、llama.cpp server）。
- **任何兼容 OpenAI 的接口**：填写其基础地址和密钥。
- **Claude 订阅和 ChatGPT 订阅**：即将推出。

## 3. 选择模型

```sh
yumi-code models                    # 已声明的服务商及其模型
yumi-code --model <provider>:<model>
```

## 4. 顾问

任何服务商的任何可访问模型都可以作为会话的顾问。顾问功能为实验性：用 `CLAUDE_CODE_ENABLE_EXPERIMENTAL_ADVISOR_TOOL=1` 开启，然后用 `/advisor` 命令选择其模型。
