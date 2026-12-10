---
title: 为右键菜单“新建”添加 Markdown 文件类型
slug: add-md-to-context-menu
date: 2026-07-16
description: 让右键「新建」里出现 Markdown 文件的三种做法：手改注册表、导入 .reg、用 Typora 自带注册，附各自失效时的排查。
tags:
  - registry
  - typora
  - markdown
  - productivity
categories:
  - windows
---

Windows 右键菜单的“新建”里默认只有文本文档、Word 这些格式，没有 Markdown。每次新建都要手动改名加 `.md`，用久了很碍事。

把 `.md` 加进“新建”有三种做法：手改注册表最通用、导入 `.reg` 文件最省事、Typora 自带注册最省心（但实测未必成功）。三者改的是同一处注册表，任选其一即可。

## 方法一：手动修改注册表（最通用）

如果你对注册表操作不陌生，可以按以下步骤亲手添加。**操作前建议先导出注册表备份**，以防误操作。

1. **安装一个 Markdown 编辑器**（这里以 Typora 为例，若使用其他编辑器，稍后需替换对应的程序路径）。
2. 按下 `Win + R`，输入 `regedit` 并回车，打开注册表编辑器。
3. 在顶部地址栏粘贴或导航到：

   ```text
   Computer\HKEY_CLASSES_ROOT\.md
   ```

   （也可直接输入 `HKEY_CLASSES_ROOT\.md` 跳转）

4. 点击左侧的 `.md` 文件夹，在右侧找到`(Default)`项，双击打开，将其**数值数据**修改为 `Typora.md`（若使用其他编辑器，请填写对应的 ProgID，例如 Obsidian 可填 `Obsidian.md`）。
5. 在左侧 `.md` 文件夹上右键 → 新建 → **项（key）**，将新项命名为 `ShellNew`。
6. 选中 `ShellNew`，在右侧空白处右键 → 新建 → **字符串值**，命名为 `NullFile`（数值数据留空即可）。
7. 关闭注册表编辑器，**重启电脑**（或重启资源管理器）即可生效。[^1]

重启后，在桌面或文件夹内右键 → 新建，就能看到“Markdown 文件”选项了。新建的 `.md` 文件会默认用 Typora 打开（由第 4 步的关联决定）。

## 方法二：一键导入 `.reg` 文件（省心版）

如果觉得手动操作繁琐，可以直接将下面的内容保存为 `add_md_new.reg` 文件，双击导入即可。**注意**：以下脚本默认关联 Typora，且路径为常见安装位置。如果你的 Typora 装在非默认路径，请自行修改 `FriendlyAppName` 和 `FriendlyCache` 中的可执行文件路径。

```reg
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\.md]
@="Typora.md"

[HKEY_CLASSES_ROOT\.md\ShellNew]
"NullFile"=""

[HKEY_CLASSES_ROOT\Typora.md]
@="Markdown File"
"FriendlyCache"="D:\\Program Files\\Typora\\Typora.exe"
"FriendlyAppName"="Typora"

[HKEY_CLASSES_ROOT\Typora.md\DefaultIcon]
@="D:\\Program Files\\Typora\\Typora.exe,0"

[HKEY_CLASSES_ROOT\Typora.md\shell\open\command]
@="\"D:\\Program Files\\Typora\\Typora.exe\" \"%1\""
```

保存后双击，按提示确认导入，然后重启资源管理器即可。如果想改为 Obsidian 或其他编辑器，只需将上述 `Typora.md` 换成对应的 ProgID，并将程序路径修正为你电脑上的实际路径。

## 方法三：利用 Typora 的“一键注册”功能（最新版）

Typora 在较新版本中提供了图形化的注册选项，本应是最便捷的方式。打开 Typora，进入 **文件 → 偏好设置 → 通用**，在“文件关联”区域点击“**添加到右键菜单**”或类似按钮，理论上就能自动完成注册。

不过，我在实际测试时（版本 1.14.1-dev）点击后并未成功添加，原因可能与当前用户的权限或系统策略有关。**如果这个按钮对你无效**，请优先使用方法一或二，它们更可靠，且不依赖 Typora 的内部实现。

## 注意事项与扩展

- **权限问题**：修改 `HKEY_CLASSES_ROOT` 需要管理员权限。若导入 `.reg` 文件时提示失败，请右键选择“以管理员身份运行”注册表编辑器，或右键 `.reg` 文件选择“合并”时确保当前用户有写入权限。
- **关联其他编辑器**：如果你常用 Obsidian、VS Code 等，只需将上述注册表中的 `Typora.md` 替换为相应标识，并修改程序路径即可。例如 VS Code 的 ProgID 常为 `VisualStudioCode.md`，路径为 `"C:\Users\<用户名>\AppData\Local\Programs\Microsoft VS Code\Code.exe" "%1"`。
- **移除该功能**：如果后续不需要了，删除注册表中的 `HKEY_CLASSES_ROOT\.md\ShellNew` 项，并将 `.md` 的默认值恢复为 `txtfile` 或其他值即可。
- **多种 Markdown 编辑器共存**：若系统中安装了多个 Markdown 编辑器，右键新建的文件会由默认打开方式（即 `.md` 关联的程序）决定。你可以在任意 `.md` 文件上右键 → 打开方式 → 选择其他应用，勾选“始终使用此应用”来调整。

## 结语

三种做法的落点是同一处：`HKEY_CLASSES_ROOT\.md` 下的 `ShellNew` 键，以及 `.md` 默认值指向的那个 ProgID。所以「新建菜单里没有 Markdown」只有两种可能——`ShellNew` 没写进去，或者写进去了但当前用户没有对应权限。

排查按两步走：先 `reg query HKEY_CLASSES_ROOT\.md\ShellNew` 看键在不在；在的话再看 `NullFile` 是不是字符串值。两步都没问题就重启资源管理器，让 Explorer 重新读一次。

## 延伸阅读

- [如何清除右键菜单中选项](context-menu-cleanup-guide.md)：加错了怎么清
- [手动修复注册表图标路径](fix-registry-display-icon/index.md)：注册表里其他路径问题

[^1]: [Windows 注册表 ShellNew 项说明](https://learn.microsoft.com/en-us/windows/win32/shell/launch)
