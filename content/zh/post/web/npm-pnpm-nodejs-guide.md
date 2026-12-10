---
title: npm、pnpm 与 Node.js 入门指南
slug: npm-pnpm-nodejs-guide
date: 2026-08-07
description: Node.js 的安装方式、npm 与 pnpm 的常用命令对照，以及两者在存储和依赖解析上的真实差异与选型建议。
tags:
  - nodejs
  - npm
  - pnpm
  - package-manager
  - tutorial
categories:
  - web
---

装 Node.js 这件事本身不复杂，麻烦的是装完之后：npm 和 pnpm 到底该用哪个、镜像源怎么配、CI 里该不该清缓存。三者的关系是：Node.js 是运行时，npm 随它一起装上，pnpm 是另装的一个替代实现，命令几乎一样但存储方式完全不同。

## Node.js 简介与安装

Node.js 是基于 Chrome V8 引擎的 JavaScript 运行时，异步、非阻塞 I/O 是它的模型基础，因此适合高并发 Web 服务、命令行工具和实时应用。

### 安装方式

Windows 和 macOS 用官方安装包：访问 [Node.js 官网](https://nodejs.org/)，下载 LTS 版本（生产环境用它）或 Current 版本（想试新特性时用），运行安装程序即可。[^1]

Linux（Ubuntu/Debian）走系统包管理器：

```bash
sudo apt update
sudo apt install nodejs npm
```

想先跑一下不装环境，用 Docker：

```bash
docker pull node:22-alpine
docker run -it --rm --entrypoint sh node:22-alpine
node -v   # v22.18.0
npm -v    # 10.9.3
```

实际项目里更常用 nvm 管版本，既能装多个版本随时切换，也能避开 `npm -g` 的权限问题：

```bash
nvm install 18
nvm use 18
```

安装后验证：

```bash
node -v
npm -v
```

## npm 包管理工具

npm 随 Node.js 自动装上，背后是全球最大的包仓库 npmjs.com[^2]。它自己也像个普通包一样能单独升级：

```bash
npm install -g npm@latest
```

### 常用命令

| 操作         | 命令                               |
| ------------ | ---------------------------------- |
| 初始化项目   | `npm init -y`                      |
| 安装生产依赖 | `npm install <package>`            |
| 安装开发依赖 | `npm install <package> --save-dev` |
| 运行脚本     | `npm run <script>`                 |
| 发布包       | `npm login && npm publish`         |
| 查看依赖树   | `npm list`                         |
| 更新依赖     | `npm update`                       |
| 安全审计     | `npm audit`                        |

### 配置国内镜像（加速下载）

```bash
npm config set registry https://registry.npmmirror.com
```

## pnpm 高效包管理器

pnpm 定位是 npm 的替代实现。它把所有包按内容哈希存进一个全局仓库，项目里只用硬链接和符号链接指过去，所以十个小项目共用同一份 React 时只占一份磁盘。另一个差异是依赖隔离：`node_modules` 里只暴露 `package.json` 声明过的包，未声明的模块即使装在全局仓库里也 require 不到，这就掐掉了「幽灵依赖」。

### 安装 pnpm

通过 npm 全局安装：

```bash
npm install -g pnpm
```

或使用独立脚本：

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

验证：

```bash
pnpm -v
```

### 常用命令（与 npm 高度相似）

| 操作         | pnpm 命令               |
| ------------ | ----------------------- |
| 初始化项目   | `pnpm init`             |
| 安装生产依赖 | `pnpm add <package>`    |
| 安装开发依赖 | `pnpm add -D <package>` |
| 运行脚本     | `pnpm run <script>`     |
| 发布包       | `pnpm publish`          |
| 查看依赖     | `pnpm list`             |
| 更新依赖     | `pnpm update`           |

### 配置镜像与存储路径

```bash
pnpm config set registry https://registry.npmmirror.com
pnpm config set store-dir /path/to/store   # 默认 ~/.pnpm-store
```

## npm vs pnpm 对比

| 特性         | npm                            | pnpm                               |
| ------------ | ------------------------------ | ---------------------------------- |
| **磁盘占用** | 每个项目独立存储依赖，重复严重 | 全局存储，硬链接共享，节省大量空间 |
| **安装速度** | 串行下载，较慢                 | 并行下载 + 缓存，明显更快          |
| **依赖隔离** | 扁平结构，可能引入幽灵依赖     | 严格隔离，只暴露声明的依赖         |
| **生态兼容** | 原生支持 npm 生态              | 完全兼容，命令基本一致             |
| **学习曲线** | 低，广泛使用                   | 略高，但命令类似，迁移成本低       |

选哪个不必纠结太久。小型项目和快速原型用 npm 就够，生态最全、遇到问题搜得到答案；大型项目、monorepo 或磁盘吃紧的环境换 pnpm，收益立刻体现在安装耗时和 `node_modules` 体积上。

## 与 Docker 结合

在容器化构建中，pnpm 能进一步缩减镜像体积。示例 Dockerfile：

```dockerfile
FROM node:18
WORKDIR /app
COPY package.json .
RUN npm install -g pnpm && pnpm install
COPY . .
CMD ["pnpm", "start"]
```

若使用 npm，则替换为 `RUN npm install` 即可。

## 几个容易踩的点

Node 版本要用 nvm 管，别指望系统自带的那份跟项目依赖对齐；换项目时 `nvm use` 一下比改 `engines` 有用。[^3]

缓存出问题时 npm 用 `npm cache clean --force`，pnpm 用 `pnpm store prune`。后者清的只是无引用的硬链接，不会影响其他项目。

`npm audit` 和 `pnpm audit` 建议挂进 CI，跑在 `install` 之后。本地偶尔跑一次基本等于没跑。

国内网络下必须先配镜像，否则 `install` 会卡在 `sill fetch` 上很久：`npm config set registry https://registry.npmmirror.com`，pnpm 用 `pnpm config set registry` 同样一条。

## 结语

npm 和 pnpm 的命令几乎可以互换，真正的差别藏在磁盘和依赖解析里：npm 每个项目各存一份依赖，pnpm 用全局仓库加链接复用同一份内容，顺带也就堵住了幽灵依赖。迁移成本因此很低——把 `npm install` 换成 `pnpm install`，再补一个 `pnpm-lock.yaml` 通常就能跑。

Docker 场景下这个差别被放大：镜像层里少一份重复依赖，体积和构建时间都会明显下降，所以容器化项目更值得优先考虑 pnpm。[^4]

## 延伸阅读

- [npx express-generator 快速生成 Express 项目](npx-express-generator-guide.md)：不装全局也能跑脚手架
- [DeepSeek Harness 入门：安装、配置与核心能力](../dsh/dsh-installation.md)：Node 18+ 的另一个使用场景

[^1]: [Node.js 官方文档](https://nodejs.org/zh-cn)

[^2]: [npm 官网](https://www.npmjs.com/)

[^3]: [nvm GitHub 仓库](https://github.com/nvm-sh/nvm)

[^4]: [pnpm 官方文档](https://pnpm.io/zh/pnpm-vs-npm)
