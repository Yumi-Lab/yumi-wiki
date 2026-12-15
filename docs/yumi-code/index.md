# yumi-code

**English** · [Français](fr/index.md) · [中文](zh/index.md)

yumi-code is an AI coding agent for the terminal. It reads your project, edits files, runs commands and works through
a task with you, on the model you choose.

## 1. What it is

- **The Claude Code harness, written in Go.** The same agent loop and the same tools, sending the model the same
  requests as Claude Code.
- **Light.** One static binary, no runtime to install. It runs on macOS, Linux and 32-bit ARM boards.
- **Compatible with everything.** Anthropic, OpenAI, Z.ai, Kimi, DeepSeek, OpenRouter, local models and any
  OpenAI-compatible endpoint. Add a provider in a page of your browser, without recompiling anything.

## 2. Get started

1. [Install yumi-code](install.md) with one line.
2. [Add a model](providers.md) in the providers editor.
3. Run `yumi-code` in your project folder.

## 3. Coming soon

| Feature | Status |
|---|---|
| Claude subscription (Pro, Max), through a local gateway | Coming soon |
| ChatGPT subscription | Coming soon |
| Advisor: any model you can reach as the advisor | Experimental: [Add a model](providers.md#4-advisor) |
| Web interface and desktop application | Coming soon |
| Automatic updates | Coming soon |

## 4. In this section

- [Compatibility](compatibility.md): platforms and providers.
- [Feature comparison](reference/features.md) and [performance benchmarks](reference/benchmarks.md) against
  Claude Code and Codex.
- [Usage reference](reference/usage.md): every command and every provider setting.
- [Licence and commercial use](licence.md), and the [Yumi unlimited agent](unlimited-agent.md).
- [FAQ](faq.md).
