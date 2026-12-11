---
title: "Getting Started with DeepSeek Harness: Install, Config and Core Capabilities"
slug: dsh-guide
date: 2026-09-07T21:30:00+08:00
description: DeepSeek Harness (dsh) is DeepSeek's official open-source local coding agent. Covering what it is, the desktop and npx install routes, setting up a model and a workspace, and the three most useful capabilities — skills, plan mode and global instructions.
tags:
  - deepseek
  - dsh
  - agent
  - cli
  - skill
categories:
  - ai
---

> dsh (DeepSeek Harness) is DeepSeek's official open-source coding agent. It runs on your own machine and is driven through a UI. Give it a working directory and it can read and write files, run commands, search the web, and load skills you keep on disk. The difference from a web-based AI is not the model — it is that dsh can actually change your files.

## What dsh is

Start with where it sits. dsh belongs to the **coding agent** category, alongside Claude Code and OpenAI's Codex CLI: you state the requirement, and it reads the code, edits files, runs commands and verifies the result itself.

Three things separate it from chatting with a web AI:

| Dimension      | Web chat                   | dsh                          |
| -------------- | -------------------------- | ---------------------------- |
| Where it runs  | The vendor's servers       | Your machine, a local process |
| Capability     | Can only generate text     | Actually reads and writes files, runs commands |
| Context        | Sees only what you paste   | Can search the working directory directly |

One key constraint needs stating too: **the model itself is still in the cloud**. dsh is a locally running orchestration layer that organises file contents and command output into context for the model, then executes the actions the model returns. So it needs a network connection and a model API key.

Architecturally dsh is "everything is a plugin": the UI, model access, tools and permission control are all pluggable. That explains why it can swap models, speak MCP and support custom workflows. Beginners do not need this layer — knowing it exists is enough.

## Installing

Two routes: the desktop build suits everyday use, while `npx` suits developers who already have Node.js and want to spin up a Web UI on the spot. Only the latter existed early on, and it still works now that the desktop build has shipped. Both share the user data under `~/.dsh/`, so switching entry points needs no reconfiguration.

### Desktop build

The desktop build is a Windows installer that installs to `%LOCALAPPDATA%\Programs\DeepSeek Harness` and launches from the Start menu without a terminal command. The current version is 0.2.2-rc.5, and the main executable in the install directory is about 235 MB (an Electron app).

Download the installer from the [DeepSeek Harness](https://www.deepseek.com/en/harness/) page on the official site: open the page, click the download button and follow the prompts.

### Launching from the command line (npx)

There is one prerequisite: Node.js 18+ (LTS recommended). The launch command is a single line:

```bash
npx @deepseek-ai/dsh web
```

The first run downloads dependencies and starts the Web UI at `http://127.0.0.1:3080` by default, opening the browser automatically. To skip the browser, add `--no-open`:

```bash
npx @deepseek-ai/dsh web --no-open
```

`dsh web` is an alias for `--profile web`. A few other entry points exist: `--profile headless` for one-off jobs, and `--profile acp` for editor or automation clients.

The directory you launch from becomes the default workspace root:

```bash
cd ~/projects/my-app
npx @deepseek-ai/dsh web
```

A port already taken on 3080 makes the launch fail, so stop the process holding it first. Other launch flags are in `npx @deepseek-ai/dsh web --help`.

### The node-domexception deprecation warning

Installing through `npx` prints this in the terminal:

```text
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- What it is: `node-domexception` is an old package that emulated the browser-native `DOMException` error type on older Node.js versions.
- Why it is deprecated: Node.js has shipped a native `DOMException` since v17, the third-party emulation is no longer needed, and npm marked the package deprecated.
- Why it still appears: one indirect dependency of dsh still references the package, but at runtime Node uses the built-in implementation, so the package is never executed or loaded.[^1]

Conclusion: it affects nothing, so ignore it. The warning disappears on its own once the dependency chain updates.

## First use

Two things in the UI and you are working:

1. Configure a model: enter your DeepSeek API key in Settings → Models. It is usable immediately; no restart needed.
2. Choose a workspace: pick the directory you want to operate on with Choose workspace.

The second step is the one people skip: without a workspace you cannot create a session, and dsh can only read and write inside that root.

## What it can do

dsh exposes its capabilities as a set of **tools** for the model to call. These are the ones that come up daily:

| Tool                       | Purpose                                    |
| -------------------------- | ------------------------------------------ |
| `read` / `write` / `edit`  | Read a file, write a file, make a targeted edit |
| `glob` / `grep`            | Find files by name pattern, search by content |
| `pwsh` / `bash`            | Run shell commands (PowerShell on Windows)  |
| `web_search` / `web_fetch` | Search the web, fetch page text             |
| `todo_write`               | List a multi-step task so progress is trackable |
| `subagent`                 | Spawn a subagent to handle independent subtasks in parallel |
| `skill`                    | Load a skill and follow its steps           |

There is another class of capability that is not a "tool" but matters just as much:

- Skills: markdown instruction sheets on disk. Once placed, dsh loads them when needed — a manual it can open at any time.
- Global instructions: `~/.dsh/AGENTS.md`, injected into every session automatically, for fixing long-term preferences.
- Plan mode: produces a plan without touching anything, then executes after you approve.

## A typical session

The rhythm of a session is roughly this:

1. Choose a workspace, which fixes the scope of what it may touch.
2. State the requirement in natural language, such as "look at why the login endpoint returns 500".
3. Watch it call tools. It reads files, searches code and runs commands on its own, with every step visible in the UI.
4. Answer permission prompts. The default permission mode is `workspace-write`: changes inside the workspace go ahead directly, while anything out of bounds or risky raises a prompt for you to approve.

So it is not "ask a question, get an answer" but "give it a goal and watch it work". Your attention goes to two places: stating the requirement clearly, and approving permissions at the key moments.

A few handy details:

- In the input box, `/` triggers commands (`/compact` to compress the context, `/export` to export the session, and so on), and `@` references workspace files.
- Sessions are grouped by workspace and persisted, so you can close the UI and pick the conversation up later.
- UI language and theme live in Settings and only affect display.

## Three capabilities worth adopting first

### Skills: make it work to your conventions

A skill is just a directory containing `SKILL.md`:

```text
~/.dsh/skills/my-skill/SKILL.md
```

The file opens with front matter, where `name` and `description` are required:

```markdown
---
name: my-skill
description: what problem this skill solves and when to reach for it
---

## Steps

1. Do A first
2. Then do B
```

No restart needed — it shows up in the skill catalogue. When your requirement matches a skill's `description`, the model loads that skill before starting. Skills can carry resources such as `references/` and `scripts/`, referenced from the body with relative paths.

dsh looks for skills in several locations by priority; personal skills belong in the user-level `~/.dsh/skills/`, where they work across projects.

### Plan mode: see the plan before the change

For changes with a large blast radius, have it produce a plan rather than edit straight away. Approving the plan first and executing after avoids "half the work done in the wrong direction", which is far cheaper than rolling back afterwards.

### Global instructions: write long-term preferences once

`~/.dsh/AGENTS.md` is injected into every session automatically. Put the things you keep having to explain — code style, reporting preferences, prohibitions — in there and stop repeating them.

## A few practical warnings

- It is a developer preview. It iterates fast and may ship breaking changes, so do not pin production processes to it as a stable dependency.
- You own the permission boundary. `workspace-write` lets it change files freely inside the workspace, so keep important changes under version control where a problem can be rolled back.
- Configuration is centralised in `~/.dsh/`. Profiles (`profiles/`), session records (`sessions/`), skills (`skills/`) and global instructions all live in that one directory, so backing up or migrating means handling only that.
- There is no need to read every plugin and overlay up front. Go deeper once you are comfortable.

## Conclusion

The on-ramp for dsh is short: install it (double-click the desktop build, or one `npx` command) → set a key and choose a workspace → state requirements in conversation and make judgement calls on the permission prompts. It treats your machine as the workbench, the model makes the decisions and the tools do the work.

To go further, read in this order:

- Bringing existing assets across: [Moving Hermes's Memory and Skills into DeepSeek Harness](hermes-to-dsh-migration.md)
- The earlier tool of the same kind and the migration background: [Hermes Agent Workflow Notes](../ai/hermes-agent-guide.md)
- The official repository: deepseek-harness[^2]

[^1]: [Node.js v17.0.0 release notes (native DOMException)](https://nodejs.org/en/blog/release/v17.0.0)

[^2]: [deepseek-harness (GitHub)](https://github.com/deepseek-ai/deepseek-harness)
