---
title: Scaffolding an Express Project with npx express-generator
slug: npx-express-generator-guide
date: 2026-08-07
description: Generating an Express project skeleton with a single npx command, including option customisation, VSCode debugging, and hooking it up to Docker and Dev Containers.
tags:
  - npx
  - express
  - nodejs
  - scaffolding
  - cli
categories:
  - web
---

Every new Express project starts with the same chores: laying out directories, wiring routes, writing error handling. `express-generator` is Express's official skeleton generator, and running it through `npx` means no global install — one command produces the project and leaves nothing behind.

## What npx express-generator is

`npx` ships with npm. Its job is to run the executable from an npm package without a prior `npm install -g`: it downloads the package into the cache and runs it there, which suits one-off or occasional tools.[^1]

`express-generator` is Express's official scaffolder[^2]. It generates the base directories, configuration files, example routes and error handling.

`npx express-generator` therefore chains the two together: fetch the generator temporarily and lay down an Express project skeleton in the current directory.

## The generated structure

After the command runs, the default structure looks like this (the project name defaults to the current directory name; give one and a new folder is created):

```text
my-app/
├── app.js                # main app setup (middleware, route mounting)
├── package.json          # dependencies and scripts
├── bin/
│   └── www               # entry script (listens on the port)
├── public/               # static assets
│   ├── images/
│   ├── javascripts/
│   └── stylesheets/
├── routes/               # route handlers
│   ├── index.js
│   └── users.js
└── views/                # template files (Pug by default)
    ├── error.pug
    ├── index.pug
    └── layout.pug
```

The skeleton comes with three kinds of base middleware — logging, request body parsing and static file serving — plus two example routes and a block of error handling. Business code goes on top of that instead of starting from an empty configuration.

## Basic usage

### Preparing the environment

Just have Node.js and npm installed (check both with `node -v` and `npm -v`); no extra installation of express-generator is needed.

### Generating the project

```bash
npx express-generator
```

This generates into the **current directory**. To name the project, pass it as an argument:

```bash
npx express-generator my-app
```

The project is then created under `./my-app`.

### Installing dependencies and starting

```bash
cd my-app
npm install
npm start
```

The app listens on `http://localhost:3000` by default, and opening that shows the welcome page.

## Customising with options

`express-generator` takes a number of command-line options for the template engine, the CSS preprocessor and so on:

| Option            | Description                            | Example      |
| ----------------- | -------------------------------------- | ------------ |
| `--view=<engine>` | Template engine (pug/ejs/hbs and so on) | `--view=ejs` |
| `--css=<engine>`  | CSS preprocessor (less/scss/stylus)     | `--css=scss` |
| `--git`           | Generate a `.gitignore`                | `--git`      |
| `--no-view`       | Generate a viewless, API-only project   | `--no-view`  |
| `-f, --force`     | Overwrite an existing directory         | `-f`         |
| `-h`              | Show help                               | `-h`         |

Combined:

```bash
npx express-generator --view=ejs --css=scss --git my-app
```

That produces a project named `my-app` using EJS templates and SCSS styles, with a `.gitignore` already in place.

## Working with VSCode

### Generating from the terminal

Run those commands in VSCode's integrated terminal (Ctrl + backtick), then open the project with `File > Open Folder`.

### Setting up debugging

Create `.vscode/launch.json` and add a Node.js debug configuration:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Launch Express",
      "program": "${workspaceFolder}/bin/www",
      "skipFiles": ["<node_internals>/**"]
    }
  ]
}
```

Press F5 to start debugging, and breakpoints work.

### Recommended extensions

ESLint or Prettier handle code style; for hitting endpoints, Thunder Client or REST Client is quicker than switching windows to Postman.

## With Docker

### Writing a Dockerfile

Create a `Dockerfile` in the project root:

```dockerfile
FROM node:18
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### Ignoring what does not belong in the image

Create `.dockerignore`:

```text
node_modules
npm-debug.log
.git
.env
```

### Building and running

```bash
docker build -t my-express-app .
docker run -p 3000:3000 my-express-app
```

### Using Dev Containers (VSCode)

Create `.devcontainer/devcontainer.json`:

```json
{
  "name": "Express Dev Container",
  "image": "node:18",
  "workspaceFolder": "/workspace",
  "mounts": ["source=${localWorkspaceFolder},target=/workspace,type=bind"],
  "customizations": {
    "vscode": {
      "extensions": ["dbaeumer.vscode-eslint", "esbenp.prettier-vscode"]
    }
  },
  "postCreateCommand": "npm install",
  "forwardPorts": [3000]
}
```

Press `F1` in VSCode, choose `Reopen in Container`, and development happens inside the container with port 3000 forwarded automatically.

## With Git

Initialise the repository and commit:

```bash
git init
git add .
git commit -m "Initial Express project"
```

If the project was generated without `--git`, create `.gitignore` by hand, covering at least:

```text
node_modules/
*.log
.env
.DS_Store
```

Link the remote (using the user details already in `.gitconfig`):

```bash
git remote add origin <remote-url>
git push -u origin main
```

## A few pitfalls

Use Node 16 or newer, and switch versions with `nvm` when you keep several. The generator itself is not fussy about versions, but the `package.json` it writes and the dependencies that follow certainly are.

If the project will be maintained long term and the generator gets reused often, install it once with `npm install -g express-generator` and call `express my-app` afterwards, which saves the temporary download each time.

When `npx` errors out, clear the cache first (`npx clear-npx-cache`) or upgrade npm — most of the time the cache is holding half a package.

`npm start` runs `node ./bin/www`. To get hot reload or environment variables working, change `scripts.start` in `package.json` rather than editing `bin/www`.

## Conclusion

The generator covers the "build a skeleton from nothing" stage, and what it emits is no different from hand-written code — edit it freely. What really decides whether a project stays maintainable comes later: the middleware order in `app.js`, where the port in `bin/www` comes from, and whether error handling is consistent.

The Docker and Dev Containers sections are really the same thing: put the Node environment and its dependencies into an image so that "it runs on my machine" becomes a reproducible fact. The skeleton does not provide that layer — the Dockerfile and `.dockerignore` are yours to add.[^3]

## References

- [Getting started with npm, pnpm and Node.js](npm-pnpm-nodejs-guide.md): choosing a package manager
- [Troubleshooting HTTP 4xx status codes: 403, 404, 405, 429](./http-4xx-error.md): the status codes that show up once it is running
- [Git workflow: VS Code and Docker integration](../git/git-workflow-vscode-docker.md): reproducing an environment with Dev Containers

[^1]: [npx documentation](https://docs.npmjs.com/cli/v9/commands/npx)

[^2]: [express-generator on GitHub](https://github.com/expressjs/generator)

[^3]: [VSCode Dev Containers documentation](https://code.visualstudio.com/docs/devcontainers/containers)
