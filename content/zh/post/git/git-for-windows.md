---
title: Git for Windows 配置指南
slug: git-for-windows
date: 2026-07-13
description: Git for Windows 安装与配置的完整参考，涵盖 SSH 客户端选择、HTTPS 传输后端、行尾处理、文件系统缓存、符号链接以及 Git 初始化的最佳实践。
tags:
  - windows
  - ssh
  - https
  - configuration
categories:
  - git
---

Git for Windows 的安装向导里有三项选择会长期影响使用体验：SSH 客户端、HTTPS 传输后端、行尾处理。多数人一路回车，之后碰上 `ssh` 找不到密钥、换行符反复变化、大仓库 `git status` 越来越慢，回头才发现源头在这里。下面按这三项分开说，每项都给推荐值。[^1]

## SSH 客户端选择

安装 Git for Windows 时，可以选择 **Bundled OpenSSH** 或 **External OpenSSH** 作为 SSH 客户端。两者在功能、配置和使用场景上有显著区别。[^2]

### Bundled OpenSSH

Git for Windows 自带的 OpenSSH 实现，安装后位于 `C:\Program Files\Git\usr\bin\ssh.exe`。[^3]

特点：随 Git 一并安装、无需额外配置，OpenSSH 版本与 Git 版本同步，包含 `ssh`、`ssh-add`、`ssh-agent`、`ssh-keygen` 全套工具，并默认加入 Git 的 PATH。

好处是开箱即用、与 Git 高度兼容，适合不熟悉系统配置的用户或临时开发环境。代价是版本可能滞后于官方 OpenSSH，且不与 Windows 系统共享 SSH 配置，容易出现「Git 用一套、其他工具用另一套」的重复配置。

适用场景：初学者、只需要 `git clone` / `git push` 这类 Git 自带 SSH 操作、不想依赖外部工具的环境。

### External OpenSSH

使用系统已安装的 OpenSSH 客户端，通常是 Windows 10/11 自带的 OpenSSH（位于 `C:\Windows\System32\OpenSSH\ssh.exe`）或手动安装的其他实现。

特点：利用 Windows 10/11 内置的 OpenSSH 客户端（1803 及以上版本），Git 走系统 PATH 里的 `ssh.exe`；Windows 的 OpenSSH 还能把 `ssh-agent` 注册成系统服务自动管理密钥。不足是自带版本可能缺 `ssh-copy-id`、`sshd` 等工具。

好处是 SSH 密钥和配置文件能被 Git、VS Code、终端共用，省掉重复配置；版本随系统更新保持最新，与智能卡、GPG 代理这类系统级工具集成更好。代价是要手动启用 Windows 可选功能，可能得设 `GIT_SSH` 环境变量，个别 Git 依赖的工具还得另装。

适用场景：需要与其他工具共享 SSH 配置的环境；已经在用 Windows 自带或第三方 SSH 客户端的环境。

### 配置 External OpenSSH

```bash
# 1. 确认系统已安装 OpenSSH
ssh -V

# 2. 设置 Git 使用 External OpenSSH
setx GIT_SSH C:\Windows\System32\OpenSSH\ssh.exe

# 3. （可选）启用 SSH Agent 自动管理密钥
sc config ssh-agent start=auto
net start ssh-agent
```

### 两种客户端的对比

| 对比维度   | Bundled OpenSSH  | External OpenSSH     |
| ---------- | ---------------- | -------------------- |
| 上手难度   | 低，开箱即用     | 中，需一定配置       |
| 系统集成   | 独立运行         | 与系统共享配置       |
| 工具完整性 | 完整工具集       | 可能缺少部分工具     |
| 版本更新   | 随 Git 更新      | 随 Windows Update    |
| 推荐用户   | 初学者、简单场景 | 有经验用户、复杂环境 |

追求简单选 Bundled，需要灵活性和系统集成选 External。

## HTTPS 传输后端

Git for Windows 提供两个 HTTPS 传输后端：OpenSSL Library 和 Windows Secure Channel（Schannel）。

### OpenSSL Library

用 Git 自带的独立 OpenSSL 库处理 HTTPS 连接。好处是与 Linux/macOS 行为一致，加密算法和自定义 TLS 配置的余地更大，自签名证书这类特殊场景也更顺手。代价是要手动维护 CA 证书束（`ca-bundle.crt`），安装包更大，且不与 Windows 证书管理集成。

### Windows Secure Channel (Schannel)

用 Windows 原生安全通道库处理 HTTPS 连接。好处是与 Windows 证书存储深度集成，证书随 Windows Update 自动更新、不用手动维护，安装包也更轻。代价是跨平台行为与 Linux/macOS 不一致，自定义 TLS 能力较弱。

### 对比总结

| 特性         | OpenSSL                   | Schannel                   |
| ------------ | ------------------------- | -------------------------- |
| 实现方式     | 独立开源库，Git 自带      | Windows 原生加密库         |
| 证书管理     | 依赖 Git 的 CA 证书束     | 使用系统证书存储           |
| 证书更新     | 手动或随 Git 更新         | 随 Windows Update 自动更新 |
| 跨平台一致性 | 高                        | 较低（Windows 专属）       |
| 配置灵活性   | 高（支持自定义证书）      | 较低（依赖系统默认）       |
| 安装体积     | 较大（含 OpenSSL 二进制） | 更轻量                     |

### 配置方式

安装时可在向导中选择，后期通过以下命令修改：

```bash
# 使用 OpenSSL
git config --global http.sslBackend openssl
git config --global http.sslCAInfo /path/to/ca-bundle.crt  # 可选，自定义证书

# 使用 Schannel
git config --global http.sslBackend schannel
```

> 建议：连接 GitHub、GitLab 这类公共托管服务的用户选 Schannel 就够，配置简单、证书自动更新。企业内网用自签名证书时，OpenSSL 更灵活。

## 行尾处理（Line Endings）

### 背景

不同操作系统使用不同的行尾字符：

- Windows：CRLF（`\r\n`）
- Linux / macOS：LF（`\n`）

跨平台协作时，行尾不一致会导致 Git 检测到不必要的文件变化，或引发工具格式问题。

### Git 配置选项

Git 通过以下配置管理行尾。

`core.autocrlf`：

| 值      | 提交时    | 检出时    | 适用场景         |
| ------- | --------- | --------- | ---------------- |
| `true`  | CRLF → LF | LF → CRLF | Windows          |
| `input` | CRLF → LF | 不转换    | Linux/macOS      |
| `false` | 不转换    | 不转换    | 需精细控制的项目 |

`core.eol` 指定检出时使用的行尾：`lf`、`crlf` 或 `native`（操作系统默认）。

### 推荐配置：`.gitattributes`（最佳实践）

项目级配置，优先级高于 `core.autocrlf`，提交到仓库后可确保团队一致性：

```bash
# .gitattributes
# 文本文件统一使用 LF
*.txt    text eol=lf
*.js     text eol=lf
*.py     text eol=lf
*.java   text eol=lf
*.json   text eol=lf
*.md     text eol=lf
*.html   text eol=lf
*.css    text eol=lf

# 二进制文件不处理行尾
*.png    binary
*.jpg    binary
*.gif    binary
*.pdf    binary
```

全局默认值按系统设置：

```bash
# Windows 用户
git config --global core.autocrlf true

# Linux/macOS 用户
git config --global core.autocrlf input
```

已经有历史的项目要修行尾，提交 `.gitattributes` 后跑一次归一：

```bash
# 提交 .gitattributes 后执行
git add --renormalize .
git commit -m "Normalize line endings"
```

### 要点

- 优先用 `.gitattributes`：项目级控制，所有协作者强制遵守同一套规则
- 仓库统一存 LF：LF 是 Linux/macOS 和多数工具的标准，也更简洁
- 二进制文件务必标记 `binary`，避免 Git 误做行尾转换
- 编辑器配合：VS Code 里设 `"files.eol": "\n"`

## 额外功能配置

### 文件系统缓存

在大型仓库或 Windows 系统上，以下配置可显著提升 Git 性能：

```bash
git config --global core.fscache true      # 减少文件系统直接访问
git config --global core.preloadIndex true # 加速索引操作
```

`core.fscache` 在 Git for Windows 中默认启用，Linux/macOS 通常无需手动设置。适合大型仓库或频繁运行 `git status` 的场景，会略微增加内存占用。

### 符号链接

```bash
# 全局启用符号链接支持
git config --global core.symlinks true
```

Windows 上有三个前提：系统版本 1703 及以上、启用开发者模式或让终端以管理员身份运行、文件系统是 NTFS（FAT32 不支持）。另外 Git for Windows 安装时可以选择是否启用符号链接支持，默认是禁用的。

验证符号链接是否被正确记录：

```bash
ln -s target_file symlink_file
git add symlink_file
git commit -m "Add symlink"
git ls-files --stage  # 输出 120000 表示符号链接
```

### 其他实用配置

```bash
# 减少索引哈希计算（Git 2.34+）
git config --global index.skipHash true

# 大小写不敏感文件系统（Windows/macOS）
git config --global core.ignoreCase true
```

## Git 初始化与基本配置

### 检查安装

```bash
git --version
```

没装的话从 [git-scm.com](https://git-scm.com/) 下载安装包，或者用 `winget install Git.Git`。

### 配置用户信息

首次使用 Git 需设置用户名和邮箱，这些信息会记录在每次提交中：

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 验证配置
git config --global --list
```

以上配置写入 `~/.gitconfig`，可以直接查看或备份同步。带 Git LFS 过滤器的完整 `~/.gitconfig` 长这样（身份部分用占位值替换）：

```ini
[filter "lfs"]
    clean = git-lfs clean -- %f
    smudge = git-lfs smudge -- %f
    process = git-lfs filter-process
    required = true

[user]
    name = John Smith
    email = John.Smith@example.com
```

### 初始化仓库

```bash
cd /path/to/your/project
git init
```

这会在项目目录中创建 `.git` 隐藏文件夹，表示已建立 Git 仓库。

### 添加与提交

```bash
# 查看文件状态
git status

# 添加文件到暂存区
git add .                  # 添加所有文件
git add specific_file.py   # 添加单个文件

# 提交
git commit -m "Initial commit"
```

### 创建 `.gitignore`

避免将临时文件、依赖包等不必要的文件提交到仓库：

```bash
# Python 项目示例
__pycache__/
*.pyc
*.pyo
env/
venv/
.env
*.egg-info/
dist/
build/

# IDE 及系统文件
.vscode/
.idea/
*.log
*.bak
*.swp
.DS_Store
Thumbs.db
```

### 连接远程仓库

```bash
# 关联远程仓库
git remote add origin https://github.com/username/repository.git

# 推送代码
git push -u origin main
```

首次推送需要登录 GitHub，或者提前配好访问令牌 / SSH 密钥。SSH 这条路的完整流程见 [GitHub SSH 认证配置指南](git-github-ssh.md)。

## 结语

安装向导里的三项选择各有一个默认答案：SSH 客户端看是否需要与系统其他工具共享配置，换来的是「一套密钥还是两套」；HTTPS 后端看证书来源，公共托管用 Schannel 省事，企业自签证书才需要 OpenSSL；行尾只有 `.gitattributes` 能真正锁死，`core.autocrlf` 只是系统级便利设置，管不住工作区。[^4]

后面几节（文件系统缓存、符号链接、初始化与提交）都不依赖这三项选择，属于装机后随手补的常规配置。

[^1]: [Stack Overflow — Git with SSH on Windows](https://stackoverflow.com/questions/2499331/git-with-ssh-on-windows)

[^2]: [Git for Windows 文档 — Using an external OpenSSH client](https://gitforwindows.org/using-an-external-openssh-client.html)

[^3]: [TYPO3 文档 — SSH Git Windows](https://docs.typo3.org/m/typo3/guide-contributionworkflow/main/en-us/Appendix/Windows/SSHGitWindows.html)

[^4]: [Git install Options and Their Meanings](https://gist.github.com/bhagatabhijeet/e08bec472c1a7ee9fb5414b3192b0d3b)
