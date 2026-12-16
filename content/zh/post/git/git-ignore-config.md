---
title: Git 忽略配置：全局、项目级与仓库本地
slug: git-ignore-config
date: 2026-11-22
description: 把忽略规则分到三层——团队共享 .gitignore、仓库本地 .git/info/exclude、全局 core.excludesFile，并给出可直接复制的配置与验证方法
tags:
  - git
  - configuration
  - cli
categories:
  - git
---

把忽略规则分到三层最省心：**团队共享**的项目产物规则写项目级 `.gitignore`，随仓库共享；**只看本仓库、只对自己生效**的规则写 `.git/info/exclude`，不进版本库；**与个人环境绑定**的规则写全局，一次配置对所有仓库生效。三层规则叠加生效，项目级的 `!` 例外也能把全局规则忽略的文件重新纳入。

## 分工原则

| 位置 | 放什么 | 为什么 |
| :--- | :--- | :--- |
| 项目级 `.gitignore` | 依赖、构建产物、环境变量、语言产物、日志与数据库 | 团队共享，需求随项目演进，必须随仓库版本化 |
| 仓库本地 `.git/info/exclude` | 本仓库里的个人笔记、本地调试脚本、只在这台机器出现的临时目录 | 只影响当前仓库且不入库，既不污染团队规则也不扩大全局范围 |
| 全局 `~/.gitignore_global`（`core.excludesFile`） | 私有工具目录、编辑器交换文件、操作系统生成文件、本地临时备份 | 与个人环境绑定，所有项目一致，无需团队共享 |

三层规则同时生效，同一路径有多条规则命中时，优先级从高到低依次是：项目级 `.gitignore` → `.git/info/exclude` → 全局 `core.excludesFile`；同一个文件里，最后一条匹配的规则胜出。

## 全局忽略：个人环境

PowerShell 7 下写入并注册全局忽略文件：

```powershell
@'
# === 私有工具与 AI 辅助目录 ===
.agent/
.private/
.cursor/
.claude/
.continue/

# === 编辑器交换文件 ===
*.swp
*.swo
*~

# === 操作系统生成文件 ===
# Windows
Thumbs.db
ehthumbs.db
Desktop.ini
$RECYCLE.BIN/
*.lnk
# macOS
.DS_Store
.AppleDouble
.LSOverride
._*
# Linux
.directory
.Trash-*

# === 本地临时备份 ===
*.bak
*.tmp
*.temp
*.orig
'@ | Set-Content -Path "$HOME\.gitignore_global" -Encoding utf8NoBOM

git config --global core.excludesFile "$HOME/.gitignore_global"
```

Git Bash / macOS / Linux：

```bash
cat << 'EOF' > ~/.gitignore_global
# Private tool and AI directories
.agent/
.private/
.cursor/
.claude/
.continue/
# Editor swap files
*.swp
*.swo
*~
# OS-generated files (Windows)
Thumbs.db
ehthumbs.db
Desktop.ini
$RECYCLE.BIN/
*.lnk
# OS-generated files (macOS)
.DS_Store
.AppleDouble
.LSOverride
._*
# OS-generated files (Linux)
.directory
.Trash-*
# Local temporary backups
*.bak
*.tmp
*.temp
*.orig
EOF

git config --global core.excludesFile ~/.gitignore_global
```

三个易错点：

- **PowerShell 用单引号 here-string `@'...'@`**。双引号版本会把 `$RECYCLE.BIN` 里的 `$RECYCLE` 当成变量展开，写进文件的规则就失效。
- **`-Encoding utf8NoBOM` 需要 PowerShell 7+**。Windows PowerShell 5.1 不支持该编码参数，会直接报错；可升级到 PowerShell 7，或改用上面的 Git Bash 写法。
- **`foo/` 与 `foo` 二选一**。带斜杠只匹配目录，不带斜杠同时匹配同名文件和目录，无需写两条。

## 项目级忽略：随仓库共享

在仓库根目录创建 `.gitignore`：

```gitignore
# === 环境变量（含密钥，切勿提交）===
.env
.env.*
!.env.example
!.env.sample

# === 依赖与前端构建 ===
node_modules/
dist/
build/
out/
.next/
.nuxt/
.output/
.cache/
.parcel-cache/
.turbo/
coverage/
.nyc_output/
*.tsbuildinfo

# === 编辑器与 IDE（保留团队共享配置）===
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json
.idea/

# === 后端产物 ===
__pycache__/
*.py[cod]
.venv/
venv/
*.egg-info/
.pytest_cache/
.mypy_cache/
.ruff_cache/
target/
.gradle/

# === 日志与数据库 ===
*.log
logs/
*.db
*.sqlite
*.sqlite3
```

`.vscode` 要写成 `.vscode/*`，不能写成 `.vscode/`：Git 无法重新包含父目录已被排除的文件，只有排除目录内容时，后面的 `!` 例外才会生效。项目里没有对应的构建目录时，像 `build/` 这样的规则可以按需删除。

## 仓库本地忽略：只对自己生效

`.git/info/exclude` 放在 Git 元数据目录里，不进入版本库、不随 `git clone` 分发，只作用于当前仓库。规则语法与 `.gitignore` 完全相同，适合放「本仓库里只有我才需要忽略」的文件：个人笔记、本地调试脚本、某个只出现在这台机器上的日志目录，或不想强加给团队的 IDE 配置。

```bash
# 定位当前仓库的 exclude 文件，worktree 和子模块里路径可能不同
git rev-parse --git-path info/exclude

# 追加一条仓库内个人规则
echo 'scratch-notes.md' >> "$(git rev-parse --git-path info/exclude)"
```

注意 `git rev-parse --git-path` 在仓库子目录下会返回相对路径（如 `../.git/info/exclude`），所以用 `$(...)` 包起来最稳妥。改完立刻生效，不需要额外配置。与 `.gitignore` 一样，`.git/info/exclude` 里的 `!` 也能取反全局规则，但无法把已被排除父目录里的文件重新包含。还有一点：它是本地文件，别指望它保护密钥或团队约定——`.env` 依旧要写进项目级 `.gitignore`。

## 验证与排错

```bash
git check-ignore -v .DS_Store .env.local node_modules .vscode/settings.json scratch-notes.md
```

`-v` 输出的每行格式为 `来源文件:行号:规则<TAB>路径`，第一列直接标出命中的是哪一层：`.gitignore`、`.git/info/exclude` 还是全局路径。普通规则命中的文件会被忽略；`.vscode/settings.json` 命中的是 `!` 例外行，说明它没有被忽略——对这一个文件单独运行不带 `-v` 的 `git check-ignore` 不会列出它（退出码 1 表示没有路径被忽略，0 表示至少有一个被忽略）。

忽略规则只对未跟踪文件生效。已经被 `git add` 或提交的文件不会因为新增规则自动取消追踪，需要先从索引中移除并保留本地文件：

```bash
git rm -r --cached <file>
```

## 结语

判断一条忽略规则放哪一层，看它属于谁：整个团队都要遵守、随代码库演进的写项目级 `.gitignore`；只和这个仓库有关、但只有你自己在意的写 `.git/info/exclude`；换一台机器、换一个仓库依然成立的写全局。`.env` 这类含密钥的文件始终在项目级显式忽略，因为这份约定必须由整个仓库的协作者共享。

## 延伸阅读

- [Git 取消追踪与仓库解绑](git-untrack-and-unlink.md)：`git rm --cached` 与仓库解绑的完整用法
- [Git 入门：从安装到第一次推送](git-quickstart.md)：安装、初始化与 `.gitignore` 基础
