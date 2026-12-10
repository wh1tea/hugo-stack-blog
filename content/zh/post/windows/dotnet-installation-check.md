---
title: .NET 安装与版本管理完全指南
slug: dotnet-installation-check
date: 2026-08-19T10:00:00+08:00
description: 检查 .NET 是否已装、读懂版本号与生命周期、多版本共存下怎么升级和卸载（含 dotnet-core-uninstall 与 global.json 锁定）。
tags:
  - dotnet
  - sdk
  - runtime
categories:
  - windows
---

起因是台式机风扇需要 [FanControl](https://getfancontrol.com/) 调控，而它依赖 .NET 10，才发现机器上装了一堆新旧混杂的 SDK 和运行时。下面把确认安装、读懂版本号、升级与卸载三件事串起来，命令在 Windows / macOS / Linux 上分别给出。

## 检查 .NET 是否已安装

最通用的方法是使用终端（命令提示符 / PowerShell / bash）执行 `dotnet` 命令。[^1]

```bash
# 列出所有已安装的 SDK
dotnet --list-sdks

# 列出所有已安装的运行时（包括 ASP.NET Core 和 .NET Core）
dotnet --list-runtimes

# 查看当前默认使用的 SDK 版本
dotnet --version

# 输出详细的环境信息（操作系统、路径等）
dotnet --info
```

如果终端返回版本号列表，说明已安装；若提示“`dotnet` 不是内部或外部命令”，则未安装。

> **注意**：上述命令仅适用于 .NET Core / .NET 5+（即现代 .NET），不适用于传统的 .NET Framework（4.x 及以下）。检查 .NET Framework 需通过控制面板或注册表。

## 理解版本号与生命周期

你可能会看到类似 `6.0.428` 这样的版本号，其格式为 `主版本.次版本.补丁号`。微软为每个主版本设定明确的支持期限：

| 版本    | 支持类型        | 结束日期（EOL） | 当前状态（2026-08）      |
| :------ | :-------------- | :-------------- | :----------------------- |
| .NET 6  | LTS（长期支持） | 2024-11-12      | 已停止支持，建议立即升级 |
| .NET 7  | STS（标准支持） | 2024-05-14      | 已停止支持               |
| .NET 8  | LTS             | 2026-11-10      | 仍在支持，但即将到期     |
| .NET 9  | STS             | 2026-05-12      | 已停止支持               |
| .NET 10 | LTS             | 2027-11-09      | 最新 LTS，强烈推荐       |

**关键原则**：始终使用处于支持生命周期内的 LTS 版本（当前为 .NET 10 和 .NET 8），以确保获得安全更新和修复。

## 升级与卸载策略

### 何时需要升级？

- 你当前使用的版本已 EOL（如 .NET 6、7、9）。
- 你的项目需要利用新语言特性或性能改进。
- 你希望在 CI/CD 环境中保持依赖最新。

### 安装新版本

官方下载地址：https://dotnet.microsoft.com/download[^2][^3]

使用包管理器（推荐）：

```text
# Windows (winget)
winget install Microsoft.DotNet.SDK.10

# macOS (Homebrew)
brew install dotnet-sdk

# Ubuntu/Debian (apt)
sudo apt install dotnet-sdk-10.0
```

### 安全卸载旧版本

旧版本会占用磁盘空间，且可能带来安全风险。卸载前请确认：

1. **检查项目是否锁定旧版本**：在项目根目录执行 `findstr /s /i /m "<TargetFramework>net6.0" *.csproj`，若有输出则需先修改目标框架。
2. **检查 `global.json`**：若存在且指定了旧 SDK 版本，需更新或删除该文件。

卸载方式：

- **图形界面**：通过“添加或删除程序”（Windows）或对应包管理器移除。
- **命令行**：使用微软官方卸载工具 `dotnet-core-uninstall`（[GitHub 发布页](https://github.com/dotnet/cli-lab/releases)）：[^4]

```bash
# 列出可卸载的 SDK 和运行时
dotnet-core-uninstall list

# 移除指定 SDK
dotnet-core-uninstall remove --sdk 6.0.428

# 移除指定运行时
dotnet-core-uninstall remove --runtime 6.0.36
```

> **特别注意**：若在 Windows 上使用 IIS 托管网站，卸载 .NET 6 的托管捆绑包可能误删共享组件，导致 IIS 网站 500 错误。建议先停止 IIS 或迁移所有站点至新版。

## 多版本共存与默认版本管理

安装多个 .NET 版本是常态。`dotnet` 命令默认选择最高已安装版本，但你可通过 `global.json` 锁定特定版本。

```json
{
  "sdk": {
    "version": "10.0.400"
  }
}
```

同时，运行时（runtime）的向前兼容性较好，.NET 8 应用可以在只安装 .NET 10 的环境下运行（通过 `rollForward` 策略），但并非所有情况都能无缝替代。若应用明确依赖旧运行时，建议保留该运行时。

## 结语

多版本共存这件事本身不是问题，问题在「不知道自己装了什么」。SDK 装了七八个、运行时三四个，平时谁也不看，等到某个项目编译报「找不到框架」才回头翻，就得重新摸一遍版本关系。

真要动手整理，容易踩的坑集中在两处：卸载前没确认项目依赖，用 `dotnet-core-uninstall` 删掉了某个仍在用的运行时；以及卸载 IIS 上跑着的站点对应的运行时，应用池直接起不来。这两类都不属于「先备份再说」能兜住的，得逐个站点、逐个 `global.json` 对一遍。

## 延伸阅读

- [Windows 开发环境](dev-env-map.md)：开发环境里还有哪些运行时
- [Windows 11 本地软件速查表](win11-software-cheatsheet.md)：本机软件的清单

[^1]: [dotnet-core-uninstall 工具](https://github.com/dotnet/cli-lab)

[^2]: [.NET 官方下载页](https://dotnet.microsoft.com/download)

[^3]: [.NET 生命周期政策](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)

[^4]: [.NET介绍](https://learn.microsoft.com/zh-cn/dotnet/core/introduction)
