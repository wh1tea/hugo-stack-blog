---
title: "Game platforms stop connecting after switching to a hotspot: a DNS hijack investigation"
slug: dns-hijack-troubleshooting
date: 2026-03-24T03:26:16+08:00
description: After switching from Ethernet to a phone hotspot, 5E and the Perfect World platform stopped connecting while websites and Steam kept working. A DNS hijack investigation covering symptoms, diagnosis, root cause and fix.
tags:
  - dns
  - network
  - clash
  - troubleshooting
categories:
  - network
---

Moving the machine from the network cable to a phone hotspot, with the Clash proxy still running, left the browser and Steam perfectly normal, but 5E Client (the 5E matchmaking platform) and the Perfect World Arena platform broke down badly: login and API requests could not connect at all.

This post records the whole investigation. The conclusion first: outbound traffic and the proxy were both fine. What actually happened is that **the router on the Ethernet side was answering DNS queries on its own, poisoning resolution with 114.114.114.114**, and the game clients — which do not use the proxy — swallowed that fake address.

Three things make this failure worth writing down: a handful of PowerShell commands separate "no network" from "proxy problem" and "DNS problem"; on a multi-NIC machine Windows chooses its DNS servers in a way that is not intuitive; and the clients that swallowed the fake address were exactly the ones that do not go through the proxy.

## Symptoms

Environment: Clash Verge (verge-mihomo core) in system-proxy mode, listening on `127.0.0.1:7897`; Wi-Fi connected to the phone hotspot; the network cable still plugged in, so the Ethernet adapter is up.

| Service        | State  |
| :-------- | :-- |
| Browser / web pages  | Normal  |
| Steam     | Normal  |
| 5E Client | Cannot connect |
| Perfect World Arena  | Cannot connect |

Clients for this kind of game platform do not use the system proxy; login and API requests rely on their own DNS resolution and their own HTTPS connections, which makes them exactly the software most likely to fall into a DNS pit.

## Troubleshooting

### Confirm the proxy and the routing

Start with `Get-NetAdapter` to check the adapter state, then `Find-NetRoute` to see the default outbound path:

```powershell
Get-NetAdapter | Select-Object Name, Status
Find-NetRoute -RemoteIPAddress 223.5.5.5
```

Result: outbound traffic actually went through Wi-Fi (the hotspot); Ethernet was "up but not carrying traffic". The proxy was in system-proxy mode without TUN, so the game clients' traffic never passed through it.

### Direct connection versus proxy

Test the game platform domain both directly and through the proxy:

```bash
curl --noproxy '*' -m 6 https://www.5eplay.com                 # direct: timeout
curl -x http://127.0.0.1:7897 -m 10 https://www.5eplay.com     # via proxy: 200 OK
```

Direct times out, the proxy works — stop reading here and it is easy to misjudge this as "the network is blocked". But note: a direct curl uses the system resolver, while the proxied request has Clash resolve the domain itself, so the difference may well be in resolution.

### Finding the DNS anomaly

Resolving the name the way the system does produced something odd:

```powershell
Resolve-DnsName www.5eplay.com
# www.5eplay.com  A  114.114.114.114   ← this is a DNS server address, not a 5E server!
```

114.114.114.114 is the address of 114DNS, a well-known public DNS provider in China — definitely not the real IP of 5eplay.com. Comparing results across DNS servers:

```powershell
Resolve-DnsName www.5eplay.com -Server 192.168.45.163   # hotspot DNS: 14.29.50.69 ✓
Resolve-DnsName www.5eplay.com -Server 114.114.114.114  # 114DNS: 14.29.50.67 ✓
Resolve-DnsName www.5eplay.com -Server 223.5.5.5        # AliDNS: 14.29.50.66 ✓
Resolve-DnsName www.5eplay.com -Server 192.168.99.1     # Ethernet router: 114.114.114.114 ✗
```

Every working DNS server returned a real IP; only the Ethernet gateway 192.168.99.1 answered 114.114.114.114 for every domain, `www.baidu.com` included. The culprit was identified: that router was poisoning DNS answers.

### Ruling out a network block

Connect straight to the real IP to confirm the hotspot itself does not block the game servers:

```powershell
Test-NetConnection 14.29.50.69 -Port 443    # True
```

Conclusion: a direct connection to the real IP works completely. The problem is 100% in DNS resolution, not a network block and not the proxy.

## Root cause

The topology:

```text
phone hotspot ──Wi-Fi──► Wi-Fi adapter ──► outbound (normal)
router ──cable──► Ethernet adapter ──► DNS poison source (192.168.99.1)
```

Windows' DNS client walks the DNS servers offered by **every active adapter**. Back when the machine used the cable plus a PPPoE session, the session carried the ISP's DNS and the server pushed by the router over DHCP never got a turn; after switching to the hotspot there was no PPPoE, so the Ethernet-side router's DNS (192.168.99.1) entered the system resolver list — and that router, whether through an odd fallback after its WAN link dropped or through hijack logic in its firmware, answered 114.114.114.114 for almost every domain.

Hence the split personality — half working, half dead:

- The browser and Steam go through the Clash system proxy, and Clash resolves names itself over DoH (doh.pub / alidns), bypassing the poisoned system DNS → fine
- The game clients skip the proxy and resolve through the system DNS themselves → fake IP → connection fails

Strictly speaking the Ethernet adapter did not hijack anything — an adapter is only a path; the device answering with the fake address was 192.168.99.1.

## Fix

The most direct move: since outbound traffic goes through the hotspot, unplug the cable (or disable the Ethernet adapter). When the cable has to stay, change only its DNS:

```powershell
# Adapter names come from Get-NetAdapter output
# Point the Ethernet adapter at public DNS
Set-DnsClientServerAddress -InterfaceAlias "以太网" -ServerAddresses 223.5.5.5,119.29.29.29

# Also pin the Wi-Fi DNS so an unstable hotspot resolver cannot bite
Set-DnsClientServerAddress -InterfaceAlias "WLAN" -ServerAddresses 223.5.5.5,119.29.29.29
```

Verify:

```powershell
ipconfig /flushdns
Resolve-DnsName www.5eplay.com    # should return the real IP
```

## Lessons learned

- On a multi-NIC machine, **the default gateway is not the DNS source**. Ethernet may not be carrying traffic and its DNS may still be in use
- `114.114.114.114` showing up in an A record is the classic signature of a fake address — treat it as suspicious immediately
- When troubleshooting the network, separate three paths first: system DNS, proxy, and direct-to-IP. Only testing them one by one localises the fault
- Proxy software only saves the processes that go through it. The core connections of game clients usually bypass the system proxy, so they are the first to fall when DNS is poisoned

## Conclusion

The root cause here was neither a network block nor a proxy misconfiguration, but DNS poisoning from an idle router. Unplugging the cable made the problem disappear and the game platforms came back. The key was separating "resolution" from "connection" and validating each: confirm what the domain resolves to, then confirm the real IP is reachable — two steps are enough to localise the layer.

## References

- [Network basics: DNS, CGNAT, MTU and common commands](network-basics.md): the fundamentals of DNS, NAT and MTU
- [Page won't open but ping works: MTU black hole troubleshooting](mtu-blackhole-troubleshooting/index.md): the other failure that pings but does not open
- [Slow GitHub access: find the layer first](github-access-troubleshooting.md): layered diagnosis when the network is slow

DNS fundamentals:

- [What is DNS? (Cloudflare Learning Center)](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Domain Name System (Wikipedia)](https://zh.wikipedia.org/wiki/%E5%9F%9F%E5%90%8D%E7%B3%BB%E7%BB%9F)
- [How DNS works (Cloudflare)](https://www.cloudflare.com/learning/dns/how-dns-works/)

DNS hijacking and security:

- [DNS hijacking (Wikipedia)](https://zh.wikipedia.org/wiki/DNS%E5%8A%AB%E6%8C%81)
- [What is DNS hijacking? (Cloudflare)](https://www.cloudflare.com/learning/dns/dns-hijacking/)
- [Encrypted DNS (DoH / DoT) explained (Cloudflare)](https://www.cloudflare.com/learning/dns/encrypted-dns/)
- [RFC 8484: DNS Queries over HTTPS (DoH)](https://www.rfc-editor.org/rfc/rfc8484)

Windows network troubleshooting:

- [Windows Server DNS overview (Microsoft Learn)](https://learn.microsoft.com/en-us/windows-server/networking/dns/dns-top)
- [Test-NetConnection documentation (Microsoft Learn)](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
- [Resolve-DnsName documentation (Microsoft Learn)](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname)

Proxies and game clients:

- [mihomo (Clash Meta core)](https://github.com/MetaCubeX/mihomo)
- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)
- [114DNS website](https://www.114dns.com/)
