---
title: PowerToys 干净重装：为什么 winget 不灵
slug: powertoys-clean-reinstall
date: 2026-11-20T00:20:00+08:00
description: 从 0.96.1 到 0.102.3290 的记录：用户级安装、右键菜单包、注册表残留，以及 winget 为什么认不出主程序。
tags:
  - windows
  - software
  - installation
  - pwsh
categories:
  - windows
---

PowerToys 0.96.1 出问题后，我打算卸载重装。它和普通软件不太一样：主程序是 per-user 安装，卸载项不在“应用和功能”里，winget 也认不出它。这篇只记这次从卸载到装好 0.102.3290 的关键步骤和坑。

## 先说结论

PowerToys 的 per-user 安装主要落在两个目录：

| 内容     | 位置                                 | 卸载时               |
| :------- | :----------------------------------- | :------------------- |
| 主程序   | `%LOCALAPPDATA%\PowerToys`           | 删                   |
| 个人设置 | `%LOCALAPPDATA%\Microsoft\PowerToys` | 有配置就留，没有就删 |

除了目录，还有三类东西要处理：

- 三个 MSIX（微软应用包格式）右键菜单包；0.102 还会多一个 `SparseApp`，都是正常组件。
- `HKCU\Software\Classes\CLSID`（CLSID 是 COM 类标识）下指向 `%LOCALAPPDATA%\PowerToys` 的预览、缩略图和右键扩展。
- `HKCU\Software\Microsoft\PowerToys` 的 `installed` 标记，以及 `AppUserModelId` 里的 PowerToys Run 标识。

只删主程序目录，CLSID 会留下断链，资源管理器的预览、缩略图或右键菜单可能报错。

## 卸载：顺序比命令重要

1. 先停掉所有 `PowerToys*` 进程。
2. 删掉所有 `*PowerToys*` 的 MSIX 包。删不掉就先重启 Explorer 再删。
3. 重启 Explorer，释放 shell 扩展 DLL（动态链接库）。
4. 删 `%LOCALAPPDATA%\PowerToys`、开始菜单快捷方式；设置目录按需保留。
5. 清 `HKCU\Software\Classes\CLSID` 下指向旧目录的项，再清 `AppUserModelId` 和 `installed`。
6. 重启一次，再装新版。

顺序是关键：**先停进程、再删 MSIX、重启 Explorer、然后删目录**。反过来容易被 DLL 占用，删到一半留下半套文件。

这台机器上没有 PowerToys 服务、计划任务或启动项，所以脚本不用管这三处；如果你在别的机器上做，先查一遍再删。

## winget 为什么不行

这次 winget 帮不上忙，有两个原因。

```text
winget install Microsoft.PowerToys
winget uninstall Microsoft.PowerToys
winget show Microsoft.PowerToys
winget list --name PowerToys
```

第一，**它认错了对象**。旧版主程序没有注册卸载项，winget 只看到三个 0.96.1 的 MSIX 右键菜单包。所以 `winget install Microsoft.PowerToys` 一直说“已安装、没有可用升级”，`winget uninstall` 也卸不到主程序。

第二，**它的源版本更旧**。这次检查时，`winget show Microsoft.PowerToys` 是 0.102.3101，而 GitHub 上已经是 0.102.3290。就算 winget 能装，也会装回旧版。

官方 `PowerToysUserSetup` 装完后，winget 倒是能看到主程序了：

```text
PowerToys (Preview) x64    XP89DCGQ3K6VLD    0.102.3290.0    msstore
```

但 `Microsoft.PowerToys` 这个源仍然是 0.102.3101。两个身份不要混用；以后更新用 PowerToys 设置里的检查更新，或继续从 GitHub 下 `PowerToysUserSetup`，不要用旧源覆盖。

## 安装与验证

从 GitHub Releases 下载 per-user 安装包，这次是：

```text
PowerToysUserSetup-0.102.3290.0-x64.exe
```

**用普通用户双击运行，不要“以管理员身份运行”。** 当前是 per-user 安装；用管理员可能装成 machine-wide，多出一份。

装完验证：

```powershell
(Get-Item "$env:LOCALAPPDATA\PowerToys\PowerToys.exe").VersionInfo.FileVersion
Get-AppxPackage *PowerToys* | Select-Object Name,Version
```

这次结果是 `0.102.3290.0`，MSIX 四个包也都是 0.102.3290，进程都从 `%LOCALAPPDATA%\PowerToys` 启动。再检查 CLSID 时，15 条全部指向存在的文件，没有断链。

`winget list --name PowerToys` 会同时看到 msstore 包和 MSIX 菜单包，这是正常的，不代表装了两份。

## 附录：PowerShell 清理脚本

没有个人配置时加 `-RemoveSettings`；有配置就去掉它，保留 `%LOCALAPPDATA%\Microsoft\PowerToys`。脚本会重启 Explorer，先保存手头工作。

```powershell
param(
    [switch]$RemoveSettings
)

$ErrorActionPreference = 'Stop'
$appDir = Join-Path $env:LOCALAPPDATA 'PowerToys'
$settingsDir = Join-Path $env:LOCALAPPDATA 'Microsoft\PowerToys'
$startMenu = Join-Path $env:APPDATA 'Microsoft\Windows\Start Menu\Programs\PowerToys (Preview)'

# 1. 停进程
Get-Process *PowerToys* -ErrorAction SilentlyContinue |
    Stop-Process -Force -ErrorAction SilentlyContinue
Start-Sleep -Seconds 2

# 2. 删 MSIX 菜单包
Get-AppxPackage *PowerToys* | Remove-AppxPackage -ErrorAction SilentlyContinue

# 3. 重启 Explorer，释放 DLL
Stop-Process -Name explorer -Force -ErrorAction SilentlyContinue
Start-Sleep -Seconds 2
if (-not (Get-Process explorer -ErrorAction SilentlyContinue)) {
    Start-Process explorer.exe
}
Start-Sleep -Seconds 1

# 再删一次，处理第一次被占用的情况
Get-AppxPackage *PowerToys* | Remove-AppxPackage -ErrorAction SilentlyContinue

# 4. 删程序目录和开始菜单
if (Test-Path $appDir) {
    try {
        Remove-Item $appDir -Recurse -Force -ErrorAction Stop
    } catch {
        Write-Warning "程序目录删不掉，重启后再跑一次：$appDir"
    }
}
if ($RemoveSettings -and (Test-Path $settingsDir)) {
    Remove-Item $settingsDir -Recurse -Force -ErrorAction SilentlyContinue
}
if (Test-Path $startMenu) {
    Remove-Item $startMenu -Recurse -Force -ErrorAction SilentlyContinue
}

# 5. 清指向旧目录的 CLSID
$clsidTargets = foreach ($key in Get-ChildItem 'HKCU:\Software\Classes\CLSID' -ErrorAction SilentlyContinue) {
    foreach ($sub in 'InprocServer32','LocalServer32') {
        $serverKey = Join-Path $key.PSPath $sub
        if (Test-Path $serverKey) {
            $server = (Get-Item $serverKey).GetValue('')
            if ($server -like "*$appDir*") {
                $key.PSPath
                break
            }
        }
    }
}
$clsidTargets | ForEach-Object {
    Remove-Item $_ -Recurse -Force -ErrorAction SilentlyContinue
}

# 6. 清 AppUserModelId
Get-ChildItem 'HKCU:\Software\Classes\AppUserModelId' -ErrorAction SilentlyContinue |
    Where-Object { $_.PSChildName -like '*PowerToys*' } |
    Remove-Item -Recurse -Force -ErrorAction SilentlyContinue

# 7. 去掉 installed 标记
Remove-ItemProperty 'HKCU:\SOFTWARE\Microsoft\PowerToys' -Name 'installed' -ErrorAction SilentlyContinue

Write-Host '清理完成。建议重启后再安装 PowerToys。'
```

## 延伸阅读

- [Windows 11 本地软件速查表](win11-software-cheatsheet.md)：本机还装了什么
- [Windows 开发环境](dev-env-map.md)：装的东西都落在哪一层
