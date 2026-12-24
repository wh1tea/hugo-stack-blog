---
title: GitHub SSH 认证配置指南
slug: git-github-ssh
date: 2025-09-05
description: git remote set-url origin git@github.com:username/repository.git
tags:
  - github
  - ssh
categories:
  - git
---

GitHub 早已禁用密码认证，用 HTTPS 方式推送会直接报 `Authentication failed`，即使输对密码也不行。换成 SSH 密钥后可以永久免密推送，代价是每台机器要生成一次密钥、上传一次公钥。下文通过生成 SSH 密钥、启动 ssh-agent、上传公钥，彻底解决 Permission denied (publickey)。

## 检查并生成密钥

先看本地是否已有密钥：

```bash
ls ~/.ssh
```

若没有 `id_ed25519`，用邮箱作为注释生成一对新密钥：

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

一路回车即可（口令可留空）。生成后 `~/.ssh` 下应有两个文件：私钥 `id_ed25519`（留在本地）和公钥 `id_ed25519.pub`（上传 GitHub）。

## 启动 ssh-agent 并加载密钥

Windows 上 SSH 代理默认未启动，需要手动开启（管理员 PowerShell）：

```powershell
Set-Service -Name ssh-agent -StartupType Manual
Start-Service -Name ssh-agent
ssh-add $HOME\.ssh\id_ed25519
ssh-add -l    # 验证密钥已加载
```

输入口令时注意键盘数字键是否开启——空口令是认证失败的常见原因。

## 上传公钥到 GitHub

复制公钥内容：

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub | Set-Clipboard
```

登录 GitHub，进入 **Settings → SSH and GPG keys → New SSH key**，标题随意（如 "Windows PC"），粘贴公钥保存。

## 测试连接

```bash
ssh -T git@github.com
```

看到 `Hi username! You've successfully authenticated...` 即配置成功。

## 切换远程 URL 到 SSH

检查现有仓库的远程地址：

```bash
git remote -v
# 若是 HTTPS 格式，改为 SSH：
git remote set-url origin git@github.com:username/repository.git
```

没有远程关联的新仓库则直接添加：

```bash
git remote add origin git@github.com:username/repository.git
git push -u origin main
```

## 常见排错

| 现象                            | 排查方向                                     |
| ------------------------------- | -------------------------------------------- |
| `Permission denied (publickey)` | 密钥未加载到 agent、口令错误或公钥未上传     |
| `The agent has no identities`   | 未执行 `ssh-add` 或 agent 未运行             |
| 公钥配置了仍失败                | 用 `ssh -vT git@github.com` 查看详细认证过程 |

密钥口令忘记时，可用 `ssh-keygen -p -f ~/.ssh/id_ed25519` 重设，或重新生成密钥并更新 GitHub。

## 结语

这套配置的代价集中在首次：生成密钥、把公钥加载进 agent、上传到 GitHub，此后该机器上所有仓库的 `git push` / `git pull` 都不再询问密码。最常卡住的地方是 agent 没启动或密钥没加载——`ssh-add -l` 能立刻看出是「没有身份」还是「有但 GitHub 不认」，比反复重传公钥快得多。

## 延伸阅读

- [Git for Windows 配置指南](git-for-windows.md)：SSH 客户端从哪来
- [GitHub 推送失败排查](github-push-failures.md)：认证通过之后仍可能失败
- [Git 入门：从安装到第一次推送](git-quickstart.md)：从安装到第一次推送
