---
title: Configuring GitHub SSH Authentication
slug: git-github-ssh
date: 2025-09-05
description: git remote set-url origin git@github.com:username/repository.git
tags:
  - github
  - ssh
categories:
  - git
---

GitHub disabled password authentication long ago, so pushing over HTTPS fails outright with `Authentication failed` even when the password is right. An SSH key gives you password-free pushes from then on; the price is generating a key and uploading the public half once per machine. The steps below — generating an SSH key, starting ssh-agent and uploading the public key — put `Permission denied (publickey)` behind you for good.

## Check for an existing key, then generate one

Start by looking at what is already there:

```bash
ls ~/.ssh
```

If there is no `id_ed25519`, generate a new pair with your email as the comment:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Press Enter all the way through (the passphrase can be left empty). Afterwards `~/.ssh` should hold two files: the private key `id_ed25519` (which stays local) and the public key `id_ed25519.pub` (which goes to GitHub).

## Start ssh-agent and load the key

The SSH agent is not started by default on Windows, so it has to be enabled by hand (in an administrator PowerShell):

```powershell
Set-Service -Name ssh-agent -StartupType Manual
Start-Service -Name ssh-agent
ssh-add $HOME\.ssh\id_ed25519
ssh-add -l    # Confirm the key is loaded
```

When entering the passphrase, check whether the numeric keypad is on — an empty passphrase is a common cause of authentication failure.

## Upload the public key to GitHub

Copy the public key:

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub | Set-Clipboard
```

Sign in to GitHub, go to **Settings → SSH and GPG keys → New SSH key**, give it any title (such as "Windows PC"), paste the key and save.

## Test the connection

```bash
ssh -T git@github.com
```

Seeing `Hi username! You've successfully authenticated...` means it is configured correctly.

## Switch the remote URL to SSH

Check the remote address of an existing repository:

```bash
git remote -v
# If it is HTTPS format, change it to SSH:
git remote set-url origin git@github.com:username/repository.git
```

A new repository with no remote attached gets one added directly:

```bash
git remote add origin git@github.com:username/repository.git
git push -u origin main
```

## Troubleshooting

| Symptom | Where to look |
| ------------------------------- | -------------------------------------------- |
| `Permission denied (publickey)` | Key not loaded into the agent, wrong passphrase, or public key not uploaded |
| `The agent has no identities` | `ssh-add` was not run, or the agent is not running |
| Still failing after configuring the key | Run `ssh -vT git@github.com` to see the authentication handshake in detail |

If you forget the key passphrase, reset it with `ssh-keygen -p -f ~/.ssh/id_ed25519`, or generate a new key and update GitHub.

## Conclusion

The cost of this setup is all up front: generate the key, load it into the agent, upload it to GitHub. After that, every `git push` and `git pull` on that machine stops asking for a password. The usual place to get stuck is an agent that was never started or a key that was never loaded — `ssh-add -l` tells you immediately whether there are no identities at all or there is one GitHub will not accept, which is far quicker than uploading the public key again and again.

## References

- [Configuring Git for Windows](git-for-windows.md): where the SSH client comes from
- [Troubleshooting GitHub Push Failures](github-push-failures.md): failures that can still happen after authentication works
- [Git Basics: From Install to First Push](git-quickstart.md): installation through to the first push
