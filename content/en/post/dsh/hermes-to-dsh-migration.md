---
title: Moving Hermes's Memory and Skills into DeepSeek Harness
slug: hermes-to-dsh-migration
date: 2026-09-08T21:11:05+08:00
description: A full record of wiring Hermes's markdown assets into dsh's native skill mechanism — flattening the nested directories, hooking up the auto-injected AGENTS.md, and the pitfalls hit along the way.
tags:
  - deepseek
  - dsh
  - hermes-agent
  - migration
  - skill
categories:
  - ai
---

> dsh (DeepSeek Harness) has no "import from Hermes" button and no memory service, but its skill discovery mechanism is ready to use: flatten Hermes's nested categories by one level into `~/.dsh/skills/` and 144 skills take effect immediately, no restart needed. Memory is hooked up by pointing at it from the global instructions in `~/.dsh/AGENTS.md`. There is no dedicated migration tool for any of this; it all comes down to understanding the directory conventions on both sides.[^1]

## What Hermes has

Both kinds of asset to move are markdown:

| Data    | Location (WSL / Linux) | Shape                                                       | Migration route                  |
| ------- | ---------------------- | ----------------------------------------------------------- | -------------------------------- |
| Memory  | `~/.hermes/memories/` | `MEMORY.md` (environment and toolchain), `USER.md` (personal preferences) | Copy, then point global instructions at it |
| Skills  | `~/.hermes/skills/`   | One directory per skill: `SKILL.md` plus optional `references/`, `scripts/` | Flatten, then drop into the skills root |

The native Windows build uses the same layout under `%USERPROFILE%\.hermes`. The library measured in practice here held 145 `SKILL.md` files (one of them archived under `.archive/`), with 144 active skills.

## Exporting

Run this on the side where Hermes lives. Skills and memory come out in one go:

```bash
mkdir -p ~/hermes-migrate
cp ~/.hermes/memories/MEMORY.md ~/.hermes/memories/USER.md ~/hermes-migrate/
cp -r ~/.hermes/skills ~/hermes-migrate/skills
```

If dsh runs on Windows while Hermes lives in WSL, skip the quoting hell of the `wsl` command and use the UNC path directly: `\\wsl.localhost\<distro>\home\<user>\.hermes\`.

## The core pitfall: dsh's skill discovery scans only one level

dsh's skill discovery (`dsh-skill-filesystem`) recognises only two shapes:

- Directory package: `<root>/<name>/SKILL.md`
- Single file: `<root>/<name>.md`

Nested `**/SKILL.md` patterns are never recognised. Hermes nests by category: skills sit in `<category>/<skill-name>/SKILL.md`. Copy that over as-is and dsh will not find a single one.

So the first step is to flatten the category layer, promoting every skill directory to exactly one level under the root:

```bash
SRC="$HOME/.hermes/skills"
DST="$HOME/.hermes-migrate-flat"
mkdir -p "$DST"
# only walk the real category tree: hidden directories like .cache hold plenty of unrelated SKILL.md files
find "$SRC" -mindepth 2 -maxdepth 4 -name SKILL.md -not -path '*/.*' |
  while read -r f; do
    cp -r "$(dirname "$f")" "$DST/$(basename "$(dirname "$f")")"
  done
```

The internal structure of each skill package is preserved, so relative references to `references/` and `scripts/` in the body keep working.

It is worth keeping the directory name aligned with the `name` in the `SKILL.md` front matter (of the 144 measured in practice, 3 disagreed, for example directory `creative-ideation` with `name: ideation`). Discovery mainly looks at the front matter, but keeping the two aligned avoids confusion later.

## Putting them into dsh: `~/.dsh/skills/`

dsh scans skill roots by priority, lower numbers first:

| Priority | Location                  | Notes                                                     |
| -------- | ------------------------- | --------------------------------------------------------- |
| 100      | `<project root>/.dsh/skills`    | Project level, where project root = the nearest `.git` ancestor directory |
| 200      | `<project root>/.agents/skills` | Project level (general agent convention)                  |
| 400      | `<dshHome>/skills`        | **User level, where these landed**                        |
| 500      | `~/.agents/skills`        | User level (general agent convention)                     |

The reason for 400: it is the user-level root that dsh reserves specifically for personal skills, it works globally across projects, and it does not shove tens of megabytes of markdown into a git repository.

```bash
mkdir -p ~/.dsh/skills
cp -r ~/hermes-migrate-flat/* ~/.dsh/skills/
```

No restart needed: the skills directory is watched live, so additions, deletions and edits show up in the skill catalogue at the next model step.

## Memory: no service, so use the global instructions

dsh has no persistent memory service like Hermes's, so "migrating memory" can only mean two things:

1. Put `MEMORY.md` and `USER.md` somewhere the agent can read them;
2. Make the agent know where to read them in every session.[^2]

The second step relies on `~/.dsh/AGENTS.md` — injected **automatically on the first request of every session** by the `dsh-agent-instructions` plugin (user level, injected before project level). The file holds only pointers, never a copy of the content:

```markdown
## Personal memory

Read these first when the task calls for it:

- `~/.dsh/MEMORY.md` — environment and toolchain
- `~/.dsh/USER.md` — personal preferences

These two files contain personal information: never copy them into any repository, never commit them.
```

So the availability of memory shifts from "a manual reminder every time" to "every session is told where to read". The division of labour is threefold: `AGENTS.md` injects the pointers, the skills root supplies the skills, and `MEMORY.md` stores the content.

## Verifying

The skill count matches (Windows PowerShell):

```powershell
(Get-ChildItem "$env:USERPROFILE\.dsh\skills" -Directory).Count
```

The directory took effect: the skill catalogue in a new session should list the imported skills, with no restart. Measured in practice, the catalogue went from 1 entry to 145 (144 imported plus the 1 that was already on this machine).

Memory is injected: the contents of `~/.dsh/AGENTS.md` show up in the session context.

A front matter pitfall: dsh requires both `name` (lowercase kebab-case) and `description`, and a missing or malformed value means the skill is **silently dropped** — it does not appear in the catalogue and no warning is given. So after importing, check them one by one rather than trusting the total.

## Pitfalls hit

- `~/.hermes/skills/.cache/` holds plenty of unrelated `SKILL.md` files: running `find ~/.hermes/skills -name SKILL.md` bare will also scoop up nested copies inside the `uv` cache. Restrict it to the real category tree (`-not -path '*/.*'`).
- What `maxdepth` means: `find`'s `-maxdepth` counts from the base directory. A three-level structure (`category/subcategory/skill/SKILL.md`) needs `-maxdepth 4`; writing 3 silently misses the deepest level.
- `.archive/` is not an active skill: Hermes keeps archived skills under the skills root, so exclude them by directory name.
- `AGENTS.md` refreshes on touch, not on change: dsh does not watch it, so edits take effect through a new session or a file operation; the skills directory, by contrast, has a real watcher and applies immediately.

## How this maps onto Hermes's mechanisms

Migration moves data only; the mechanisms have to be set up separately. The correspondences:

| Capability     | Hermes                                    | dsh today                                          |
| -------------- | ----------------------------------------- | -------------------------------------------------- |
| Skills         | markdown + front matter, nested by category | markdown + front matter, **must be flattened one level** |
| Memory         | `MEMORY.md` / `USER.md`                  | no service, pointers via `AGENTS.md`               |
| Global preferences | memory injected automatically          | `AGENTS.md` injected automatically                 |
| Subagents      | `delegate_task`                           | `subagent` / `subagent_fork`                       |
| MCP            | native support                            | third-party memory MCPs via `dsh-mcp-client`       |

If you genuinely need searchable memory, hook up an MCP memory service per the official docs[^3] (pick one of Reference Memory, Memorix or Engram). That was not done here — a file reference library plus global instructions was enough, and markdown assets can always be moved again later.[^4]

## Conclusion

The migration path for dsh comes down to one sentence: **align the structure first, add the mechanisms as needed.**

- Confirm the target's discovery rules before you start. The fact that skill discovery scans only one level is what makes the whole process a "flatten" job rather than a "copy" job.
- Do not expect memory to load automatically; point at it from `~/.dsh/AGENTS.md` for the lowest cost and the most stable result.
- Put things in the user-level skills root (`~/.dsh/skills/`) rather than in a project, and one copy of the assets serves everywhere without polluting any repository.

dsh is still a developer preview and mechanisms will change; but as long as the assets are plain markdown, moving house is always just a copy-paste away.[^5]

[^1]: [Hermes Agent workflow notes](../ai/hermes-agent-guide.md)

[^2]: [MCP Reference Memory server](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)

[^3]: [Official docs: connecting third-party memory MCP services](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/mcp-memory.zh.md)

[^4]: [deepseek-harness (GitHub)](https://github.com/deepseek-ai/deepseek-harness)

[^5]: [Getting Started with DeepSeek Harness](dsh-guide.md)
