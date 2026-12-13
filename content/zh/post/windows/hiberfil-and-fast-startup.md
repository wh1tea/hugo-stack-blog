---
title: hiberfil.sys 与快速启动：为什么「关机」没有真的关机
slug: hiberfil-and-fast-startup
date: 2026-11-28
description: 从 C:\hiberfil.sys 说起，讲清快速启动如何把内核会话写盘再读回，以及它对双系统 NTFS 只读、驱动更新不生效、C 盘空间的真实影响，附 powercfg 命令与验证方法。
tags:
  - windows
  - hibernation
  - fast-startup
  - dual-boot
  - power-management
categories:
  - windows
---

在启用了快速启动的 Windows 上点「关机」，内核会话并没有被销毁，而是被序列化进 `C:\hiberfil.sys`，下次开机原样读回。这篇文章讲清这个文件里存了什么、哪些操作会绕过它，以及开发者为什么会因此撞上 NTFS 分区只读、驱动更新不生效这类看似无关的问题。

## hiberfil.sys 里装的是什么

`C:\hiberfil.sys` 是休眠镜像文件，只在休眠（Hibernate）和快速启动（Fast Startup）两种路径下写入，作用是持久化内存状态。它是隐藏的系统文件，归系统所有，资源管理器里看不到，也不能手动删除。

体积不由用户说了算，而是靠百分比参数间接控制：

| 参数 | 作用 | 约束 |
| :--- | :--- | :--- |
| `powercfg /h /size <n>` | 按物理内存的百分比设置上限 | `powercfg /h /?` 写明默认值不能小于 40，Learn 文档写的是 50 |
| `powercfg /h /type reduced\|full` | 精简 / 完整镜像 | 精简版只支持 hiberboot |
| `powercfg /h off` | 关闭休眠并释放文件 | 快速启动随之失效 |

实际体积随内存大小与系统配置浮动，几 GB 起步是常态。查看当前系统有没有这个文件（管理员终端）：

```powershell
Get-Item C:\hiberfil.sys -Force | Select-Object Length
```

## 关机、重启、休眠：三条不同的路径

| 操作 | 用户会话 | 内核会话 | 写入 hiberfil.sys |
| :--- | :--- | :--- | :--- |
| 休眠 | 保留 | 保留 | 是 |
| 关机（启用快速启动） | 注销 | 保留到下次开机 | 是 |
| 重启 | 注销 | 重建 | 否 |

### 快速启动是「注销 + 休眠内核」

关机时，Windows 先注销所有用户会话（应用程序进程全部结束），再把**内核会话与硬件驱动状态**序列化写入 `hiberfil.sys`，最后切断电源。下次开机跳过硬件初始化与驱动枚举，直接把镜像加载回 RAM。`hiberfil.sys` 里此刻只有内核态那部分，用户进程早在写盘前就没了。

这也是它和休眠的区别：休眠是把整份内存状态持久化，恢复后桌面上的东西还在原处；快速启动只保住内核，用户态一律重来。

驱动侧能区分这两种恢复路径：系统 set-power IRP（`IRP_MN_SET_POWER`）的 `Power` 成员会告诉驱动这次是快速启动还是从休眠唤醒[^1]。

### 重启会清空这一切

重启完全绕过快速启动，走完整的冷启动流程：重建内核会话、重新枚举设备、重新加载驱动。这是它和「关机」最实质的区别——后面所有排障建议都建立在这一条上。

## 开发者视角的三个影响

### 内核态残留导致更新不生效

只要一直用「关机」，内核内存和驱动状态就一直是上次开机那一份。装完系统补丁、更新显卡驱动、改完内核相关注册表项之后如果只是关机再开，改动未必进入正在运行的内核，表现出来就是「明明装了却还是旧版本」。验证方法只有一个：重启之后问题是否消失。

### 双系统下 NTFS 分区变只读

快速启动会让 NTFS 卷带上休眠标记（dirty），卷上的元数据可能还有未落盘的改动。Linux 侧检测到这种状态会**拒绝读写挂载、强制只读**——`mount.ntfs-3g` 的行为就是如此，除非显式使用 `remove_hiberfile` 丢弃休眠文件，而那等于丢掉 Windows 里未保存的会话[^2]。

正确的解法是在 Windows 侧彻底关机一次，而不是在 Linux 侧硬挂只读：先禁用快速启动或休眠，再关机。

### SSD 磨损与启动速度，别高估

两个常被夸大的点：

- **写入磨损**：RAM 断电即清空，本身没有写入；每次关机写几 GB，对现代 SSD 的 TBW 而言可以忽略。
- **启动收益**：跳过内核与驱动初始化，对机械硬盘或老机器提升明显；NVMe 上通常只差几秒。

所以要不要留，取决于你更在意哪一头。开发机一般选「状态干净」。

## 用 powercfg 管理

以下命令都需要管理员终端。

### 先看当前状态

```powershell
powercfg /a
```

输出列出可用与不可用的睡眠状态，以及不可用的原因。一台已关闭休眠的 32 GB 开发机，节选如下：

```text
The following sleep states are available on this system:
    Standby (S3)

The following sleep states are not available on this system:
    Hibernate
        Hibernation has not been enabled.

    Fast Startup
        Hibernation is not available.
```

关键信息是 `Fast Startup` 的不可用理由是「Hibernation is not available」：快速启动依附于休眠，休眠一关，它自动失效。

### 关闭休眠，顺带回收空间

```powershell
# 关闭休眠与快速启动，系统会回收 C:\hiberfil.sys 占用的空间
powercfg /h off
```

### 只保留快速启动

```powershell
# 先把体积控制权交还系统，再切成精简镜像
powercfg /h /size 0
powercfg /h /type reduced
```

`/type reduced` 生成的是精简休眠文件，官方说明它只支持 hiberboot，够快速启动用，但不能做完整休眠。切换类型前必须先让系统接管默认体积（`/size 0`），否则会被判为完整镜像。

### 恢复默认

```powershell
powercfg /h on
```

### GUI 里的对应开关

`control` → 电源选项 → 选择电源按钮的功能 → 更改当前不可用的设置，最下方「启用快速启动」就是同一个开关。休眠被关掉后，这个勾选项会消失或置灰。

## 两个容易踩的细节

**`/size` 的下限有两个版本**：`powercfg /h /?` 说 40，Learn 文档说 50[^3]。写脚本时别把 40 当成保证值。

**`HiberbootEnabled` 可能与实际状态不一致**：这个注册表值记录的是「快速启动这个选项被勾选」，但只有休眠可用时才真正生效。禁用休眠后它仍可能保持 `1`：

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Power' |
    Select-Object HiberbootEnabled
```

看到 `1` 不代表快速启动在工作，`powercfg /a` 里 `Fast Startup` 那一行才是结论。

## 结语

快速启动用「内核态不重置」换几秒开机时间，代价是状态一致性。开发机上建议直接 `powercfg /h off`：省下几 GB 系统盘空间，也让每次重启都是干净的内核。想恢复时 `powercfg /h on` 就够了。

[^1]: [Microsoft Learn - Distinguishing Fast Startup from Wake-from-Hibernation](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/distinguishing-fast-startup-from-wake-from-hibernation)

[^2]: [mount.ntfs-3g(8) manual page](https://man.archlinux.org/man/mount.ntfs-3g.8)

[^3]: [Microsoft Learn - Powercfg command-line options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options)
