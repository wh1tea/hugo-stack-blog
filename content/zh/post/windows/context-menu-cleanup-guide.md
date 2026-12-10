---
title: 如何清除右键菜单中选项
slug: context-menu-cleanup-guide
date: 2026-07-16
description: 以 Armoury Crate 留下的右键项为例，三种清理方式：软件内关闭、删注册表键、用第三方右键管理工具，按「是否还在用这个软件」选。
tags:
  - asus
  - armoury-crate
  - context-menu
  - registry
  - system-optimization
categories:
  - windows
---

> 桌面或文件夹上右键时多出一个 “Armoury Crate” 或 “游戏库” 选项，通常是装了华硕奥创智控中心（Armoury Crate）留下的。它不影响系统性能，只是把菜单拉长。清理有三条路：软件里关掉开关、删注册表键、用第三方右键管理工具，按「是否还在用这个软件」选。[^1]

**Armoury Crate** 是华硕为其 ROG、TUF 等系列产品开发的一体化系统控制软件，用于管理灯光、性能模式、驱动更新等。安装后，它默认会在系统右键菜单中添加一个快捷入口；不再用它，或者嫌菜单项多余时，就有必要清掉。

## 问题现象

右键菜单中出现的 “Armoury Crate” 或 “游戏库”（gamelibrary）选项，通常位于菜单的中下部，点击后会直接打开 Armoury Crate 主界面。这个选项由华硕的 shell 扩展注册在系统注册表中，即使卸载了主程序，有时注册表键值仍会残留，导致菜单项依然存在。

## 解决方法

### 方法一：在 Armoury Crate 软件内直接关闭（推荐保留软件的用户）

如果你目前仍在使用 Armoury Crate，并且不希望卸载它，那么通过软件自带的设置来关闭右键菜单是最安全、最干净的做法。步骤如下：

1. 打开 **Armoury Crate** 软件（可以从开始菜单或桌面快捷方式启动）。
2. 在左侧菜单栏中找到 **设置**（通常是一个齿轮图标），点击进入。
3. 切换到 **游戏库（Game Library）** 选项卡。
4. 找到 **快捷菜单** 或 **右键菜单** 相关的开关，将其 **关闭** 或 **取消勾选**。
5. 关闭设置窗口，右键菜单中的选项会立即消失（有时需要重启资源管理器或重新登录）。

这种方法不会影响软件的其他功能，日后如有需要也可以随时重新开启。

> 其他：官方卸载工具在[Armoury Crate Uninstall Tool](https://armoury-crate.com/#download)

### 方法二：通过注册表编辑器彻底删除（适合已卸载软件但仍有残留）

如果你已经通过控制面板或卸载工具移除了 Armoury Crate，但右键菜单项依然顽固存在，则可能是注册表中的对应键值没有被清理。此时可以手动删除注册表项，操作如下：

> **警告**：修改注册表存在风险，请务必按照步骤操作，不要删除无关项。建议提前备份注册表。

1. 按下键盘上的 **Win + R** 组合键，打开“运行”对话框。
2. 输入 `regedit` 并按下回车，打开注册表编辑器。
3. 在顶部的地址栏中复制并粘贴以下路径，然后按回车快速定位：

   ```text
   HKEY_CLASSES_ROOT\Directory\Background\shell\gamelibrary
   ```

4. 在左侧导航树中找到名为 **gamelibrary** 的文件夹（即 shell 下的子项）。
5. 鼠标右键点击该文件夹，选择 **删除**，在弹出的确认提示中点击“是”。
6. 关闭注册表编辑器，**重启电脑**（或重启资源管理器），右键菜单中的选项就会消失。

> **备选路径**：如果上述路径找不到，也可以检查以下位置是否存在类似项：
>
> - `HKEY_CLASSES_ROOT\Directory\shell\gamelibrary`
> - `HKEY_CURRENT_USER\Software\Classes\Directory\Background\shell\gamelibrary`
>
> 不同版本的华硕软件可能注册位置略有差异，但通常都在 `shell` 下以 `gamelibrary` 命名。

### 方法三：使用第三方右键管理工具（操作最简单，新手友好）

如果你不想手动操作注册表，或者对系统底层修改不太放心，可以使用专门的右键菜单管理工具。这些工具提供图形化界面，可以轻松启用/禁用任意菜单项。

推荐以下两种常用工具：

- **火绒安全软件[^2]**：内置“右键管理”功能，可单独禁用 Armoury Crate 相关项，操作直观，且免费。
- **Geek Uninstaller[^3]**：虽然主要用于卸载，但其“右键菜单管理”模块也能快速删除不需要的项。

**通用操作步骤**（以火绒为例）：

1. 下载并安装火绒安全软件。
2. 打开火绒主界面，点击左侧的 **安全工具**。
3. 找到并点击 **右键管理** 工具。
4. 在列表中找到与 `Armoury Crate` 或 `gamelibrary` 相关的条目。
5. 点击右侧的 **禁用** 或 **删除** 按钮即可。

使用这类工具的好处是操作简单，且支持一键恢复，即便误操作也能轻松撤回。

## 方法对比

| 方法       | 适用场景               | 难度   | 风险             | 效果                |
| :--------- | :--------------------- | :----- | :--------------- | :------------------ |
| 软件内关闭 | 仍在使用 Armoury Crate | 简单   | 无               | 立即生效，可逆      |
| 注册表删除 | 已卸载但残留           | 中等   | 中（误删风险）   | 彻底清除，需重启    |
| 第三方工具 | 所有用户，尤其新手     | 最简单 | 低（工具可恢复） | 即时禁用/删除，可逆 |

## 常见问题与建议

**Q：我怎么知道自己是否还安装了 Armoury Crate？**  
A：可以在开始菜单中搜索“Armoury Crate”，如果找到图标则说明已安装。或者查看任务栏右下角是否有奥创的托盘图标。

**Q：我使用的是华硕的 ROG 还是 TUF / 飞行堡垒，有区别吗？**  
A：Armoury Crate 适用于华硕全系游戏产品（ROG、TUF、飞行堡垒等），右键菜单的行为是一致的，上述方法通用。不过部分较老机型可能使用的是旧版“ROG Gaming Center”，但处理方式类似。

**Q：删除注册表项后，会影响系统的其他功能吗？**  
A：只删除 `gamelibrary` 这一项，不会影响系统正常运行。但如果你误删了其他键值，可能会导致软件异常。建议严格按照提供的路径操作。

**Q：如果我未来又想恢复这个菜单项怎么办？**  
A：如果使用方法一关闭，重新开启即可；如果使用方法二删除，需要重新安装 Armoury Crate 才能恢复；如果使用方法三禁用，在工具中重新启用即可。

## 附：百度网盘与夸克网盘的右键项

网盘类软件会同时注册 `shell` 和 `shellex\ContextMenuHandlers` 两处，删掉后程序本身不受影响，只是右键入口消失。下面这份 `.reg` 直接用删除语法（方括号开头的减号表示删除）：

```text
Windows Registry Editor Version 5.00

;; 夸克网盘
[-HKEY_CLASSES_ROOT\*\shell\QuarkCloudDrive.upload]
[-HKEY_CLASSES_ROOT\Directory\shell\QuarkCloudDrive.backup]
[-HKEY_CLASSES_ROOT\Directory\shell\QuarkCloudDrive.upload]

;; 百度网盘
[-HKEY_CLASSES_ROOT\*\shellex\ContextMenuHandlers\YunShellExt]
[-HKEY_CLASSES_ROOT\*\shell\YunShellExplorerCommand]
[-HKEY_CLASSES_ROOT\Directory\shellex\ContextMenuHandlers\YunShellExt]
[-HKEY_CLASSES_ROOT\Directory\shell\YunShellExplorerCommand]
```

存成 `.reg` 文件后双击导入即可；导入前先选中对应注册表项导出备份，删错了可以直接导回来。`HKEY_CLASSES_ROOT` 下的写入需要管理员权限，UAC 弹窗要允许。

## 结语

右键菜单里的 Armoury Crate 项不影响系统性能，只是把菜单拉长。仍在用软件就走方法一，已卸载只剩余项就走方法二，不想碰注册表就走方法三——三种都能回退，区别只在「可逆」靠软件开关、导回备份的注册表，还是靠工具里的启用按钮。[^4]

## 延伸阅读

- [为右键菜单“新建”添加 Markdown 文件类型](add-md-to-context-menu.md)：反过来给菜单加项
- [手动修复注册表图标路径](fix-registry-display-icon/index.md)：按 GUID 找图标路径

[^1]: [Armoury Crate 官方支持页面](https://www.asus.com/cn/support/FAQ/1044459/)

[^2]: [火绒安全](https://www.huorong.cn/)

[^3]: [Geek Uninstaller 官方下载](https://geekuninstaller.com/)

[^4]: [Windows 注册表基础操作指南 - Microsoft 支持](https://support.microsoft.com/zh-cn/windows)
