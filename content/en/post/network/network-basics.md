---
title: "Network basics: DNS, CGNAT, MTU and common commands"
slug: network-basics
date: 2026-10-03T14:29:40+08:00
description: DNS resolution, NAT and CGNAT, CDN risk control against shared egress IPs, and MTU versus MSS — the concepts people keep conflating — with commands such as ipconfig /flushdns and a starter reading list.
tags:
  - network
  - dns
  - mtu
  - cli
  - tutorial
categories:
  - network
---

Failing to resolve, failing to connect, connecting but receiving nothing, and receiving data very slowly are four different problems whose causes and troubleshooting methods barely overlap. What follows is organised around two things: which layers a request passes through, and which phenomenon each of DNS, NAT and CGNAT, CDN risk control, and MTU versus MSS explains.

## The layers a request passes through

| Layer       | What it does             | Typical symptom when it breaks               |
| :------- | :----------------- | :----------------------------- |
| DNS resolution | Domain → IP          | The domain fails but the IP works     |
| TCP connection | Three-way handshake   | Port unreachable, connection timeout             |
| TLS handshake | Cipher negotiation, certificate validation | Spinner forever, certificate errors             |
| Data transfer | Sending and receiving HTTP messages     | Connects but no data, large transfers stall |

## DNS: translating a domain into an IP

DNS resolves a domain into an IP, going through the local cache → recursive resolver → authoritative server, with results cached according to TTL. Caching makes resolution fast, and it also makes "I changed the DNS but nothing happened" very common — `ipconfig /flushdns` clears exactly this cache layer.

The two ways it breaks look completely different: failing to resolve (typo in the domain, DNS server unreachable) versus resolving to a wrong address (a router answering on its own, poisoning, hijacking). The latter shows up as "the domain fails but the IP opens", which is the easiest to misread as the site being down; if the resolved address lands in a private or reserved range such as `10.`, `192.168.`, `127.` or `100.64.`, it is poisoned.

```powershell
Resolve-DnsName www.baidu.com                    # current resolution result
Resolve-DnsName www.baidu.com -Server 223.5.5.5  # compare against another DNS server
ipconfig /flushdns                               # clear the local DNS cache
```

## Public IP, NAT and CGNAT

Private addresses (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) cannot reach the public internet directly; the egress uses NAT to map many devices onto one public IP. One NAT pass on the home router is normal; when the carrier adds another on top, that is CGNAT (carrier-grade NAT), using the dedicated range `100.64.0.0/10`[^1].

Three practical consequences: the "public IP" you look up is shared by hundreds of subscribers; port forwarding and reaching home devices from outside stop working; and the reputation of that IP is borne jointly by everyone sharing it.

```powershell
tracert -4 -d -h 3 223.5.5.5   # second hop in 100.64.x.x → you are behind CGNAT
curl.exe -s http://ip.3322.net # show the current egress IP
```

To make remote access or seeding usable, ask the carrier for a dynamic public IP.

## Shared egress IPs and CDN risk control

A CDN deploys edge nodes close to users to distribute content locally, and takes on caching and DDoS absorption along the way; a WAF decides at the edge whether to block a request based on source IP and request characteristics.

Risk control looks at the historical behaviour of the source IP: if anyone behind the same egress IP runs traffic inflation, crawlers or attacks, the whole IP can be rate-limited, challenged with captchas, or in bad cases silently dropped. The symptom is that `ping` works and TCP connects, yet no data arrives — easy to confuse with "being blocked" or "the site is down"; the difference is that risk control judges the person by IP.

Three things you can do: change the egress (phone data), ask the carrier for a public IP, or switch proxy nodes; the third is unreliable, since a node's IP can be blacklisted just as easily.

## MTU and MSS: small requests pass, large ones stall

A link-layer frame has a length limit (1500 bytes on Ethernet), and an IP packet larger than the path MTU must be fragmented or the sender must shrink the packet. MSS is the payload left after subtracting the IP and TCP headers from the MTU (typically 1500 − 40 = 1460 on IPv4), and the two sides announce it to each other during the three-way handshake.

Path MTU Discovery (PMTUD) depends on the ICMP "fragmentation needed" message coming back[^2]. When that message is dropped and nothing upstream clamps MSS, the sender keeps sending 1460-byte packets and the oversized ones vanish silently at the bottleneck: `ping` is fine, the three-way handshake succeeds, but the TLS handshake (which must send a certificate of several KB) or a large transfer stalls halfway. Lowering the MTU locally is a quick way to confirm; the real fix is to enable MSS clamping on every WAN port of the router.

```powershell
netsh interface ipv4 show subinterfaces  # show the current MTU
ping -f -l 1472 223.5.5.5                # probe without fragmentation; "fragmentation needed" means the path MTU is exceeded
```

## Commands mapped to symptoms

In troubleshooting order: command on the left, the symptom it addresses and the criterion on the right.

| Command                                      | Purpose         | Symptom                 | Criterion                         |
| :---------------------------------------- | :----------- | :----------------------- | :--------------------------- |
| `ipconfig /all`                           | Local network config | No connectivity at all             | Do the gateway and DNS look as expected      |
| `nslookup <domain>` / `Resolve-DnsName`     | Look up one record   | Domain fails but IP opens     | Is the result the real address           |
| `ipconfig /flushdns`                      | Clear the resolver cache   | A DNS or hosts change had no effect | Resolve again after flushing             |
| `ping <host>`                             | ICMP reachability  | Is it "up at all"             | Proves only that small packets pass, not that the service works |
| `Test-NetConnection <host> -Port 443`     | TCP port reachability | Connection timeout, port unreachable       | Does the handshake layer work                 |
| `curl.exe -v --noproxy '*' <URL>`         | End-to-end request   | Connects but spins forever         | Stuck in TCP, in TLS, or waiting for a response     |
| `tracert -d <host>`                       | Hop-by-hop path     | Cannot reach a home service from outside     | Is the second hop `100.64.x.x`      |
| `netsh interface ipv4 show subinterfaces` | Local MTU     | Small responses pass, large ones are dropped   | Has the MTU been changed from 1500        |

`--noproxy '*'` makes curl bypass the system proxy and connect directly, so what you measure is the link itself; comparing it against the proxied request tells you whether the route is broken or the wrong route was chosen.

## Conclusion

Almost every network problem reduces to one question: is it that no route could be found (DNS), that the route is blocked (connection and egress), or that things are being dropped along the route (MTU and IP reputation)? The last category usually means changing something upstream or switching egress.

## References

Basics and DNS:

- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [What is DNS? (Cloudflare)](https://www.cloudflare.com/learning/dns/what-is-dns/)

NAT and CDN:

- [Carrier-grade NAT (Wikipedia)](https://en.wikipedia.org/wiki/Carrier-grade_NAT)
- [What is a CDN? (Cloudflare)](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)

MTU and system commands:

- [Maximum transmission unit (Wikipedia)](https://en.wikipedia.org/wiki/Maximum_transmission_unit)
- [netsh interface ipv4 (Microsoft Learn)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-interface)

Two post-mortems of failures in the same family: [DNS hijack troubleshooting](dns-hijack-troubleshooting.md) and [MTU black hole troubleshooting](mtu-blackhole-troubleshooting/index.md).

[^1]: [RFC 6598: IANA-Reserved IPv4 Prefix for Shared Address Space](https://www.rfc-editor.org/rfc/rfc6598)
[^2]: [RFC 1191: Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191)
