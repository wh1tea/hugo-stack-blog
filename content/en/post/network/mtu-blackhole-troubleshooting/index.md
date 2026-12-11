---
title: "Page won't open but ping works: MTU black hole troubleshooting"
slug: mtu-blackhole-troubleshooting
date: 2026-10-02T23:54:16+08:00
description: Some sites would not open while ping worked, TCP connected but the TLS handshake never received data. Ruling out DNS, proxy, TLS implementation, link and response size layer by layer led to a path MTU black hole, with a PowerShell script that prints the verdict.
tags:
  - network
  - mtu
  - troubleshooting
  - pwsh
categories:
  - network
---

The environment was Windows on a wired connection, the cable coming out of the wall (behind it the landlord's commercial router, with the uplink behind carrier CGNAT), and the browser sitting behind the Clash system proxy. The symptom: some sites would not open, others were completely fine.

| Category     | Behaviour                                                |
| :------- | :-------------------------------------------------- |
| Failing   | Baidu, Douyu, 5EPlay, Taobao, JD.com, the Aliyun mirror          |
| Working     | Bilibili, NetEase, QQ, Zhihu, Weibo, 12306, the Tsinghua and USTC mirrors |
| `ping`   | Every target replies instantly, 20 probes and 0% loss                          |
| TCP 443  | Every target completes the three-way handshake                                  |
| TLS handshake | The failing group receives not a single byte                          |

With all of that true at once the scope was already small: the network was up, the targets were up, and packets were only lost when the server had a large response to send.

## Ruling out layer by layer

| Hypothesis                     | Test                                        | Result                                              |
| :----------------------- | :------------------------------------------ | :------------------------------------------------ |
| The proxy routed domestic sites to a bad node | `curl --noproxy '*'` bypasses the proxy entirely           | Same failure; those targets never appear in the proxy core's connection table      |
| DNS resolution was poisoned           | Inspect the resolved address, then request the resolved IP directly      | It resolved to the real CDN address and plain HTTP on the same IP replied instantly |
| One TLS implementation was broken      | schannel (curl), OpenSSL (Node), .NET     | All three stalled at the same point                                |
| Local link or NIC fault       | NIC error counters, ICMP loss rate, large-file throughput       | All clean                                          |
| A transparent proxy in the path           | Connect to reserved addresses (`192.0.2.0/24` and friends) on 80 and 443 | All timed out; no accept-all device                  |
| Upstream route or egress IP blocked   | Compare against phone tethering                            | Everything recovered                                      |

The other common shape of this failure is in [DNS hijack troubleshooting](../dns-hijack-troubleshooting.md): there the router answered DNS on its own and resolved domains to a fixed public DNS address, which complements this case's "resolves, connects, receives nothing".

The phone-tethering row is the easiest one to read wrongly. "Tethering fixed it" was really because that path used **IPv6**, so what changed was the protocol stack, not the egress IP — a misjudgement that cost a lot of extra time to correct.

## The decisive test: small responses pass, large ones are dropped

Testing the same server twice with different SNI values separated the symptoms immediately:

| SNI sent                           | What the server must return    | Result             |
| :------------------------------------- | :------------------ | :--------------- |
| `www.qq.com`, `example.com`            | A TLS alert of a few dozen bytes | Instant reply             |
| `www.5eplay.com`, `mirrors.aliyun.com` | A full handshake, a certificate of several KB | 0 bytes until timeout |

On the same IP, a plain HTTP request returned 403 in 0.01 s while the TLS handshake never received a response. The server could send, so the large packets were being dropped somewhere along the path. At the same moment a 1.8 MB download from the Tsinghua mirror ran at 2 MB/s, which rules out bandwidth and a dead link and leaves only packet-level drops on a specific target or path.

## Root cause: path MTU and MSS clamping

When TCP connects, both sides exchange MSS, and the client advertises based on the local NIC MTU (MTU 1500 → MSS 1460). If some segment of the path has a smaller MTU and the device in between neither clamps MSS nor stops dropping the ICMP "fragmentation needed" message[^1], the server still sends 1460-byte packets: they are silently dropped downstream, TCP retransmits the same size over and over, and the result is small packets through, large packets gone.

The TLS handshake is exactly the step that depends on large packets (a certificate chain is several KB), which is why the symptom reads as "TCP connects, TLS never finishes", while `ping` carries only a few dozen bytes and stays perfectly normal.

Lowering the local MTU[^2] shrinks the advertised MSS:

```powershell
netsh interface ipv4 set subinterface "Ethernet" mtu=1280 store=persistent
```

| Metric                                   | Before   | After               |
| :------------------------------------- | :------- | :------------------- |
| Baidu, Douyu, 5EPlay, Taobao, JD.com, Aliyun | Timeout     | 200, TLS 0.03–0.14 s |
| Real SNI handshake against the bad IP                | 0 bytes   | 200                  |
| Tsinghua mirror, 1.8 MB                          | 2.2 MB/s | 5.3 MB/s             |
| Direct to api.deepseek.com                  | Cannot connect   | 401, 0.12 s          |

The root cause sat in the landlord's commercial router: it supports multiple WAN links and policy routing, and some targets were assigned to a link with a small MTU. The proper fix is to turn on automatic MSS clamping for every WAN port on that router, after which the local MTU can go back to 1500; until then, lowering the local MTU is a zero-cost and reversible workaround.

## Turning the investigation into a script

Each step above is reusable on its own, but the order and the criteria are easy to misremember, so it became a read-only script, [net-diagnose.ps1](net-diagnose.ps1) (no administrator rights needed, it changes no configuration):

- Environment snapshot: default outbound interface, MTU, global IPv6, system proxy, pinned hosts entries
- Layered probes: DNS → TCP 443 → plain HTTP (small response) → TLS (large response) → unknown SNI (control)
- Data-plane control: download a large file and report the actual throughput
- Criteria: a warning in the `sni` column with a timeout in the `tls` column means "large responses are being dropped" (curl exit code 35 is a TLS failure, 28 a timeout[^3])
- Prints one `VERDICT` line and several `NEXT` lines; the script's own exit code is 0 / 1 / 2, so it can be wired into other pipelines

```powershell
# Default targets; runs on both pwsh 7 and Windows PowerShell 5.1
pwsh -NoProfile -File .\net-diagnose.ps1

# Targets of your own
pwsh -NoProfile -File .\net-diagnose.ps1 -Targets www.baidu.com,www.douyu.com
```

Output after the MTU fix:

```text
target                   dns->ip          tcp    http443  tls     sni     note
www.baidu.com            183.2.172.177    open   no-http  ok      ok
www.douyu.com            183.36.18.51     open   ok       ok      tlserr
www.5eplay.com           183.61.230.55    open   ok       ok      tlserr
www.bilibili.com         14.17.92.71      open   ok       ok      ok

VERDICT: HEALTHY  (4/4 个目标 TLS 正常)
```

When the fault returns, the abnormal rows turn into `tls=nodata` and `sni=tlserr`, the note says "small responses reachable, large responses dropped", and `VERDICT` hands over the command to run.

## Conclusion

Ping works, TCP works, only the TLS handshake never gets an answer: the direction is large responses being dropped along the path, not a block and not a proxy misconfiguration. Next time the symptoms match, run `net-diagnose.ps1` first and settle whether the conclusion lies in DNS, TLS, the path or upstream, then decide what to change.

[^1]: [RFC 1191: Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191)
[^2]: [netsh interface ipv4](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-interface-ipv4)
[^3]: [curl exit codes](https://curl.se/libcurl/c/libcurl-errors.html)
