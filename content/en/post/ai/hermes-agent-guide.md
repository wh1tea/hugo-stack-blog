---
title: "Hermes Agent Workflow Notes: an Agent Framework DSH Has Since Replaced"
slug: hermes-agent-guide
date: 2026-07-14
description: Hermes Agent is Nous Research's open-source, multi-model agent framework, with 20+ LLM providers and a multi-platform gateway. These notes record its installation, configuration, core features and model choices as of July 2026, kept as historical material — the project is no longer actively maintained and the author's workflow has moved to DeepSeek Harness.
tags:
  - hermes-agent
  - llm
  - cli
  - devops
categories:
  - ai
---

> This post was written in July 2026 and records Hermes Agent's installation, configuration and usage as they stood then. Hermes Agent is no longer actively maintained, and the author's workflow has moved to DeepSeek Harness (see [Moving Hermes's Memory and Skills into DeepSeek Harness](../dsh/hermes-to-dsh-migration.md)) — start new projects on DSH directly. The commands and configuration below are kept as a historical record and still have reference value: the ideas behind them — model independence, the skills system, multi-platform gateways — are carried forward by DSH and other agents.
>
> Version numbers, model lists and pricing here are a snapshot from that time and may have changed since.

## What is Hermes Agent?

Hermes Agent is open-sourced by [Nous Research](https://nousresearch.com/) and belongs to the **AI coding / task-execution agent** category, alongside Anthropic's Claude Code and OpenAI's Codex CLI. It has one key difference:[^1]

**Hermes is not tied to any particular model.**[^2]

You can drive it with Anthropic, OpenAI, DeepSeek, a local model, or a Chinese model (Alibaba Qwen, Zhipu GLM, Kimi, MiniMax). Same tool, same configuration — swapping models is as easy as changing clothes.[^3]

Core features:

| Feature          | Description                                          |
| ---------------- | ---------------------------------------------------- |
| Multi-provider   | 20+ LLM providers, freely switchable, with automatic account-pool rotation |
| Skills system    | Remembers workflows and reuses them next time (self-improving) |
| Persistent memory | Remembers your preferences, environment details and project conventions across sessions |
| Multi-platform gateway | Telegram / Discord / Slack / WeChat / email and more |
| Subagents        | Spawns child agents to work in parallel (delegate_task) |
| Scheduled jobs   | Built-in cron scheduler for complex recurring workflows |
| MCP protocol     | Supports the Model Context Protocol for connecting external tools |
| Config files     | Multiple isolated profiles that do not interfere with each other |

Three kinds of people get value out of it:

- Developers: code review, refactoring, debugging, automated deployment
- Ops: server management, log analysis, monitoring and alerting
- Researchers: paper search, data cleanup, experiment management
- Anyone who needs a terminal plus AI

## Installing Hermes Agent

### One-command install (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

The install script detects the operating system, downloads the matching binary and completes the basic configuration.

### Verify the install

```bash
hermes --version
hermes doctor    # check dependencies and environment
```

`hermes doctor` tells you which components are ready and which are missing, and it is the first stop for troubleshooting.

### Where it installs

All of Hermes's data and configuration live under `~/.hermes/`:

```bash
~/.hermes/
├── config.yaml      # main config file
├── .env             # API keys and secrets
├── skills/          # installed skills
├── sessions/        # session records
├── logs/            # gateway and error logs
└── auth.json        # OAuth tokens and credential pool
```

### Windows (WSL) caveats

If you install on WSL, everything runs normally. A few known pitfalls:

- **Do not edit the config file with Notepad** — Windows saves UTF-8 with a BOM by default, which makes `hermes` report "No models provided". Fix: open it with `hermes config edit`, or save as UTF-8 Without BOM in VS Code.
- **Alt+Enter does not insert a newline in Windows Terminal** — Windows Terminal intercepts Alt+Enter for the fullscreen toggle. Use **Ctrl+Enter** instead.
- **The gateway may exit on WSL2 when the terminal closes** — enable `systemd=true` in `/etc/wsl.conf`.[^4]

### Full install on WSL2

The complete sequence inside WSL2 (Ubuntu):

```bash
sudo apt update
sudo apt install git -y
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.bashrc
```

The installer provisions Python 3.11 through `uv` and does not depend on the system `python` command. After that, run `hermes doctor` to check the environment; most optional dependencies (telegram-bot, Playwright Chromium) can be added later.

## Configuring an LLM provider

This is the most important step — Hermes ships without a model, so you have to tell it which LLM to use.

### Interactive setup

```bash
hermes setup      # start the setup wizard
hermes model      # choose and switch models
```

`hermes model` opens an interactive selector where you pick a provider first and then a specific model.

### Manual configuration

API keys go in `~/.hermes/.env` (this file is never committed to version control):

```bash
# only configure the providers you actually use
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxx
ANTHROPIC_API_KEY=sk-ant-xxxxxxxx
DEEPSEEK_API_KEY=sk-xxxxxxxx
GOOGLE_API_KEY=AIzaxxxxxxxx
```

The config file and model selection live in `~/.hermes/config.yaml`:

```yaml
model:
  default: anthropic/claude-sonnet-4
  provider: openrouter
```

### API key pool (multi-key rotation)

One account is not enough? Hermes lets you register several API keys for the same provider and rotate them automatically under load:

```bash
hermes auth add              # add credentials interactively
hermes auth list deepseek    # list every DeepSeek key
hermes auth remove deepseek 0 # remove the key at index 0
# when one key hits a rate limit, it switches to the next available key
```

### Common provider and model failures

First-time configuration usually gets stuck at the provider layer. **OpenRouter** is the cheapest route: one key unlocks a large set of models, and switching later is just a model name change. For a direct DeepSeek connection, keep the default Base URL `https://api.deepseek.com/v1`.

Write the key into `~/.hermes/.env`, or set it with `hermes config set OPENROUTER_API_KEY ...`, then confirm the credential was picked up with `hermes auth list`.

Two typical errors:

**Insufficient balance** — the DeepSeek account has no credit:

```text
HTTP 402: Insufficient Balance
Provider: deepseek Model: deepseek-reasoner
```

Top up, or switch straight back to OpenRouter.

**A free endpoint returning 500 forever** — the default or fallback model may land on free models such as `openrouter/owl-alpha` or `nvidia/nemotron-3-super-120b-a12b:free`, which intermittently return:

```text
HTTP 500: Internal Server Error
```

When a free endpoint is unstable, do not keep retrying — switch to a stable model:

```bash
hermes config set model anthropic/claude-3.5-sonnet
```

Open a new session (`hermes`) for the change to take effect; to continue an old session, use `hermes --resume <session-id>`. Other checks: `hermes doctor --fix` and `hermes config show`. If the Playwright browser tool is missing, install it:

```bash
cd ~/.hermes/hermes-agent && npx playwright install --with-deps chromium
```

Configuration lands in `~/.hermes/.env` and `config.yaml`, and `hermes model` lets you reconfigure it at any time.

## First use: from Hello World to real work

### Start an interactive session

```bash
hermes
```

This drops you into a shell-like interface where you can type and talk. Hermes can run commands, read and write files, search the web and browse pages.

### One-shot query mode

When you do not need an interactive session, use the `-q` flag:

```bash
hermes chat -q "list the 5 largest files in the current directory"
hermes chat -q "write a Python script to batch-rename these .jpg files"
```

### Launch with skills loaded

Skills are one of Hermes's most important features — think of them as plugins that tell Hermes how to do a particular kind of work:

```bash
hermes -s github-pr-workflow -s systematic-debugging
```

This loads both skills at startup, so Hermes immediately knows how to handle a GitHub PR and how to debug systematically.

### Core slash commands

Inside an interactive session, these are the ones you reach for most:

| Command            | Effect                        |
| ------------------ | ----------------------------- |
| `/new` or `/reset` | Start a new session (clears the context) |
| `/retry`           | Resend the previous message   |
| `/undo`            | Undo the last exchange        |
| `/model`           | Switch the model for the current session |
| `/yolo`            | Skip confirmation on dangerous commands (use with care) |
| `/help`            | Show every available command  |
| `/quit` or `/exit` | Exit the CLI                  |
| `/compress`        | Compact the context by hand (saves tokens) |
| `/skills`          | Search and install skills     |
| `/save`            | Save the session to a file    |
| `/history`         | Show the session history      |

### Worktree mode (task isolation)

```bash
hermes -w     # worktree mode, creates an isolated branch automatically
```

When you want Hermes working inside a code repository without colliding with your own edits, `-w` creates a git worktree as an isolated workspace.

## Core features in depth

### Skills

Skills are Hermes's most distinctive design. Not a rigid plugin but a **dynamically loaded instruction sheet** — it tells Hermes how to handle a given class of task.

Built-in skills group by purpose:

| Category      | Example skills                        |
| ------------- | ------------------------------------- |
| Software development | TDD, code review, project scaffolding, systematic debugging |
| DevOps        | CI/CD, Docker, Kubernetes             |
| Data science  | Jupyter Notebook, data analysis       |
| Creative      | ASCII art, architectural drawings, infographics |
| Career        | Résumé polish, interview prep, salary negotiation |
| Research      | Paper search, RSS monitoring, reference management |
| Social media  | Twitter/X posting, GIF search         |

Browsing and installing both live under the `hermes skills` subcommand:

```bash
hermes skills browse            # browse all available skills
hermes skills search "testing"  # search for testing-related skills
hermes skills install test-driven-development  # install the TDD skill
hermes skills list              # list installed skills
```

Once installed, load them on demand in a session:

```bash
/skill systematic-debugging    # load the debugging skill
/reload-skills                 # rescan installed skills
```

Custom skills take a different route — when you finish a complex task (say, wiring up a CI/CD pipeline), one command saves it as a skill you can reuse the next time a similar job comes up:

```bash
# Hermes will ask you: save this as a skill?
# once confirmed, load that skill on a later launch to reuse the whole flow
```

### Persistent memory

Hermes remembers who you are, what you like and what your project conventions are — across sessions and across days.

```bash
hermes memory status   # show memory system status
hermes memory setup    # configure the memory backend (built-in / Honcho / Mem0 …)
```

Memory comes in two kinds:

- **User profile**: who the user is (name, preferences, tone)
- **Memory**: environment details, project conventions, how tools are used

Say "I don't like long output, keep it short" once and Hermes remembers it from then on.

### Subagents (delegate task)

A complex task can be split into subtasks that run in parallel without interfering:

```bash
# Hermes calls delegate_task internally
# for example: build the front end and the back end at the same time
```

A subagent has its own session and terminal environment, and returns a summary when it finishes. Good for:

- Building several independent feature modules in parallel
- Searching several sources at the same time
- Running high-risk operations in an isolated environment

### Scheduled jobs (cron)

A scheduler much like Linux cron, except the jobs can be complex AI workflows:

```bash
hermes cron create "0 9 * * *"    # run at 9am every day
hermes cron list                   # list all jobs
hermes cron run <job_id>          # trigger once right now
```

For example: scrape Hacker News's top stories every morning, summarise them, and push the result to Telegram.

### Multi-platform gateway

This is the piece that turns Hermes into an AI assistant that travels with you:

```bash
hermes gateway setup    # choose which platforms to connect
hermes gateway run      # run the gateway in the foreground
hermes gateway install  # install as a background service
hermes gateway status   # show running status
```

The supported platforms cover the mainstream messengers plus self-hosted options: Telegram, Discord, Slack, WhatsApp, Signal, Email, SMS, Matrix, DingTalk, Feishu, WeCom, Home Assistant and 15+ in total.

Once configured, you can:

- Message Hermes on Telegram and have it operate your server
- @Hermes on Discord and have it review code
- Send it a task by email

## Model recommendations: the July 2026 market

Which model drives Hermes directly shapes the experience. These are my recommendations after real use:

### Best overall: Claude Sonnet 4

> Provider: Anthropic (via OpenRouter or direct)
> Model name: anthropic/claude-sonnet-4

Claude Sonnet 4 is currently one of the best models across all three of **code generation, tool calling and instruction following**. Driving Hermes with it gives the best development experience.

Suited to everyday coding, code review, complex debugging and architecture design; mid-to-high price, rated ★★★★★.

### Best value: DeepSeek V4 / V3

> Provider: DeepSeek
> Model name: deepseek/deepseek-v4 or deepseek/deepseek-v3

DeepSeek's models are reachable directly from inside China, perform close to the front runners, and cost far less. V3 is entirely sufficient for everyday tasks, and V4 goes further on programming reasoning.

Suited to everyday development, Chinese-language work and tight budgets; cheap, rated ★★★★★.

### Strongest reasoning: Claude Opus 4 / o4

> Provider: Anthropic / OpenAI
> Model name: anthropic/claude-opus-4 or openai/o4

When the problem is genuinely hard (mathematical proofs, complex architecture decisions, long chains of reasoning), reach for these "heavy" models. They cost more, so they suit occasional use.

Suited to complex reasoning, critical decisions and maths/algorithm problems; expensive, rated ★★★★.

### Light and fast: Gemini 2.5 Flash / GPT-4o Mini

> Provider: Google / OpenAI
> Model name: google/gemini-2.5-flash or openai/gpt-4o-mini

For rapid iteration and a lot of simple queries, switching to a lightweight model cuts cost sharply and speeds up responses.

Suited to simple Q&A, batch processing and prototyping; very cheap, rated ★★★★.

### Chinese models

> Alibaba Qwen: dashscope/qwen-max or qwen-plus
> Zhipu GLM-4: glm/glm-4-plus
> Kimi / Moonshot: kimi/kimi-latest
> DeepSeek: deepseek/deepseek-v3

Chinese models do well in Chinese-language scenarios, and latency on a direct domestic connection is low. If you use Hermes from a network inside China, DeepSeek and Alibaba Qwen are the first choice.

### Local models

> Provider: Local (Ollama / llama.cpp / vLLM)
> Config: model.base_url = <http://localhost:11434/v1>

If the data-privacy requirement is strict, or you want zero cost, run a local model. Recommended:

- Qwen 2.5 32B (quantised): the strongest Chinese model that runs locally
- DeepSeek's distilled variants: 7B up to 33B
- Llama 3.1 8B/70B: the most mature community ecosystem

Note: a local model's ceiling depends on your hardware. Anything above 32B needs at least 24GB of VRAM.

### Mixed strategy (recommended)

In practice the best approach is to **switch models by task** rather than settling on one:

```yaml
# example config.yaml
model:
  default: anthropic/claude-sonnet-4 # everyday workhorse

delegation:
  model: deepseek/deepseek-v3 # cheaper model for subagents
```

Or switch at any point in a session with `/model`:

```bash
/model deepseek/deepseek-v3   # switch to DeepSeek
/model anthropic/claude-sonnet-4  # switch back to Claude
```

### Model cheat sheet

| Use case            | Recommended model             | Provider      | Cost     |
| ------------------- | ----------------------------- | ------------- | -------- |
| Everyday coding, development | Claude Sonnet 4     | Anthropic     | Medium   |
| Chinese-language work, value for money | DeepSeek V3/V4 | DeepSeek  | Low      |
| The hardest reasoning | Claude Opus 4              | Anthropic     | High     |
| Batch lightweight tasks | Gemini 2.5 Flash         | Google        | Very low |
| Code review         | Claude Sonnet 4 / DeepSeek V4 | —             | Medium / low |
| Chinese writing     | DeepSeek V3 / Qwen Max        | DeepSeek/Alibaba | Low  |
| Data privacy first  | Local Qwen 2.5 32B            | Local         | Free     |

## Advanced techniques

### Credential pool (automatic key rotation)

If you have several DeepSeek or OpenRouter accounts, a pool keeps you clear of rate limits:

```bash
hermes auth add              # add the first key
hermes auth add              # add the second key
hermes auth list deepseek    # confirm
# rotation happens automatically at request time
```

### Profiles (environment isolation)

Keep work and personal environments apart:

```bash
hermes profile create work --clone   # clone from the current config
hermes profile create personal       # create an empty profile
hermes profile use work              # switch to the work profile
hermes work                          # launch with the work profile (alias generated automatically)
```

Each profile has its own config, .env, sessions, skills and memory.

### MCP server integration

If you have an MCP-compatible service (a database, a filesystem, and so on), Hermes can call it directly:

```bash
hermes mcp add my-db --command "npx @modelcontextprotocol/server-postgres"
hermes mcp list
```

### Session resume and branching

Interrupted halfway through? Pick it up seamlessly next time:

```bash
hermes -c                      # resume the most recent session
hermes -r 20260714_083021_xxx  # resume a specific session
# /branch forks the current session, much like git branch
```

### Working alongside Claude Code / Codex

You can have Hermes coordinate other agents:

> "Write me a React component, then have Claude Code review the code quality"

Hermes does it through `delegate_task` or by launching a Claude Code process directly.

## Updates and network troubleshooting

`hermes update` pulls the upstream repository from GitHub, and on a network inside China this is the step most likely to fail. Failures come in two kinds, and they need completely different handling.

### Error: Network error

Typical output:

```text
⚕ Updating Hermes Agent...
→ Fetching updates...
✗ Network error — cannot reach the remote repository.
fatal: unable to access 'https://github.com/NousResearch/hermes-agent.git/':
Failed to connect to github.com port 443 after 135040 ms
```

First work out whether the proxy is not taking effect or whether the configuration forces a direct connection. Verify both ways with curl:

```bash
curl -x http://127.0.0.1:7897 -I https://github.com    # through the proxy
curl --noproxy '*' -I https://github.com               # direct
```

If the proxied request returns 200 and the direct one times out, the network is fine and git simply is not using the proxy. Inspect git's proxy configuration:

```bash
git config --global --list --show-origin | grep -i proxy
```

The pitfall here is an **empty value**. If you see:

```text
file:/home/<user>/.gitconfig  http.https://github.com.proxy=
```

that is not "no proxy set" — it is an **explicit demand that github.com be reached directly**. An empty value in git means the proxy is disabled. It usually comes from an empty value set earlier by hand to get around `GnuTLS handshake failed`, and afterwards even Clash in TUN mode cannot save it, because git has already decided at the configuration layer not to use a proxy.

Git's proxy settings override in three levels, highest first:

| Priority | Setting | Scope |
| :-- | :-- | :-- |
| 1 | `http.https://github.com.proxy` | github.com only |
| 2 | `http.proxy` | All https requests |
| 3 | `https_proxy` / `http_proxy` environment variables | All http(s) requests |

So a URL-level empty value overrides everything below it. Point it at the real proxy:

```bash
git config --global http.https://github.com.proxy http://127.0.0.1:7897
```

To undo it, `git config --global --unset http.https://github.com.proxy`.

To confirm which path a request actually took, turn on git's verbose output:

```bash
GIT_CURL_VERBOSE=1 git ls-remote origin HEAD
```

`Establish HTTP proxy tunnel to github.com:443` in the output means it went through the proxy; `Trying <IP>:443` means a direct connection. This pair of clues is far more reliable than the error text, and the same method works for other git network problems.

### Error: fetch is very slow or hangs

The other symptom is a command that hangs with no output for tens of seconds to several minutes and then times out. Before rerunning it, work out whether it is actually downloading or genuinely dead:

```bash
ps aux | grep -E "git fetch|index-pack"
ls -la .git/objects/pack/ | grep tmp_pack
```

If you see `index-pack --pack_header=2,207824` and the `.git/objects/pack/tmp_pack_*` files keep growing, it really is downloading. This happens when upstream history has been rewritten by a force-push: local and remote share almost no commits, so git can only pull the whole pack — hundreds of thousands of objects, several hundred MB, with speed entirely at the mercy of proxy bandwidth.

One thing that misleads people: **the exit code after a pipe is not git's**:

```bash
timeout 60 git fetch origin 2>&1 | tail -20
echo "exit: $?"
```

`$?` is `tail`'s exit code and is always 0. To get git's own, use `${PIPESTATUS[0]}`:

```bash
timeout 60 git fetch origin 2>&1 | tail -20
echo "git exit: ${PIPESTATUS[0]}"
```

Repeated interruptions also leave partial packs behind; `git count-objects -v` reports `warning: garbage found`, and a few dozen `tmp_pack_*` files can add up to several GB. After one successful `hermes update` git cleans up by itself, so deleting them by hand is unnecessary.

The conclusion is not to wait in the foreground: background the update, write to a log, and get on with something else.

```bash
hermes update --yes > /tmp/hermes_update.log 2>&1 &
tail -f /tmp/hermes_update.log
```

A complete slow update is roughly fetch (the bulk) + reset to align + `uv` installing dependencies + the Web UI build; at 0.5–2 MB/s of proxy bandwidth, a dozen minutes is normal. Confirm with `hermes --version` when it finishes — output containing `Up to date` and the upstream commit hash means success.

## FAQ

### Q: How does Hermes differ from other agents?

- Claude Code: supports Anthropic models only, and focuses on code development.
- Codex CLI: made by OpenAI, tied to OpenAI models.
- OpenCode: open source, but comparatively basic.
- Hermes: not tied to a model, multi-platform, with a skills system and persistent memory — currently the richest open-source agent ecosystem.

### Q: Can Hermes run dangerous commands safely?

By default Hermes asks for confirmation before destructive commands such as `rm -rf` or `git reset --hard`. You can also:

```bash
hermes config set approvals.mode smart   # smart approval (recommended)
hermes --yolo                            # skip every confirmation (not recommended)
```

### Q: What is the difference between a skill and a prompt?

A skill is **reusable structured knowledge** — steps, code snippets, caveats, verification methods. An ordinary prompt is a colloquial instruction. Skills can be version-controlled, searched, shared and loaded automatically.

### Q: How do I upgrade to the latest version?

```bash
hermes update   # detect and update automatically
```

### Q: Where do I find more skills?

```bash
hermes skills browse           # browse the skill catalogue in the terminal
# or visit: https://hermes-agent.nousresearch.com/docs/reference/skills-catalog
```

## Conclusion

The value of this post is not in telling you to install Hermes now — its install script and model list are frozen at July 2026. What still holds is the way it approached the problem: models are replaceable, capability is accumulated as skills, and an agent can move between the terminal and multiple platforms. DSH later inherited those designs, and if you want to keep going down this road, [Moving Hermes's Memory and Skills into DeepSeek Harness](../dsh/hermes-to-dsh-migration.md) is the better read.

To reproduce the troubleshooting here (especially the network part), the commands are kept exactly as they were in that environment; paths and ports need substituting for your own setup.

[^1]: [Hermes Agent GitHub repository](https://github.com/NousResearch/hermes-agent)

[^2]: [Provider configuration guide](https://hermes-agent.nousresearch.com/docs/integrations/providers)

[^3]: [DeepSeek website](https://deepseek.com/)

[^4]: [Official documentation](https://hermes-agent.nousresearch.com/docs/)
