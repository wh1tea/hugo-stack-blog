---
title: HTTP 4xx 状态码排查指南：403、404、405、429
slug: http-4xx-error
date: 2026-05-19T09:39:19+00:00
description: 403、404、405、429 四个状态码各自的成因与排查路径，以及从客户端到服务端该按什么顺序查。
tags:
  - http
  - troubleshooting
categories:
  - web
---

4xx 表示服务器听懂了请求，却因为客户端这一侧的原因不愿或不能处理。这和 5xx 有本质区别：5xx 要去查服务端，4xx 先要查自己发了什么。

四个状态码占了日常遇到的大多数，各自的成因和排查路径差别很大：

- 403 Forbidden：认证过了，但权限不够
- 404 Not Found：路径指错了，资源不在这
- 405 Method Not Allowed：地址对了，方法用错了
- 429 Too Many Requests：请求发得太密[^1]

## 403 Forbidden——禁止访问

### 含义

服务器理解了请求，但因权限不足拒绝执行。与 401 Unauthorized（未认证）不同，403 意味着认证这一关已经过了，卡住的是授权。

### 常见原因

- 文件或目录权限不足：Web 服务进程（如 Apache 的 `www-data` 或 Nginx 的用户）没有读权限。Nginx 除了要求文件本身可读，还要求所有父目录都有可执行权限，少一层就 403。
- IP 被封：服务器把客户端 IP 拉黑，或防火墙规则拦下了请求。
- 访问控制过严：Apache 的 `.htaccess` 里写了 `Deny from all`，或 Nginx 的 location 块加了访问限制。
- 安全模块误判：ModSecurity 一类的 WAF 把正常请求当成攻击拦掉。
- 目录没有索引：请求的是目录，又没有默认索引文件（如 `index.html`），同时目录浏览被关闭。[^2]

### 排查思路

先在客户端排除掉最简单的三种：

1. 确认 URL 拼写正确，尤其注意大小写和尾部斜杠
2. 清除浏览器缓存和 Cookies——过期的认证信息可能导致 403
3. 换成隐身模式或另一个浏览器，排除插件干扰

以上都正常，就需要管理员权限去看服务端：

1. 检查文件权限：文件建议 `644`，目录建议 `755`
2. 检查 `.htaccess`、`nginx.conf` 里的访问控制规则
3. 翻服务器错误日志（Apache 的 `error_log` 或 Nginx 的 `error.log`），按客户端 IP 过滤出具体的拒绝原因
4. 检查防火墙和 ModSecurity 这类安全模块的日志，确认是不是误拦截[^3]

## 404 Not Found——资源未找到

### 含义

服务器能和客户端正常通信，但找不到请求的资源。这一层是路径问题，不是权限问题——如果权限挡住，返回的会是 403。

### 常见原因

- URL 本身不对：拼写错误、大小写不匹配、多一个或少一个斜杠。不少服务器对路径大小写敏感。
- 资源被删除或移动：文件重命名、删除或迁到别的目录，但引用它的链接没跟着改。
- 路由没配上：Spring 的 `@RequestMapping`、Express 的路由表漏了这一条，或静态资源目录指错。
- 服务器根指向错：Nginx 的 `root` 指到了别的目录，`location` 块写错，虚拟主机映射到错误的站点。
- 外部资源失效：引用的图床图片、CDN 文件已经不在原地址。

### 排查思路

客户端：

1. 在地址栏直接访问那个 URL，看能不能打开
2. 打开开发者工具的 Network 面板，确认请求发出的完整 URL 长什么样
3. 清缓存——旧页面可能还在请求一个已经不存在的资源

服务端：

1. 去文件系统里确认目标文件是否真的在预期路径
2. 检查 `DocumentRoot`（Apache）或 `root`（Nginx）指令
3. 看访问日志和错误日志，确认请求到底有没有到达、错在哪一步
4. 排除 DNS 解析问题（`nslookup` 或 `dig`）

## 405 Method Not Allowed——方法不允许

### 含义

服务器认出了这个资源，但不支持请求里用的方法。响应里必须带 `Allow` 头，把该资源支持的方法列出来——这是判断 405 最直接的依据，也是很多自定义框架容易漏掉的地方。[^4]

### 常见原因

- 方法与端点不匹配：RESTful 接口只声明了 GET，客户端却发了 POST 或 DELETE。典型例子是 Spring Controller 用了 `@GetMapping`，前端却用 `axios.put()` 发 PUT。
- 往静态路径发 POST：请求打到只提供静态文件的路径上，服务器自然不认这个方法。
- SPA 路由与 API 路径重叠：前端路由和后端接口撞了路径，浏览器发出了非预期方法的请求。
- 反向代理没转发方法：Nginx 或 Apache 做代理时把请求方法改掉或丢了。

### 排查思路

1. 查阅 API 文档，确认该端点支持哪些方法
2. 用 Postman 或 `curl` 手动发一次请求，确认方法本身正确
3. 在开发者工具的 Network 面板看实际发出去的方法是什么
4. 检查服务端日志，确认请求是否到达端点、响应里的 `Allow` 头写了什么
5. 回到代码：Spring 检查 `@RequestMapping` 及其变体注解；Express 检查路由绑定的方法中间件；涉及跨域时确认 `OPTIONS` 预检请求被正确处理

## 429 Too Many Requests——请求过多

### 含义

单位时间内发的请求数超过服务端阈值，被限流拦下了。这是服务端保护自身的手段，不是故障。[^5]

### 常见原因

- 超过 QPS 限制：短时间高频调用同一接口，撞上 API 规定的每秒或每分钟上限。
- User-Agent 不合规：不少 API（如 Wikimedia）要求自动化程序带描述性的 `User-Agent`，留空或写成 `curl`、`axios` 会被当成未识别客户端，限流阈值直接收紧。
- 瞬间并发过高：用 `Promise.all` 一次性打出去几十个请求，总量不大但瞬时并发被判定为异常流量。
- 出口 IP 被共享：云函数、Docker 平台、公司 NAT 环境下多个程序共用同一个出口 IP，别人的请求消耗了你的配额。
- 没处理 Retry-After：收到 429 立刻重试，形成「请求过快 → 429 → 立即重试 → 更密集」的循环。

### 排查与解决

1. 先查 API 文档，确认限流的具体数值（如每分钟 100 次）
2. 在客户端主动限流，控制请求间隔
3. 用指数退避重试：首次等 1 秒，之后每次翻倍（2s、4s、8s），并且优先尊重响应头里的 `Retry-After`
4. 把 `User-Agent` 换成能识别的描述性字符串
5. 把并发压下来，控制在 3 个以内，能串行就串行

## 结语

| 状态码 | 含义       | 核心问题   | 排查方向                       |
| :----- | :--------- | :--------- | :----------------------------- |
| 403    | 禁止访问   | 权限不足   | 文件权限、IP 封禁、安全规则    |
| 404    | 资源未找到 | 路径错误   | URL 拼写、资源位置、路由配置   |
| 405    | 方法不允许 | 方法不匹配 | API 文档、请求方法、框架注解   |
| 429    | 请求过多   | 频率超限   | 限流规则、退避重试、User-Agent |

这四个状态码的排查顺序有个共性：先从客户端查（URL、方法、请求头），确认请求本身没问题，再去动服务端配置。跳过前半步直接改 nginx.conf，多数时候是白改。[^6]

写 API 的人还有一件事要做：405 的响应里带上 `Allow` 头，429 的响应里带上 `Retry-After` 头。少了这两个头，客户端连「该改成哪个方法」「该等多久」都无从判断，只能靠猜。[^7]

## 延伸阅读

- [网络入门：DNS、CGNAT、MTU 与常用命令](../network/network-basics.md)：分层定位网络问题
- [npx express-generator 快速生成 Express 项目](npx-express-generator-guide.md)：本地起服务时的 404

[^1]: [404 not found 状态码报错如何排查](https://help.yunaq.com/faq/9006/index.html)

[^2]: [HTTP 403错误全面解析：根源诊断与系统化修复方案](https://www.dns.com/zh/supports/2457.html)

[^3]: [Error 403 · Cloudflare Docs](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-403/)

[^4]: [HTTP 405 Method Not Allowed”错误解析与实战解决方案](https://cloud.baidu.com/article/4522097)

[^5]: [HTTP 429 Too Many Requests 的处理办法](https://cloud.tencent.com.cn/developer/article/2713062)

[^6]: [ServiceComb引擎接口访问返回429状态码](https://support.huaweicloud.com/intl/zh-cn/cse_faq/cse_07_0019.html)

[^7]: [Error 405 · Cloudflare Docs](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-405/)
