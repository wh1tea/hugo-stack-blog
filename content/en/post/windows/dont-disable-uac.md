---
title: The Cost of Turning Off UAC
slug: dont-disable-uac
date: 2022-01-13T09:48:00+08:00
description: "Setting EnableLUA to 0 makes every program run as administrator by default. The cost: the only confirmation point is gone, some Store apps will not open, and the luafv driver fails to load."
tags:
  - windows
  - uac
  - security
categories:
  - windows
---

The common advice online for "make every program run as administrator by default" is to change one registry value:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
    EnableLUA = 0
```

After a reboot the UAC prompt really is gone. The cost is larger than it looks.

## What normal looks like

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
  Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
Get-Service luafv
```

Measured on Windows 11: `EnableLUA = 1`, `ConsentPromptBehaviorAdmin = 5` (the default — ask when an administrator elevates), and the `luafv` service `Running / Automatic`. `luafv` is the file and registry virtualisation driver behind UAC, so its state is a direct signal of whether UAC is working.

## Cost one: the only confirmation point is gone

That dialog was the single moment you got to confirm that a program was about to change the system. With `EnableLUA = 0`, any process can write `HKLM`, install services and modify drivers directly, and the system no longer distinguishes standard users from administrators.

## Cost two: "Run as administrator" disappears

Every process is already elevated, so the menu entry is not shown at all — and there is no way left to elevate one particular program.

## Cost three: some apps stop opening

- Under a standard user, Store apps such as Calculator and Photos report "This app has been blocked for your protection" or simply close.[^1]
- The system log fills with `luafv` service start failures and "This driver has been blocked from loading", because turning UAC off disables its virtualised filesystem.[^2]

## What to do if you only want fewer prompts

Do not disable UAC itself; change how it behaves instead:

| Registry value                   | Meaning                                                     |
| :------------------------------- | :---------------------------------------------------------- |
| `ConsentPromptBehaviorAdmin = 0` | Elevate without a prompt (UAC is still on, the boundary stays) |
| `ConsentPromptBehaviorAdmin = 5` | The default — ask every time                                 |
| `PromptOnSecureDesktop = 0`      | Do not switch to the secure desktop for the prompt; other programs can then simulate a click, not recommended |

To make one program elevate every time, use a different mechanism: right-click the shortcut → Properties → Compatibility → tick "Run this program as an administrator", or create a task in Task Scheduler that runs with the highest privileges.

## Turning it back on

Set `EnableLUA` back to `1` and reboot, then check under Control Panel → User Accounts → Change User Account Control settings that the slider is not all the way down at "Never notify".

## Conclusion

`EnableLUA = 0` fixes an annoyance and buys you no confirmation point plus broken apps. To reduce the interruptions, adjust `ConsentPromptBehaviorAdmin`; to elevate a single program, use the shortcut's properties. Leave UAC itself alone.

## References

- [Installing and configuring Sysmon](sysmon-install-config/index.md): using administrator rights to record system events
- [The Windows development environment](dev-env-map.md): which operations run into permissions

[^1]: [Fixing Calculator and Photos refusing to open for standard users after UAC is disabled](https://www.php.cn/faq/2982361.html)

[^2]: [System log shows the luafv service failing to start: this driver has been blocked from loading](https://cloud.tencent.cn/developer/article/2446313)
