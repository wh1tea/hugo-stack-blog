---
title: 本地项目推送到Github已有远程仓库
slug: git-push-existing-remote
date: 2025-09-02
description: 解决 refusing to merge unrelated histories：本地与远程仓库合并的完整方案
tags:
  - git
  - github
categories:
  - git
---

本地用 `git init` 建好的项目推送到 GitHub 上已存在的仓库，通常会连撞两次墙：先是认证失败，换 SSH 后又撞上 `refusing to merge unrelated histories`。两次报错的原因完全不同，需要分开处理。

## 完整的失败路径

首次推送常见三步错误：

```bash
git remote add origin https://github.com/your-username/your-repository.git
git push -u origin main
```

1. `Invalid username or token`：GitHub 已禁用密码认证，HTTPS 需要 token 或改用 SSH
2. 切换 SSH 后推送报 `rejected (non-fast-forward)`：远程仓库非空，双方历史无共同祖先
3. 直接 `git pull` 报 `fatal: refusing to merge unrelated histories`

SSH 配置见 [GitHub SSH 认证配置指南](git-github-ssh.md)，下面的命令假设已切换为 SSH 地址。

## 方案一：合并两边历史（推荐）

保留本地和远程的提交，用 `--allow-unrelated-histories` 强制合并：

```bash
git pull origin main --allow-unrelated-histories
```

遇到冲突（如两边都有 README）时手动解决，然后：

```bash
git add .
git commit
git push origin main
```

适合想保留远程 README / LICENSE，同时保留本地全部提交的场景。

## 方案二：强制推送覆盖远程

远程仓库内容不重要（只是创建时自动生成的默认文件），直接覆盖：

```bash
git push -f origin main
```

**警告**：会删除远程全部历史，多人协作时严禁使用。

## 方案三：重置本地跟随远程

想以远程内容为基础重新开始：

```bash
git fetch origin
git reset --hard origin/main
git add .
git commit -m "Add local files"
git push origin main
```

## 预防措施

- 创建仓库时不要勾选 "Add a README file" 等初始化选项，空仓库直接推送永无冲突
- 推送前先 `git pull origin main` 保持同步
- 常用分支直接推送，多人协作请开特性分支

## 结语

`refusing to merge unrelated histories` 的本质是本地与远程没有共同祖先，所以任何「让两边变成一条历史」的方案都能用，区别只在于要不要保留远程内容。想留远程的 README / LICENSE 就合并，不在乎就强制覆盖，想让本地跟着远程走就重置。真正的省事办法在事前——建仓库时不勾选任何初始化文件，空仓库推送永远不会有这个冲突。
