---
title: "dsh Reports transport failed: Node Is Not Using the System Proxy"
slug: dsh-transport-failed-proxy
date: 2026-09-27T12:24:00+08:00
description: dsh retries every few seconds and reports transport failed, while the status page, ping and the API key all look fine. The real cause is that Node's native fetch ignores the Windows system proxy, so dsh kept connecting directly to an endpoint that was unreachable from that machine.
tags:
  - deepseek
  - dsh
  - proxy
  - nodejs
  - clash
categories:
  - ai
---

> Every few seconds dsh raises a prompt saying "model retry / retry delay: 8587 ms / failure reason: DeepSeek Messages transport failed". The official status page was fine, ping worked, the API key and balance were both fine. The real cause was that Node's native fetch does not read the Windows system proxy settings, so dsh kept connecting directly to an endpoint that was unreachable at the time; why that endpoint was unreachable only came out later, as a path MTU blackhole. The fix is three lines of environment variables, but first you have to separate "the wrong route was chosen" from "the road itself is broken".

## The error message itself gives no reason

`DeepSeek Messages transport failed` is a catch-all string. Reading the source shows it sitting alongside two other kinds of failure:

```js
// @deepseek-ai/dsh-llm-deepseek
throw new LlmError("DeepSeek Messages transport failed", "TRANSPORT", { cause: error });
```

The same `generate()` also has a stream idle timeout (`TIMEOUT`, 300 seconds by default) and a cancelled request (`ABORTED`). Only when none of the three match does it fall through to `TRANSPORT`, and the real `cause` (DNS failure, connection refused, TLS handshake failure) is never shown in the UI. So when you see this line, the only thing you can be certain of is this: **the request broke before it got a response**.

"Retry delay 8587 ms" is not an error code either; it is the exponential backoff interval of the retry policy. The number differs every time (the same debugging session saw 516, 7574, 8279 and 8587 ms), and it only tells you how many rounds have already been retried.

## All three usual suspects can be ruled out

| Check                                                             | Result            | Conclusion                                     |
| :---------------------------------------------------------------- | :---------------- | :--------------------------------------------- |
| Official status page [`status.deepseek.com`](https://status.deepseek.com/) | Cloud is healthy  | Not a DeepSeek service outage                  |
| `ping api.deepseek.com`                                          | 35 ms, 0% loss    | The link is up, but **ICMP working does not mean HTTPS works** |
| API key and balance                                               | Valid             | Not an auth or billing problem                 |

With those three cleared, the problem comes down to the **actual HTTP path** from this machine to the endpoint.

## The real cause: Node does not read the Windows system proxy

The Windows "system proxy" (Settings → Network & Internet → Proxy) only applies to **programs that read that setting**, such as browsers and .NET/WinINET. Node's native `fetch` is not one of them; it connects directly by default.

On this machine Clash had the system proxy `127.0.0.1:7897` switched on, and both the browser and `Invoke-WebRequest` went through it; dsh runs inside Node and **skipped the system proxy entirely**. And at that moment a direct connection to `api.deepseek.com` from this machine did not work (why it was unreachable is covered later in "Why plain npx used to work"):

| Route                        | Result                                |
| :--------------------------- | :------------------------------------ |
| Direct (`curl --noproxy '*'`) | `http=000`, TCP was not even established within 10 seconds |
| Through Clash `127.0.0.1:7897` | `http=401`, TLS 0.32 s, 0.89 s total |
| Node direct                  | `TimeoutError`, matching dsh's error one for one |

`401` is the normal response when no API key is sent — getting a 401 proves the route works. The problem was neither the DeepSeek service nor the API key, only **which route was taken**.

## The fix: tell Node about the proxy explicitly

Node has supported `--use-env-proxy` since version 24[^1], which reads `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`; the matching environment switch is `NODE_USE_ENV_PROXY`. Set it before starting dsh:

```powershell
$env:HTTP_PROXY  = "http://127.0.0.1:7897"
$env:HTTPS_PROXY = "http://127.0.0.1:7897"
$env:NODE_USE_ENV_PROXY = "1"

npx @deepseek-ai/dsh web
```

Two things to watch:

- Set both variables. With only `HTTPS_PROXY` set, requests going over `http://` will not go through the proxy.
- `NODE_USE_ENV_PROXY` cannot be omitted. Without it Node still ignores the two variables, which is exactly the common cause of "I set the proxy and it still does not work". It is equivalent to the command line flag `node --use-env-proxy`.

To confirm the switch really takes effect, deliberately point the proxy at an empty port:

```powershell
$env:NODE_USE_ENV_PROXY = "1"; $env:HTTPS_PROXY = "http://127.0.0.1:1"
node -e 'fetch("https://api.deepseek.com",{method:"HEAD",signal:AbortSignal.timeout(8000)}).catch(e=>console.log(e.cause?.code ?? e.name))'
# prints ECONNREFUSED → the variables were read; prints TimeoutError → it did not take effect
```

## Why plain npx used to work

Same machine, same command, and previously none of these variables were needed. Two explanations were on the table at the time, and now it can be settled: **the direct route really was broken, but the cause was not carrier routing fluctuation — it was a path MTU blackhole**.

① TUN mode (ruled out). TUN creates a virtual adapter and takes over **all** traffic, so Node gets proxied even without reading environment variables; switching back to "system proxy" mode is what left Node exposed. In this debugging session no virtual adapter existed:

```powershell
Get-NetAdapter | Where-Object { $_.InterfaceDescription -match 'TUN|Wintun|Mihomo|Clash' }
# a virtual adapter = TUN mode; only a Disconnected third-party TAP = it is off
```

② The direct route was unreachable (confirmed, cause identified). At the time `curl --noproxy '*'` returned `000`, and the conclusion was that "whether a direct connection is reachable depends on carrier routing and the target IP, and it changes". The actual cause was a **path MTU blackhole** on that route: as soon as the server sent a large packet (the TLS certificate) it was dropped, the handshake could never finish, and HTTPS naturally could not connect — while `ping` only sends a few dozen bytes and still showed 0% loss.

```powershell
curl.exe -4 -s -o NUL --max-time 10 --noproxy '*' -w '%{http_code}' https://api.deepseek.com
# before the fix 000; after lowering MTU to 1280, 401 in 0.12 s
```

At that moment "the proxy is mandatory" was a consequence of that broken path, not an inherent limit of Node, and it should not have been blamed on carrier routing changes either. The symptoms of the fault, how to tell them apart, and a script that draws the conclusion for you are in [MTU blackhole troubleshooting](../network/mtu-blackhole-troubleshooting/index.md).

## How to confirm the fix quickly

Do not rely on "send a long message and watch whether it spins" — retries are silent and you have to wait 8 seconds to learn about a failure. A minimal prompt is faster:

```text
Reply OK only, no explanation
```

Send it several times in a row. This prompt produces only two or three tokens, so on failure it falls into the retry logic almost immediately and on success it answers instantly. There is only one thing to watch: **whether the "retry delay" notice still appears**.

## Conclusion

`DeepSeek Messages transport failed` is just a catch-all string; what really needs checking is the actual HTTP path from this machine to `api.deepseek.com`. Ping working, the status page being healthy and the system proxy being on are all insufficient to prove that a Node program can connect, because it does not read the system proxy at all.

Set `HTTP_PROXY` / `HTTPS_PROXY` explicitly for Node and turn on `NODE_USE_ENV_PROXY` and the problem is solved. But first separate "the wrong route was chosen" from "the road itself is broken" — here both held at once, and the latter was the MTU blackhole found later. Without fixing that layer, changing the proxy would only move to another equally broken route.

[^1]: [Node.js CLI docs: --use-env-proxy](https://nodejs.org/api/cli.html)
