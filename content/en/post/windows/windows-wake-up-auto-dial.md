---
title: Redial automatically after Windows wakes from sleep
slug: windows-wake-up-auto-dial
date: 2026-01-28T00:00:00+08:00
description: Use Task Scheduler to watch Kernel-Power event 107 and run rasdial automatically once Windows wakes from sleep, plus how to rule out the network adapter's power management when the connection still fails.
tags:
  - windows
  - configuration
  - troubleshooting
  - network
  - shortcut
categories:
  - windows
---

A PPPoE broadband connection does not redial by itself when Windows wakes from sleep, so every wake costs one manual click. Task Scheduler can watch for the wake event and fire `rasdial` instead, which suits desktops whose dial-up account is fixed on the machine, or laptops that stay plugged in.

## Dial from the command line

`rasdial` runs from CMD or PowerShell, and the same call can live in a script, a shortcut or a scheduled task that the system invokes. The format:

```text
rasdial "Broadband Connection" username password
```

For quick manual dialling, create a desktop shortcut and replace `Broadband Connection` with the name of the connection you actually created. Note that the password then sits in the shortcut in plain text, readable by anyone with access to the machine. If that matters, put `*` in place of the password and let Windows prompt for it on each run:

```text
rasdial "Broadband Connection" 505 *
```

## Watch the wake-up with an event trigger

Windows has no graphical trigger preset for "run this program after waking from sleep", but an event trigger in Task Scheduler reaches the same end indirectly.

Press `Win + R`, type `taskschd.msc` to open Task Scheduler, then click **Create Task** in the right-hand pane.

### General

- Name: `WakeAndConnect`
- Tick **Run with highest privileges**
- Set **Configure for** to Windows 10 or Windows 11

### Triggers

Click **New**, set **Begin the task** to **On an event**, choose **Custom** under Settings, then click **Edit Event Filter** → the **XML** tab, tick **Edit query manually**, and paste:

```xml
<QueryList>
  <Query Id="0" Path="System">
    <Select Path="System">*[System[Provider[@Name='Microsoft-Windows-Kernel-Power'] and EventID=107]]</Select>
  </Query>
</QueryList>
```

Set **Delay task for** below to `15 seconds` so the network adapter has time to initialise.

`Kernel-Power` event 107 is written when the system resumes from sleep or hibernation, which tracks the act of waking more closely than **On workstation unlock** does.

### Actions

Click **New** and set the action to **Start a program**:

- Program/script: `rasdial`
- Add arguments: `"Broadband Connection" username password`

The connection name needs double quotes around it, with a single space between the three parts.

> If the system cannot find `rasdial`, use the full path instead, for example `C:\Windows\System32\rasdial.exe`.

### Conditions

Clear **Start the task only if the computer is on AC power**, otherwise nothing runs while a laptop is on battery.

### Settings

Tick **Allow task to be run on demand** and clear **Stop the task if it runs longer than**. Dialling finishes instantly, so no timeout is needed.

## Still offline after waking? Check the adapter's power management

If the task does run but the network does not come up, the usual cause is the adapter failing to resume rather than a bad dial command.

Device Manager → Network adapters → your adapter → Properties → Power Management, then clear:

```text
Allow the computer to turn off this device to save power
```

Also confirm that power options allow wake timers:

```text
powercfg.cpl → Change plan settings → Change advanced power settings → Sleep → Allow wake timers → Enable
```

## UI label reference

| Label                                                 | Role                                                   |
| :---------------------------------------------------- | :----------------------------------------------------- |
| Task Scheduler                                        | The console behind `taskschd.msc`                       |
| Create Task                                           | Starts a new task definition in the right-hand pane    |
| Triggers                                              | Tab holding when the task starts                       |
| On an event                                           | The trigger type used here                             |
| Actions                                               | Tab holding what the task runs                         |
| Start a program                                       | The action type used here                              |
| Conditions                                            | Tab holding the AC power constraint                    |
| Power Management                                      | Tab under the adapter's Properties in Device Manager   |
| Allow the computer to turn off this device to save power | The checkbox cleared in that tab                     |

## Conclusion

The event trigger decides *when* to dial, `rasdial` decides *how*, and the adapter's power management decides *whether the dial gets anywhere* — get all three right and the network returns on its own after a wake. A password written in plain text in the arguments is a leak risk, so on a shared machine swap it for `*` and type it in each time.

## References

- [Getting Started with PowerShell 7](pwsh/pwsh-intro/index.md): the pwsh you need to script this
- [Installing and Configuring Sysmon End to End](sysmon-install-config/index.md): another approach that leans on a system service
