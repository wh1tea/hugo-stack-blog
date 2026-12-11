---
title: Troubleshooting GitHub Push Failures
slug: github-push-failures
date: 2026-07-23T13:57:07+08:00
description: "Three classes of failure when git push to GitHub breaks: credentials that cannot be read, a proxy breaking the TLS handshake, and config scope misuse on a shared repository, with the full commands and fixes."
tags:
  - github
  - wsl
  - windows
  - proxy
categories:
  - git
---

Pushing to GitHub from both WSL and Windows succeeds only when four conditions hold at once: a Git identity is configured, credentials are readable, the network path works, and on a shared repository the config scope is right. The three investigations below each stalled at a different layer — the first was missing identity and credentials, the second was a proxy failing at the TLS handshake, and the third looked like a failure but the push had already succeeded, with a WSL-only path mixed into the local config.

## Scenario one: credentials cannot be read

### The error

The first `git push` complained about a missing identity:

```text
fatal: empty ident name (for <wh1tea_unix@wh1tea.localdomain>) not allowed
```

After configuring `user.name` and `user.email`, the next push failed on credentials instead:

```text
fatal: could not read Username for 'https://github.com': No such device or address
```

### Working through it

Layer by layer, identity first and then credentials:

1. Missing identity: the repository inside WSL had no Git identity configured; it was filled in by reusing the identity already present in the commit history
2. Missing credentials: the `gh` command did not exist, there was no SSH key, and `git config --global credential.helper` was empty — the WSL side had no credential source at all
3. Finding that the Windows side already had credentials: Git for Windows ships Git Credential Manager (GCM) and had already cached the GitHub account (`username=wh1tea`). The GCM program lives at `/mnt/d/Program Files/Git/mingw64/bin/git-credential-manager.exe`[^1]

WSL and Windows share a filesystem, so with a working credential cache already on the Windows side, git can simply be pointed at Windows' GCM — no re-authentication needed.

### Fix: a wrapper script calling Windows GCM

Configuring GCM directly as the credential helper fails:

```bash
git config --global credential.helper "/mnt/d/Program Files/Git/mingw64/bin/git-credential-manager.exe"
git push   # Error: /mnt/d/Program Files/Git/mingw64/bin/git-credential-manager.exe get: 1: /mnt/d/Program: not found
```

The cause: git runs the helper command through a shell, and the space in the path split `/mnt/d/Program Files/...` into two arguments. The fix is a wrapper script with no spaces in its path:

```bash
mkdir -p ~/.local/bin

cat > ~/.local/bin/git-credential-win << 'EOF'
#!/bin/sh
exec "/mnt/d/Program Files/Git/mingw64/bin/git-credential-manager.exe" "$@"
EOF

chmod +x ~/.local/bin/git-credential-win
git config --global credential.helper "$HOME/.local/bin/git-credential-win"
```

The next `git push` succeeds, with credentials supplied from the Windows GCM cache, and later pushes need no input.

## Scenario two: the proxy breaks the TLS handshake

### The error

The second push hit a completely different error, and retrying changed nothing:

```text
fatal: unable to access 'https://github.com/wh1tea/hugo-stack-blog.git/':
GnuTLS, handshake failed: The TLS connection was non-properly terminated.
```

### Working through it

The failure happened during the TLS handshake, which makes the proxy the first suspect:

1. Check the proxy environment variables: `env | grep -i proxy` turned up `https_proxy=http://127.0.0.1:7897` (a Clash-style proxy)
2. Test connectivity through the proxy: `curl -x http://127.0.0.1:7897 -I https://github.com` returned `HTTP/1.1 200 Connection established` — the proxy tunnel itself can be established
3. Test a direct connection bypassing the proxy: `curl --noproxy '*' -I https://github.com` returned `HTTP/2 200` — github.com is reachable directly, so the problem lies only in git going through the proxy
4. Conclusion: the GnuTLS implementation in Ubuntu's own git fails the handshake through this proxy, and the proxy environment variable is the culprit

A further test: Git on the Windows side failed to push as well (`Recv failure: Connection was reset`), which shows the proxy's forwarding to GitHub was itself unreliable at the time, not something limited to git inside WSL.

### Fix: push without the proxy

Three approaches, in ascending order of cost:

1. Bypass the proxy once:

```bash
env -u https_proxy git push
```

2. Push manually on the Windows side: run `git push` inside the repository directory on Windows, using Windows' credentials and network stack

3. The permanent fix: make git skip the proxy for github.com (the proxy environment variables stay in place, and all other traffic is unaffected):

```bash
git config --global http.https://github.com.proxy ""
```

## Scenario three: config scope on a shared repository

### The error

Running `git push` on the Windows side produced a red line that looked unrelated to the proxy:

```text
/home/wh1tea_unix/.local/bin/git-credential-win store: line 1: /home/wh1tea_unix/.local/bin/git-credential-win: No such file or directory
To https://github.com/wh1tea/hugo-stack-blog.git
   5ab5de5..3a0873a  master -> master
```

The first line is an error, yet the push output after it succeeded — the classic "fake failure".

### Working through it

1. Check the git proxy config on the Windows side: `git config --global --list`, `git config --system --list`, the user and machine environment variables, and the Git Bash and PowerShell profiles all showed no proxy — git on Windows was not going through a proxy at all
2. Inspecting the repository's `.git/config` revealed `[credential] helper = /home/wh1tea_unix/.local/bin/git-credential-win`, the path of the credential wrapper script created for WSL in scenario one
3. Reproducing with `git push --dry-run`: the push succeeded under both Git Bash and PowerShell, but every time an attempt was made to run the nonexistent helper first, which reported an error

### Root cause

The repository lives on the D: drive and is shared by WSL and Windows, so both sides read `.git/config` (the local config). The WSL-only path was written into the local config while setting up credentials, and that path does not exist on Windows; git runs credential helpers as a chain, so when one helper fails it falls back to the next (Windows' GCM), credentials are obtained as usual, and the push actually succeeds — the red text is just noise.

### Fix: split the config by scope

Move the WSL-only helper into WSL's global config, delete it from the local config, and Windows stops reporting the false error:

```bash
# On the WSL side
git config --global credential.helper "$HOME/.local/bin/git-credential-win"
# In the repository
git config --local --unset credential.helper
```

## Layered troubleshooting

The three errors land on four different layers, and this table can be followed downwards one layer at a time:

| Layer | What to check | Conclusion here |
| :--- | :-------------------------------------------------- | :------------------------------------ |
| Identity | `git config user.name` / `user.email` | Not configured → filled in |
| Credentials | `git config --global credential.helper`, `gh auth` | No credentials in WSL → reuse GCM |
| Network | `curl -I https://github.com` (direct vs proxy) | Proxy TLS handshake failure |
| Config | `git config --local --list`, inspect the repository's `.git/config` | WSL-only helper in local → moved to global |

The key lessons:[^2]

- `curl` is the best tool for separating network-layer from application-layer problems: if a direct connection works and the proxy tunnel works but git fails, the cause is almost certainly TLS compatibility between git and the proxy
- WSL and Windows share the credential cache, so reusing Windows' GCM is preferable to authenticating twice; wrap the helper in a script when the path contains spaces
- `https_proxy` is the prime suspect for TLS errors — verify quickly with `env -u https_proxy git push` first
- Red error text does not mean the push failed: credential helpers run as a chain and a single failure falls back automatically; reproduce safely with `git push --dry-run`
- On a repository shared by WSL and Windows, the local config applies to both sides, so never put WSL-only paths in it; split by scope, WSL-specific settings into WSL's global config and Windows-specific ones into Windows' global config
- PowerShell renders progress information that git writes to stderr (such as `Everything up-to-date`) in red, which is normal; judge success by the exit code[^3]

## Conclusion

Do not rush to suspect your account when a GitHub push fails; work through identity → credentials → network → config instead. A missing identity is fixed with `user.name` / `user.email`; for missing credentials under WSL, reuse Windows' Git Credential Manager first (a wrapper script deals with the space in the path); for a TLS handshake failure, compare a direct connection with the proxy using `curl`, and once the proxy is confirmed as the cause, skip it for that domain.

The last layer is the easiest to overlook: a shared repository has both sides reading the same local config, so WSL-specific settings belong in WSL's global config — otherwise Windows goes looking for credentials at a path that does not exist and reports an error that looks like a network problem.[^4]

[^1]: [Git Credential Manager documentation](https://github.com/git-ecosystem/git-credential-manager)

[^2]: [A complete guide to installing and using WSL2](../linux/wsl2.md)

[^3]: [Troubleshooting Git remote push failures (authentication and merging)](git-push-existing-remote.md)

[^4]: [Configuring GitHub SSH authentication](git-github-ssh.md)
