---
title: Getting Started with npm, pnpm and Node.js
slug: npm-pnpm-nodejs-guide
date: 2026-08-07
description: How to install Node.js, a command-by-command comparison of npm and pnpm, the real differences in storage and dependency resolution, and which one to pick.
tags:
  - nodejs
  - npm
  - pnpm
  - package-manager
  - tutorial
categories:
  - web
---

Installing Node.js is not the hard part; everything after it is. Which of npm and pnpm to use, how to set up a mirror, whether to clear the cache in CI. The relationship between the three: Node.js is the runtime, npm ships with it, and pnpm is a replacement you install separately — near-identical commands, completely different storage model.

## Node.js in brief, and how to install it

Node.js is a JavaScript runtime built on Chrome's V8 engine. Its model rests on asynchronous, non-blocking I/O, which makes it a good fit for high-concurrency web services, command-line tools and real-time applications.

### Installation options

On Windows and macOS, use the official installer: go to [nodejs.org](https://nodejs.org/), download the LTS release (the one for production) or the Current release (for trying new features), and run the installer.[^1]

On Linux (Ubuntu/Debian), go through the system package manager:

```bash
sudo apt update
sudo apt install nodejs npm
```

To try things out before installing anything, use Docker:

```bash
docker pull node:22-alpine
docker run -it --rm --entrypoint sh node:22-alpine
node -v   # v22.18.0
npm -v    # 10.9.3
```

Real projects more often manage versions with nvm, which lets you install several versions and switch between them, and sidesteps the permission problems of `npm -g`:

```bash
nvm install 18
nvm use 18
```

Check the installation afterwards:

```bash
node -v
npm -v
```

## npm

npm installs alongside Node.js and fronts npmjs.com, the largest package registry in the world[^2]. It is itself an ordinary package and can be upgraded on its own:

```bash
npm install -g npm@latest
```

### Common commands

| Task                | Command                            |
| ------------------- | ---------------------------------- |
| Initialise a project | `npm init -y`                      |
| Install a dependency | `npm install <package>`            |
| Install a dev dependency | `npm install <package> --save-dev` |
| Run a script        | `npm run <script>`                 |
| Publish a package   | `npm login && npm publish`         |
| Show the dependency tree | `npm list`                    |
| Update dependencies | `npm update`                       |
| Security audit      | `npm audit`                        |

### Point it at a China mirror (faster downloads)

```bash
npm config set registry https://registry.npmmirror.com
```

## pnpm

pnpm positions itself as a replacement for npm. It stores every package by content hash in a single global store, and projects only hold hard links and symlinks pointing into it, so ten small projects sharing one copy of React occupy one copy on disk. The other difference is dependency isolation: `node_modules` exposes only the packages declared in `package.json`, and an undeclared module cannot be require'd even though it sits in the global store — which kills phantom dependencies outright.

### Installing pnpm

Globally through npm:

```bash
npm install -g pnpm
```

Or with the standalone script:

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

Verify:

```bash
pnpm -v
```

### Common commands (very close to npm)

| Task                | pnpm command            |
| ------------------- | ----------------------- |
| Initialise a project | `pnpm init`             |
| Install a dependency | `pnpm add <package>`    |
| Install a dev dependency | `pnpm add -D <package>` |
| Run a script        | `pnpm run <script>`     |
| Publish a package   | `pnpm publish`          |
| List dependencies   | `pnpm list`             |
| Update dependencies | `pnpm update`           |

### Configure the mirror and the store path

```bash
pnpm config set registry https://registry.npmmirror.com
pnpm config set store-dir /path/to/store   # default ~/.pnpm-store
```

## npm vs pnpm

| Aspect              | npm                            | pnpm                               |
| ------------------- | ------------------------------ | ---------------------------------- |
| **Disk usage**      | Every project stores its own dependencies, with heavy duplication | A global store with hard links, saving a great deal of space |
| **Install speed**   | Serial downloads, slower       | Parallel downloads plus a cache, noticeably faster |
| **Isolation**       | Flat structure, phantom dependencies possible | Strict isolation, only declared dependencies exposed |
| **Ecosystem**       | Native to the npm ecosystem    | Fully compatible, commands essentially identical |
| **Learning curve**  | Low, widely used               | Slightly higher, but the commands are similar so migration is cheap |

Do not agonise over the choice. Small projects and quick prototypes are fine on npm — the ecosystem is the most complete and answers are easy to find; large projects, monorepos or disk-constrained environments gain immediately from pnpm, in install time and in the size of `node_modules`.

## With Docker

In container builds, pnpm shrinks the image further. An example Dockerfile:

```dockerfile
FROM node:18
WORKDIR /app
COPY package.json .
RUN npm install -g pnpm && pnpm install
COPY . .
CMD ["pnpm", "start"]
```

With npm, replace the install line with `RUN npm install`.

## A few pitfalls

Manage the Node version with nvm; do not expect the system copy to line up with what a project's dependencies want. Running `nvm use` when you switch projects does more for you than editing `engines`.[^3]

When the cache misbehaves, npm wants `npm cache clean --force` and pnpm wants `pnpm store prune`. The latter only removes unreferenced hard links and leaves other projects untouched.

Put `npm audit` or `pnpm audit` in CI, running after `install`. Running it locally once in a while is effectively not running it at all.

On a network in China the mirror has to be set first, or `install` sits on `sill fetch` for a long time: `npm config set registry https://registry.npmmirror.com`, and the same line with `pnpm config set registry` for pnpm.

## Conclusion

The commands of npm and pnpm are close to interchangeable; the real differences hide in disk usage and dependency resolution. npm keeps one copy of the dependencies per project, while pnpm reuses a single copy from a global store through links, and closes the phantom-dependency hole along the way. That makes migration cheap: swap `npm install` for `pnpm install`, add a `pnpm-lock.yaml`, and it usually runs.

Docker amplifies the difference — one less duplicated dependency in an image layer shows up clearly in both size and build time, so containerised projects have the most to gain from pnpm.[^4]

## References

- [Scaffolding an Express project with npx express-generator](npx-express-generator-guide.md): run a scaffolder without a global install
- [Getting started with DeepSeek Harness: installation, configuration and core features](../dsh/dsh-guide.md): another use case that wants Node 18+

[^1]: [Node.js documentation](https://nodejs.org/zh-cn)

[^2]: [The npm site](https://www.npmjs.com/)

[^3]: [nvm on GitHub](https://github.com/nvm-sh/nvm)

[^4]: [pnpm documentation](https://pnpm.io/zh/pnpm-vs-npm)
