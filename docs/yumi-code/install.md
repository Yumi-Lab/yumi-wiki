# Installation

**English** · [Français](fr/install.md) · [中文](zh/install.md)

## 1. Install in one line

On macOS and Linux:

--8<-- "_snippets/yumi-code-install.md"

The script downloads the binary for your platform from the latest release, checks it against the release's
checksums, and installs it as `yumi-code`. The supported platforms are listed on the
[Compatibility](compatibility.md) page; Windows is an experimental build, downloaded from the
[releases page](https://github.com/Yumi-Lab/Yumi-code-cli/releases){ target=_blank }.

## 2. First run

```sh
cd your-project
yumi-code
```

yumi-code needs at least one model: [add one](providers.md) first.

## 3. Update

Run the install line again: it always installs the latest release. Automatic updates are coming soon.

## 4. Uninstall

Delete the `yumi-code` binary. Your provider settings are in `~/.yumi/config.env`.
