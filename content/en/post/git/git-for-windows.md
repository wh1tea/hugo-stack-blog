---
title: Configuring Git for Windows
slug: git-for-windows
date: 2026-07-13
description: A complete reference for installing and configuring Git for Windows — SSH client choice, HTTPS transport backends, line endings, the filesystem cache, symlinks, and sensible Git init defaults.
tags:
  - windows
  - ssh
  - https
  - configuration
categories:
  - git
---

Three choices in the Git for Windows installer shape the experience for a long time afterwards: the SSH client, the HTTPS transport backend and line endings. Most people press Enter all the way through, then run into `ssh` not finding a key, line endings that keep changing, or `git status` getting slower on a large repository — and only then trace it back here. The three are covered in turn below, each with a recommended value.[^1]

## Choosing an SSH client

When installing Git for Windows you can pick either **Bundled OpenSSH** or **External OpenSSH** as the SSH client. The two differ noticeably in capability, configuration and intended use.[^2]

### Bundled OpenSSH

The OpenSSH implementation shipped with Git for Windows, installed at `C:\Program Files\Git\usr\bin\ssh.exe`.[^3]

Characteristics: it comes with Git and needs no extra setup, the OpenSSH version tracks the Git version, it bundles the full `ssh`, `ssh-add`, `ssh-agent` and `ssh-keygen` toolset, and it is on Git's PATH by default.

The upside is that it works out of the box and is highly compatible with Git, which suits users unfamiliar with system configuration or throwaway development environments. The cost is that the version may lag the official OpenSSH, and it does not share SSH configuration with Windows, so it is easy to end up with one set of config for Git and another for everything else.

When to use it: beginners, environments that only need the SSH operations Git provides such as `git clone` and `git push`, and setups that would rather not depend on external tools.

### External OpenSSH

Use the OpenSSH client already installed on the system, normally the one built into Windows 10/11 at `C:\Windows\System32\OpenSSH\ssh.exe`, or another implementation installed by hand.

Characteristics: it uses the OpenSSH client built into Windows 10/11 (version 1803 and later), and Git goes through the `ssh.exe` on the system PATH; Windows OpenSSH can also register `ssh-agent` as a system service that manages keys automatically. The shortcoming is that the bundled version may lack tools such as `ssh-copy-id` and `sshd`.

The upside is that SSH keys and config files are shared by Git, VS Code and the terminal, so there is no duplicated configuration; the version stays current with system updates, and integration with system-level tools such as smart cards and GPG agents is better. The cost is that you have to enable the Windows optional feature by hand, may need to set the `GIT_SSH` environment variable, and some tools Git depends on have to be installed separately.

When to use it: environments that need to share SSH configuration with other tools, and environments already using the Windows or a third-party SSH client.

### Configuring External OpenSSH

```bash
# 1. Confirm OpenSSH is installed on the system
ssh -V

# 2. Point Git at External OpenSSH
setx GIT_SSH C:\Windows\System32\OpenSSH\ssh.exe

# 3. (Optional) Enable the SSH Agent to manage keys automatically
sc config ssh-agent start=auto
net start ssh-agent
```

### Comparing the two clients

| Dimension | Bundled OpenSSH | External OpenSSH |
| ---------- | ---------------- | -------------------- |
| Learning curve | Low, works out of the box | Medium, some configuration needed |
| System integration | Runs standalone | Shares config with the system |
| Tool completeness | Full toolset | May be missing some tools |
| Version updates | With Git | With Windows Update |
| Recommended for | Beginners, simple setups | Experienced users, complex environments |

For simplicity pick Bundled; for flexibility and system integration pick External.

## HTTPS transport backend

Git for Windows offers two HTTPS transport backends: the OpenSSL Library and Windows Secure Channel (Schannel).

### OpenSSL Library

Handles HTTPS connections with the standalone OpenSSL library that ships with Git. The upside is behaviour identical to Linux/macOS, more room for cipher choices and custom TLS configuration, and easier handling of special cases such as self-signed certificates. The cost is that the CA certificate bundle (`ca-bundle.crt`) has to be maintained by hand, the installer is larger, and it does not integrate with Windows certificate management.

### Windows Secure Channel (Schannel)

Handles HTTPS connections with the native Windows secure channel library. The upside is deep integration with the Windows certificate store, so certificates update automatically with Windows Update and need no manual maintenance, and the installer is lighter. The cost is behaviour that differs from Linux/macOS and weaker custom TLS capability.

### Summary

| Feature | OpenSSL | Schannel |
| ------------ | ------------------------- | -------------------------- |
| Implementation | Standalone open-source library bundled with Git | Native Windows crypto library |
| Certificate management | Relies on Git's CA bundle | Uses the system certificate store |
| Certificate updates | Manual, or with Git updates | Automatic, with Windows Update |
| Cross-platform consistency | High | Lower (Windows only) |
| Configuration flexibility | High (supports custom certificates) | Lower (depends on system defaults) |
| Install size | Larger (includes the OpenSSL binaries) | Lighter |

### How to configure it

It can be chosen in the installer wizard, and changed later with:

```bash
# Use OpenSSL
git config --global http.sslBackend openssl
git config --global http.sslCAInfo /path/to/ca-bundle.crt  # Optional, custom certificate

# Use Schannel
git config --global http.sslBackend schannel
```

> **Tip:** For public hosting services such as GitHub and GitLab, Schannel is enough — simple configuration and automatic certificate updates. On an intranet with self-signed certificates, OpenSSL is the more flexible choice.

## Line endings

### Background

Different operating systems use different end-of-line characters:

- Windows: CRLF (`\r\n`)
- Linux / macOS: LF (`\n`)

When people collaborate across platforms, inconsistent line endings make Git see file changes that are not there, or cause formatting problems in tools.

### Git configuration options

Git manages line endings through the following settings.

`core.autocrlf`:

| Value | On commit | On checkout | When to use |
| ------- | --------- | --------- | ---------------- |
| `true` | CRLF → LF | LF → CRLF | Windows |
| `input` | CRLF → LF | No conversion | Linux/macOS |
| `false` | No conversion | No conversion | Projects needing fine control |

`core.eol` sets the line ending used on checkout: `lf`, `crlf` or `native` (the operating system default).

### Recommended: `.gitattributes` (best practice)

A project-level setting that takes precedence over `core.autocrlf`; once committed to the repository it guarantees consistency across the team:

```bash
# .gitattributes
# Text files all use LF
*.txt    text eol=lf
*.js     text eol=lf
*.py     text eol=lf
*.java   text eol=lf
*.json   text eol=lf
*.md     text eol=lf
*.html   text eol=lf
*.css    text eol=lf

# Binary files get no line-ending handling
*.png    binary
*.jpg    binary
*.gif    binary
*.pdf    binary
```

Set the global default by system:

```bash
# Windows users
git config --global core.autocrlf true

# Linux/macOS users
git config --global core.autocrlf input
```

For a project with existing history, commit `.gitattributes` and then run a one-off renormalisation:

```bash
# Run after committing .gitattributes
git add --renormalize .
git commit -m "Normalize line endings"
```

### Key points

- Prefer `.gitattributes`: project-level control that every collaborator is forced to follow
- Store LF in the repository: LF is the standard on Linux/macOS and in most tools, and it is simpler
- Always mark binary files with `binary` so Git does not apply line-ending conversion to them
- Match your editor: set `"files.eol": "\n"` in VS Code

## Additional configuration

### Filesystem cache

On large repositories or on Windows, the following settings noticeably improve Git's performance:

```bash
git config --global core.fscache true      # Fewer direct filesystem accesses
git config --global core.preloadIndex true # Faster index operations
```

`core.fscache` is enabled by default in Git for Windows, and on Linux/macOS it normally needs no manual setting. It suits large repositories or frequent `git status` runs, and costs a little more memory.

### Symbolic links

```bash
# Enable symlink support globally
git config --global core.symlinks true
```

On Windows there are three prerequisites: version 1703 or later, Developer Mode enabled or the terminal running as administrator, and an NTFS filesystem (FAT32 does not support it). Separately, the Git for Windows installer can enable or disable symlink support, and it is disabled by default.

To verify that symlinks are recorded correctly:

```bash
ln -s target_file symlink_file
git add symlink_file
git commit -m "Add symlink"
git ls-files --stage  # 120000 in the output means a symlink
```

### Other useful settings

```bash
# Skip index hash computation (Git 2.34+)
git config --global index.skipHash true

# Case-insensitive filesystem (Windows/macOS)
git config --global core.ignoreCase true
```

## Git setup and basic configuration

### Check the installation

```bash
git --version
```

If it is not installed, download the installer from [git-scm.com](https://git-scm.com/), or use `winget install Git.Git`.

### Set your user details

Git needs a user name and email on first use; both are recorded in every commit:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify the settings
git config --global --list
```

These settings are written to `~/.gitconfig`, which can be read or backed up directly. A full `~/.gitconfig` with the Git LFS filter looks like this (the identity part uses placeholder values):

```ini
[filter "lfs"]
    clean = git-lfs clean -- %f
    smudge = git-lfs smudge -- %f
    process = git-lfs filter-process
    required = true

[user]
    name = John Smith
    email = John.Smith@example.com
```

### Initialise a repository

```bash
cd /path/to/your/project
git init
```

This creates a hidden `.git` folder in the project directory, which is what makes it a Git repository.

### Adding and committing

```bash
# Check file status
git status

# Add files to the staging area
git add .                  # Add every file
git add specific_file.py   # Add a single file

# Commit
git commit -m "Initial commit"
```

### Creating `.gitignore`

Keep temporary files, dependency packages and other things out of the repository:

```bash
# Example for a Python project
__pycache__/
*.pyc
*.pyo
env/
venv/
.env
*.egg-info/
dist/
build/

# IDE and system files
.vscode/
.idea/
*.log
*.bak
*.swp
.DS_Store
Thumbs.db
```

### Connecting a remote

```bash
# Link the remote repository
git remote add origin https://github.com/username/repository.git

# Push the code
git push -u origin main
```

The first push needs a GitHub login, or an access token or SSH key set up in advance. The full SSH route is covered in [Configuring GitHub SSH Authentication](git-github-ssh.md).

## Conclusion

Each of the three installer choices has one default answer. For the SSH client, ask whether the configuration needs sharing with other tools on the system — the trade is one set of keys or two. For the HTTPS backend, look at where certificates come from: public hosting is easier with Schannel, and only self-signed enterprise certificates need OpenSSL. For line endings, only `.gitattributes` really locks things down; `core.autocrlf` is a system-level convenience that cannot control the working tree.[^4]

The later sections — filesystem cache, symlinks, initialisation and commits — do not depend on any of those three, and are ordinary setup to fill in after installing.

[^1]: [Stack Overflow — Git with SSH on Windows](https://stackoverflow.com/questions/2499331/git-with-ssh-on-windows)

[^2]: [Git for Windows documentation — Using an external OpenSSH client](https://gitforwindows.org/using-an-external-openssh-client.html)

[^3]: [TYPO3 documentation — SSH Git Windows](https://docs.typo3.org/m/typo3/guide-contributionworkflow/main/en-us/Appendix/Windows/SSHGitWindows.html)

[^4]: [Git install Options and Their Meanings](https://gist.github.com/bhagatabhijeet/e08bec472c1a7ee9fb5414b3192b0d3b)
