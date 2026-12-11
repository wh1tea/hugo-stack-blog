---
title: "Slow GitHub access: find the layer first"
slug: github-access-troubleshooting
date: 2021-11-05T16:58:00+08:00
description: Five commands to tell whether GitHub is failing at resolution, TCP, TLS or the application layer, plus current resolution data showing why pinning IPs in hosts goes stale.
tags:
  - github
  - network
  - dns
  - troubleshooting
categories:
  - network
---

Access to GitHub from mainland China varies with the ISP, the time of day and the domain, so copying someone's hosts file never produces a stable result. The workable approach is to localise the layer first, then decide whether to clear the DNS cache, change ports or change routes.

## Five domains, five jobs

| Domain                        | Role                      |
| :-------------------------- | :------------------------ |
| `github.com`                | Pages and git over HTTPS     |
| `api.github.com`            | API (`gh` CLI, Actions)  |
| `github.githubassets.com`   | Static assets (CSS, JS, avatars) |
| `raw.githubusercontent.com` | raw files                  |
| `ssh.github.com`            | SSH over 443              |

"Pages load but images do not" and "clone hangs while pages are fine" are problems with different domains — work out which one you have first.

## Five commands that speak for themselves

```powershell
Resolve-DnsName github.com -Type A                   # local resolver
Resolve-DnsName github.com -Type A -Server 8.8.8.8   # compare with public DNS
Test-NetConnection github.com -Port 443 -InformationLevel Quiet
Test-NetConnection github.com -Port 22 -InformationLevel Quiet
curl.exe -v https://github.com -o NUL                # where the handshake stops
```

Measured on 2026-10-22 on a machine with working access: `github.com` resolved to `20.205.243.166`, the local DNS agreed with 8.8.8.8; both 443 and 22 returned `True`; `curl.exe -v` printed `Trying 20.205.243.166:443`, `ALPN: server accepted http/1.1` and a handful of TLS lines starting with `schannel:`, ending with `> GET /`.

The curl bundled with Windows uses schannel, so its TLS output starts with `schannel:`; curl on Linux and macOS uses OpenSSL and prints lines such as `SSL connection using TLSv1.3`. Read the output for where it stops, not for the version string.

| Stops at | Signal                                              | Likely cause                    |
| :----- | :------------------------------------------------ | :-------------------------- |
| Resolution   | The first two commands disagree, or the query times out                    | DNS rewritten, cache dirty          |
| TCP    | Nothing after `Trying <IP>:443`, the third command is `False` | Route or firewall blocking            |
| TLS    | Interrupted after the `schannel` / `TLS handshake` lines           | An intermediary is interfering with the handshake            |
| Application   | All five are fine, `git clone` is just slow                   | A single connection pulling a large pack — link quality |

## Why the hosts approach goes stale

Two lines in the hosts snippet that circulated in 2021 no longer match anything:

| Old hosts entry                                | Current resolution                                                                                |
| :------------------------------------------- | :-------------------------------------------------------------------------------------------- |
| `185.199.108.153 assets-cdn.github.com`      | The domain has no A record any more                                                                             |
| `199.232.5.194 github.global.ssl.fastly.net` | An old Fastly domain; static assets moved to `github.githubassets.com` long ago, which currently resolves to `185.199.108.215` and others |

CDN IPs change with region and time of day, so hard-coding them freezes today's best answer into tomorrow's wrong route. When the IP goes stale the symptom is failed static assets or a page that hangs — harder to diagnose than having no hosts entry at all. If hosts has to change, let a tool maintain it; do not copy IPs by hand.

## When port 22 is blocked, use 443

GitHub officially supports pointing SSH at `ssh.github.com:443`; put this in `~/.ssh/config`:

```text
Host github.com
    HostName ssh.github.com
    Port 443
    User git
```

After that `ssh -T git@github.com` should return `successfully authenticated`[^1].

## Is git going through the proxy?

In the output of `GIT_CURL_VERBOSE=1`, `Establish HTTP proxy tunnel` means the request went through a proxy and `Trying <IP>:443` means it went direct. The way to read it, and git's three-level proxy precedence — the URL-level `http.https://github.com.proxy` overriding the global `http.proxy`, which overrides the environment variables — are covered in the "Updates and network troubleshooting" section of [Hermes Agent workflow notes](../ai/hermes-agent-guide.md). Note that an empty proxy value means **proxy explicitly disabled**, and even TUN mode cannot rescue that case.

Switching clients only changes the outbound route, not the four-layer reading method above. When picking a tool, mind the expiry date: the author of Clash for Windows stopped work at the end of 2023 and deleted the repository, so most installation guides titled after it are out of date.

## Conclusion

Use the five commands to split "does not open" down to one of resolution, TCP, TLS or the application layer, then decide whether to flush the DNS cache, switch the SSH port or change routes. Copying a hosts file by hand is the easiest step to take and the easiest one to go stale.

[^1]: [Using SSH over the HTTPS port - GitHub Docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/using-ssh-over-the-https-port)
