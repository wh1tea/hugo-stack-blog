---
title: Git Workflow with VS Code and Docker
slug: git-workflow-vscode-docker
date: 2026-07-14
description: Day-to-day use of the VS Code Source Control panel and GitLens, plus the Git workflow and ignore rules for a Docker and Node.js project.
tags:
  - vscode
  - docker
categories:
  - git
---

The `git` command in a terminal can do everything, but staging, committing and switching branches are two clicks in the VS Code panel; and once a project is containerised there is a second set of ignore rules to maintain, or `node_modules` ends up copied into the image. Neither is complicated. What actually goes wrong is identity: a container does not inherit the host's global Git identity.

## VS Code's built-in Git

Click the Git icon in the sidebar (or press `Ctrl+Shift+G`) to open the Source Control panel, where the daily operations are all visual:[^1]

| Action | In the panel |
| ----------- | -------------------------------- |
| Stage | Click the `+` beside a file to add it to the staging area |
| Commit | Type a commit message and click `✔` |
| Branches | Click the branch name in the status bar to create or switch |
| Push / pull | Choose `Push` or `Pull` from the `...` menu |

### The GitLens extension

GitLens[^2] is the first-choice Git enhancement: it shows the last author and commit message at the end of each line, and adds a commit graph, file history, line-level blame and more, each a click away from the full diff.

## The Docker + Node.js workflow

Taking a Node.js project as the example, the Git process for containerised development is the same as for any project; what matters is getting both sets of ignore rules right.

### Initialise and commit

```bash
git init
git add .
git commit -m "Initial commit with Node.js project"
```

### .gitignore and .dockerignore

`node_modules` is large and can be rebuilt at any time, so it has to be excluded; a container build does not need it either, nor `.git`:

```text
# .gitignore
node_modules/
```

```text
# .dockerignore
node_modules/
.git/
```

### Pushing to the remote

```bash
git remote add origin <remote-url>
git push -u origin main
```

If the first push reports an authentication failure, set up password-free SSH first: [Configuring GitHub SSH Authentication](git-github-ssh.md).

### Developing inside the container

Open the project with VS Code's Dev Containers extension to work inside the container environment, where committing is no different from working locally:

```bash
git add .
git commit -m "Add new feature"
git push
```

Containers do not share the host's global Git identity, so confirm that `user.name` and `user.email` are set before the first commit; how to configure them is in [Configuring Git for Windows](git-for-windows.md).

## FAQ

| Problem | Fix |
| ---------- | ------------------------------------------------------------------------- |
| A file deleted by mistake | If it was committed, `git checkout HEAD -- file.txt`; if it was staged, `git restore file.txt` |
| Push fails | Run `git pull --rebase` to get the latest, then check permissions and the branch name |
| Line endings inconsistent | Configure `.gitattributes` and `core.autocrlf`, then run `git add --renormalize .` |
| Certificate errors | With OpenSSL check `http.sslCAInfo`; with Schannel confirm the certificate is imported into the Windows certificate store |

## Conclusion

The panel and the command line are not either-or: small changes are quicker in the panel, while bulk operations and anything whose output you need to read (`rebase -i`, `fetch` on a large repository) are still faster in a terminal. What really gets overlooked in container development is not the commands but the environment — a container has none of the host's global configuration, so `user.name`, `user.email` and the SSH agent all have to be confirmed again inside it. For the complete command reference see [Git Cheat Sheet: Common Commands by Task](git-cheat-sheet/index.md).

[^1]: [VS Code documentation — Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview)

[^2]: [GitLens — Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
