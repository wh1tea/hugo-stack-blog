---
title: "Troubleshooting HTTP 4xx Status Codes: 403, 404, 405 and 429"
slug: http-4xx-error
date: 2026-05-19T09:39:19+00:00
description: What causes 403, 404, 405 and 429, how to trace each one, and what order to work in — client side first, then server side.
tags:
  - http
  - troubleshooting
categories:
  - web
---

A 4xx means the server understood the request but will not or cannot handle it, for reasons on the client side. That is the essential difference from 5xx: a 5xx sends you to the server, a 4xx sends you back to whatever you sent.

Four status codes account for most of what you meet day to day, and their causes and troubleshooting paths differ quite a bit:

- 403 Forbidden: authentication passed, authorisation did not
- 404 Not Found: the path points somewhere the resource is not
- 405 Method Not Allowed: right address, wrong method
- 429 Too Many Requests: requests arriving too fast[^1]

## 403 Forbidden: access denied

### Meaning

The server understood the request and refused to carry it out for lack of permission. Unlike 401 Unauthorized, a 403 means authentication already succeeded — authorisation is what stops it.

### Common causes

- Insufficient file or directory permissions: the web server process (Apache's `www-data` or the Nginx user, say) has no read access. Nginx additionally requires execute permission on every parent directory, not just readability of the file itself; miss one level and the answer is 403.
- Blocked IP: the server has blacklisted the client IP, or a firewall rule dropped the request.
- Access control too strict: `Deny from all` in an Apache `.htaccess`, or restrictions added to an Nginx location block.
- A security module misfiring: a WAF such as ModSecurity treats a legitimate request as an attack.
- No directory index: the request targets a directory with no default index file (`index.html`, for example) while directory listing is disabled.[^2]

### How to investigate

Rule out the three simplest client-side causes first:

1. Check the URL for typos, paying attention to capitalisation and the trailing slash
2. Clear the browser cache and cookies — stale credentials can produce a 403
3. Try private browsing or a different browser to exclude extension interference

If all of that is fine, it takes administrator access to look at the server:

1. Check file permissions: `644` for files and `755` for directories is the usual recommendation
2. Check the access-control rules in `.htaccess` and `nginx.conf`
3. Read the server error log (Apache's `error_log` or Nginx's `error.log`) and filter on the client IP to find the specific rejection reason
4. Check the logs of the firewall and of security modules such as ModSecurity to confirm whether the request was blocked by mistake[^3]

## 404 Not Found: resource not found

### Meaning

The server can talk to the client perfectly well but cannot find the requested resource. This is a path problem, not a permission problem — if permissions were in the way, the response would be 403.

### Common causes

- The URL is simply wrong: a typo, a case mismatch, one slash too many or too few. Plenty of servers treat paths as case-sensitive.
- The resource was deleted or moved: a file renamed, removed or relocated to another directory without the links pointing at it being updated.
- A route is missing: a Spring `@RequestMapping` or an Express route table that never got this entry, or a static asset directory pointed at the wrong place.
- The server root points somewhere else: Nginx's `root` aimed at a different directory, a mistyped `location` block, or a virtual host mapped to the wrong site.
- An external resource has gone away: an image host or CDN file referenced from the page no longer exists at its old address.

### How to investigate

Client side:

1. Open that URL directly in the address bar and see whether it loads
2. Open the Network panel in the developer tools and check what the complete request URL actually is
3. Clear the cache — an old page may still be requesting a resource that no longer exists

Server side:

1. Confirm in the filesystem that the target file really is at the expected path
2. Check the `DocumentRoot` directive (Apache) or `root` (Nginx)
3. Read the access and error logs to see whether the request arrived at all and where it went wrong
4. Rule out DNS resolution (`nslookup` or `dig`)

## 405 Method Not Allowed: method not supported

### Meaning

The server recognised the resource but does not support the method the request used. The response must carry an `Allow` header listing the methods the resource does support — that is the most direct evidence for a 405, and it is exactly what custom frameworks tend to forget.[^4]

### Common causes

- Method does not match the endpoint: a RESTful API declares only GET while the client sends POST or DELETE. The classic case is a Spring controller annotated `@GetMapping` with a front end calling `axios.put()`.
- POST to a static path: the request hits a path that only serves static files, and the server has no idea what to do with the method.
- SPA routes overlapping API paths: a front-end route and a back-end endpoint collide, so the browser sends a request with an unexpected method.
- A reverse proxy dropping the method: Nginx or Apache rewrites or loses the request method while proxying.

### How to investigate

1. Check the API documentation for the methods the endpoint supports
2. Send the request by hand with Postman or `curl` to confirm the method itself is right
3. Look at the Network panel to see which method actually went out
4. Check the server log to confirm the request reached the endpoint, and read what the `Allow` header says
5. Go back to the code: check `@RequestMapping` and its variants in Spring; check the middleware bound to the route in Express; if CORS is involved, confirm that `OPTIONS` preflight requests are handled properly

## 429 Too Many Requests: request rate exceeded

### Meaning

The number of requests per unit of time exceeded the server's threshold and rate limiting kicked in. This is the server protecting itself, not a fault.[^5]

### Common causes

- QPS limit exceeded: hammering one endpoint briefly runs into the per-second or per-minute ceiling the API documents.
- Non-compliant User-Agent: many APIs (Wikimedia's, for one) require automated clients to send a descriptive `User-Agent`; left empty, or set to `curl` or `axios`, the client counts as unidentified and the limits tighten immediately.
- A burst of concurrency: `Promise.all` fires off dozens of requests at once — small in total, but the instantaneous concurrency looks like abnormal traffic.
- Shared egress IP: on cloud functions, Docker platforms or a corporate NAT, several programs share one egress IP, and other people's requests eat your quota.
- Ignoring Retry-After: retrying the instant a 429 arrives creates a loop of too fast, 429, immediate retry, even faster.

### How to investigate and fix

1. Read the API documentation first and confirm the actual limit (100 per minute, say)
2. Throttle on the client and space the requests out
3. Retry with exponential backoff: wait one second, then double each time (2s, 4s, 8s), and honour the `Retry-After` header over your own schedule
4. Change the `User-Agent` to a descriptive string the service can identify
5. Reduce concurrency — three at most, and serialise wherever possible

## Conclusion

| Code | Meaning              | Core problem   | Where to look                       |
| :--- | :------------------- | :------------- | :---------------------------------- |
| 403  | Forbidden            | No permission  | File permissions, IP bans, security rules |
| 404  | Not found            | Wrong path     | URL spelling, resource location, route config |
| 405  | Method not allowed   | Method mismatch | API docs, request method, framework annotations |
| 429  | Too many requests    | Rate exceeded  | Rate limits, backoff, User-Agent     |

The four share one pattern in the order of investigation: check the client first (URL, method, headers), confirm the request itself is sound, and only then touch the server configuration. Skipping the first half and editing `nginx.conf` directly usually changes nothing.[^6]

Anyone writing an API has one more job: send the `Allow` header with a 405, and the `Retry-After` header with a 429. Without those two headers the client cannot tell which method to switch to or how long to wait, and is left guessing.[^7]

## References

- [Networking basics: DNS, CGNAT, MTU and common commands](../network/network-basics.md): isolating network faults layer by layer
- [Scaffolding an Express project with npx express-generator](npx-express-generator-guide.md): the 404s that show up when serving locally

[^1]: [How to troubleshoot a 404 not found status code](https://help.yunaq.com/faq/9006/index.html)

[^2]: [HTTP 403 explained: root-cause diagnosis and a systematic fix](https://www.dns.com/zh/supports/2457.html)

[^3]: [Error 403 · Cloudflare Docs](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-403/)

[^4]: [HTTP 405 Method Not Allowed: causes and fixes](https://cloud.baidu.com/article/4522097)

[^5]: [Handling HTTP 429 Too Many Requests](https://cloud.tencent.com.cn/developer/article/2713062)

[^6]: [ServiceComb engine returns 429 on API access](https://support.huaweicloud.com/intl/zh-cn/cse_faq/cse_07_0019.html)

[^7]: [Error 405 · Cloudflare Docs](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-405/)
