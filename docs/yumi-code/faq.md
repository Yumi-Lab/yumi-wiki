# FAQ

**English** · [Français](fr/faq.md) · [中文](zh/faq.md)

## 1. Is yumi-code Claude Code?

No. yumi-code is an independent program written in Go. It implements the same harness as Claude Code and sends the
same requests, so it works with any model, not only Claude.

## 2. Which model should I use?

Any model that supports tool calls. The quality of the work depends on the model; yumi-code gives every model the
same tools.

## 3. Can I use my Claude or ChatGPT subscription?

Coming soon. Today, yumi-code connects with API keys and to local models.

## 4. Does it send usage statistics?

No.

## 5. Does it work without the internet?

Yes, with a [local model](providers.md#2-which-providers).

## 6. Where are my provider settings?

In `~/.yumi/config.env`, one `NAME=value` per line. The providers editor writes there.

## 7. Can I use it at work?

Noncommercial use is free. Commercial use needs an active Yumi subscription: see
[Licence and commercial use](licence.md).
