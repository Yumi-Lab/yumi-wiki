# Add a Model

**English** · [Français](fr/providers.md) · [中文](zh/providers.md)

## 1. The providers editor

```sh
yumi-code providers
```

This opens a local page in your browser, reachable from your machine only. Add a provider with its base URL and its
key, let the page discover the models it serves, tick the ones you want, and test the key. The next `yumi-code`
session offers the new models; nothing is recompiled.

On a remote machine, run `yumi-code providers --no-open` and forward the printed port over SSH.

## 2. Which providers

Every provider of the [Compatibility](compatibility.md) page is added the same way. The settings the editor writes,
provider by provider, are in the [usage reference](reference/usage.md#add-a-model-by-hand).

- **API keys**: Anthropic, OpenAI, Z.ai, Kimi, DeepSeek, OpenRouter, Yumi.
- **Local models**: give the editor the base URL of your local OpenAI-compatible server (Ollama, LM Studio,
  llama.cpp server).
- **Any OpenAI-compatible endpoint**: its base URL and its key.
- **Claude subscription and ChatGPT subscription**: coming soon.

## 3. Choose a model

```sh
yumi-code models                    # the providers you declared, and their models
yumi-code --model <provider>:<model>
```

## 4. Advisor

Any model you can reach, on any provider, can serve as the advisor of your session. The advisor is experimental:
switch it on with `CLAUDE_CODE_ENABLE_EXPERIMENTAL_ADVISOR_TOOL=1`, then choose its model with the `/advisor`
command.
