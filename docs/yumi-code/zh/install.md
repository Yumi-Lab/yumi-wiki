# 安装

[English](../install.md) · [Français](../fr/install.md) · **中文**

## 1. 一行命令安装

在 macOS 和 Linux 上：

--8<-- "_snippets/yumi-code-install.md"

脚本会从最新发布版本中下载适合你平台的二进制文件，用该版本的校验和进行验证，并以 `yumi-code` 为名安装。支持的平台见[兼容性](compatibility.md)页面；Windows 为实验版本，请从[发布页面](https://github.com/Yumi-Lab/Yumi-code-cli/releases){ target=_blank }下载。

## 2. 首次运行

```sh
cd your-project
yumi-code
```

yumi-code 至少需要一个模型：请先[添加模型](providers.md)。

## 3. 更新

重新运行安装命令即可：它总是安装最新版本。自动更新即将推出。

## 4. 卸载

删除 `yumi-code` 二进制文件。服务商设置保存在 `~/.yumi/config.env`。
