---
title: VS Code Extension Setup
slug: vscode-extensions-config
date: 2025-07-15
description: A complete inventory of the 82 VS Code extensions currently installed, grouped by function with the purpose of each, plus suggestions for the redundant, conflicting and abandoned ones and a cleanup plan.
tags:
  - configuration
  - extension
  - ide
  - productivity
  - vscode
categories:
  - devtool
---

> Extensions are VS Code's biggest advantage and also the place where it most easily grows heavy. This inventory covers the 82 extensions in the current environment, grouped by language and purpose, with a keep-or-drop verdict after each category and the cleanup candidates collected at the end.

## Python development

| Extension ID                          | Purpose                                                   |
| ------------------------------------- | --------------------------------------------------------- |
| `ms-python.python`                    | Core Python language support: IntelliSense, debugging, environment management |
| `ms-python.vscode-pylance`            | Python language server built on Pyright: type checking, completion, navigation |
| `ms-python.debugpy`                   | Python debugger with breakpoints, watch, call stack       |
| `ms-python.black-formatter`           | Black formatting (automatic PEP 8 formatting)             |
| `ms-python.flake8`                    | Flake8 linting (style plus logic errors)                  |
| `ms-python.isort`                     | Automatic sorting and grouping of imports                 |
| `ms-python.vscode-python-envs`        | Visual Python environment management                      |
| `ms-toolsai.jupyter`                  | Native Jupyter Notebook support                           |
| `ms-toolsai.vscode-jupyter-cell-tags` | Jupyter cell tag management                               |
| `ms-toolsai.vscode-jupyter-slideshow` | Jupyter Notebook to slide deck                            |

> The Python toolchain is complete — Pylance + Black + Flake8 + isort is the industry standard combination — and the Jupyter ecosystem is covered too. No redundancy.

## Java / Spring development

| Extension ID                           | Purpose                                                   |
| -------------------------------------- | --------------------------------------------------------- |
| `redhat.java`                          | Java language server (Eclipse JDT based): completion, navigation, refactoring |
| `vscjava.vscode-java-pack`             | Java extension pack (aggregate launcher)                  |
| `vscjava.vscode-java-debug`            | Java debugger                                             |
| `vscjava.vscode-java-dependency`       | Java project dependency view                              |
| `vscjava.vscode-java-test`             | Java unit test runner (JUnit)                             |
| `vscjava.vscode-gradle`                | Gradle build tool support                                 |
| `vscjava.vscode-maven`                 | Maven build tool support                                  |
| `vscjava.vscode-spring-boot-dashboard` | Spring Boot project dashboard (start, stop, monitor)      |
| `vscjava.vscode-spring-initializr`     | Spring Initializr project creation wizard                 |
| `vmware.vscode-boot-dev-pack`          | Spring Boot development pack (aggregate)                  |
| `vmware.vscode-spring-boot`            | Spring Boot application support (config hints, navigation) |
| `pleiades.java-extension-pack-jdk`     | JDK auto-configuration + Java + Spring Boot extension bundle |
| `oracle.oracle-java`                   | Oracle Java platform support                              |

> Java/Spring coverage is very thorough, with both Maven and Gradle supported and the full Spring Boot toolchain in place.  
> `pleiades.java-extension-pack-jdk` overlaps heavily with `vscjava.vscode-java-pack` + `vmware.vscode-boot-dev-pack`: if the JDK environment is already configured properly (`JAVA_HOME` is set), `pleiades` can go. `oracle.oracle-java` overlaps with `redhat.java`, so keep one of the two — `redhat.java`, being the more active project, is the better keep.[^1]

## C / C++ development

| Extension ID                        | Purpose                                             |
| ----------------------------------- | --------------------------------------------------- |
| `ms-vscode.cpptools`                | Core C/C++ support (language server, debugger, IntelliSense) |
| `ms-vscode.cpptools-extension-pack` | C/C++ extension pack (aggregate launcher)           |
| `ms-vscode.cpptools-themes`         | C/C++ syntax colour themes                          |
| `ms-vscode.cpp-devtools`            | C/C++ developer tooling enhancements                |
| `ms-vscode.cmake-tools`             | CMake build support (with syntax highlighting)      |

> cpptools + CMake, the standard combination.

## Dart / Flutter

| Extension ID          | Purpose                                       |
| --------------------- | --------------------------------------------- |
| `dart-code.dart-code` | Core Dart language support                    |
| `dart-code.flutter`   | Flutter framework support (hot reload, widget completion, debugging) |

> A standard combination, nothing redundant.

## Web / front end

| Extension ID                    | Purpose                                                |
| ------------------------------- | ------------------------------------------------------ |
| `vue.volar`                     | Official Vue 3 language tooling (highlighting, completion, formatting, type checking)[^2] |
| `formulahendry.auto-close-tag`  | Automatic tag closing for HTML/JSX                     |
| `formulahendry.auto-rename-tag` | Renames the matching tag in sync                       |
| `formulahendry.code-runner`     | Runs code snippets in one click                        |
| `ritwickdey.liveserver`         | Local HTTP server plus auto refresh                    |

> `vue.volar` has replaced `octref.vetur` (Vue 2 is obsolete), and the duplicate `ms-vscode.live-server` along with the redundant `techer.open-in-browser` were removed. The current combination is lean and effective.

## Git / version control

| Extension ID         | Purpose                                           |
| -------------------- | ------------------------------------------------- |
| `eamodio.gitlens`    | Git history, code authorship annotations, file comparison, branch management |
| `mhutchie.git-graph` | Visualisation of the Git commit graph             |

> `donjayamanne.githistory` and `mk12.better-git-line-blame` were removed; GitLens covers both completely. The remaining pair splits the work: GitLens handles day-to-day operations, Git Graph draws the topology.[^3]

## Code quality / formatting

| Extension ID                            | Purpose                                      |
| --------------------------------------- | -------------------------------------------- |
| `esbenp.prettier-vscode`                | Prettier general formatting (JS/TS/CSS/JSON/MD) |
| `dbaeumer.vscode-eslint`                | ESLint JavaScript linting                    |
| `sonarsource.sonarlint-vscode`          | SonarLint code quality analysis              |
| `davidanson.vscode-markdownlint`        | Markdown syntax and style checking           |
| `inferrinizzard.prettier-sql-vscode`    | Prettier formatting for SQL specifically     |
| `editorconfig.editorconfig`             | EditorConfig support (one coding style across editors)[^4] |
| `streetsidesoftware.code-spell-checker` | Spell checker                                |

> `rvest.vs-code-prettier-eslint` was deleted (the official Prettier extension now bundles the functionality) along with `lacroixdavid1.vscode-format-context-menu` (replaceable by `Shift+Alt+F` or `editor.formatOnSave`). Only one SQL formatter implementation remains, so there is no conflict.

## Databases / SQL

| Extension ID                            | Purpose                    |
| --------------------------------------- | -------------------------- |
| `ms-mssql.mssql`                        | SQL Server connections and queries |
| `ms-mssql.data-workspace-vscode`        | SQL data workspace         |
| `ms-mssql.sql-bindings-vscode`          | Azure SQL Bindings         |
| `ms-mssql.sql-database-projects-vscode` | SQL database project management |
| `mtxr.sqltools`                         | SQL Tools general database client |
| `mtxr.sqltools-driver-mysql`            | SQL Tools MySQL driver     |

> If only SQL Server is in use, `mtxr.sqltools` is redundant; if MySQL, PostgreSQL and other engines are needed, keeping `sqltools` is the more flexible choice. `data-workspace` and `sql-bindings` are experimental features carried over from Azure Data Studio and can go when not required.

## Docker / Kubernetes / containers

| Extension ID                                  | Purpose                                |
| --------------------------------------------- | -------------------------------------- |
| `ms-azuretools.vscode-docker`                 | Docker container management (images, containers, Compose) |
| `ms-vscode-remote.remote-containers`          | Remote development — attach to a container (the current identifier) |
| `ms-kubernetes-tools.vscode-kubernetes-tools` | Kubernetes cluster management          |
| `exiasr.hadolint`                             | Dockerfile static analysis             |

> `ms-azuretools.vscode-containers` and `ms-vscode-remote.remote-containers` do exactly the same job; the former is the old identifier and is deprecated, so only the latter was kept.

## Markdown / documentation

| Extension ID                     | Purpose                                           |
| -------------------------------- | ------------------------------------------------- |
| `yzhang.markdown-all-in-one`     | Markdown enhancements (table of contents, auto numbering, maths, shortcuts) |
| `davidanson.vscode-markdownlint` | Markdown syntax checking (as above)               |
| `marp-team.marp-vscode`          | Marp Markdown to slide decks (a PPT alternative)  |
| `hediet.vscode-drawio`           | draw.io flowchart and architecture diagram editor |
| `eliostruyf.vscode-front-matter` | Front matter metadata management (for blogs and docs) |

> The Markdown environment is well rounded, and the addition of `front-matter` makes document metadata easy to manage. No redundancy.

## Themes / visual polish

| Extension ID                  | Purpose                                    |
| ----------------------------- | ------------------------------------------ |
| `dracula-theme.theme-dracula` | Dracula dark theme                         |
| `oderwat.indent-rainbow`      | Colour-coded indentation levels            |
| `leodevbro.blockman`          | Nested code block highlighting             |
| `hoovercj.vscode-power-mode`  | Screen shake and particle effects while typing |
| `mechatroner.rainbow-csv`     | Column colouring for CSV files             |
| `aaron-bond.better-comments`  | Comment colour classes (TODO/FIXME/INFO each get a colour) |
| `mikestead.dotenv`            | `.env` file syntax highlighting            |
| `zhucy.project-tree`          | Project file tree diagram generator        |

> `hoovercj.vscode-power-mode` is a novelty and tiring over long sessions; enable it on demand. `zhucy.project-tree` is a one-off tool (it generates directory structure diagrams) rather than a daily extension and can be dropped at will.

## Productivity / efficiency tools

| Extension ID                             | Purpose                      |
| ---------------------------------------- | ---------------------------- |
| `alefragnani.bookmarks`                  | Line bookmark management (jump, mark) |
| `alefragnani.project-manager`            | Project manager (fast project switching) |
| `gruntfuggly.todo-tree`                  | Tree view of TODO/FIXME/HACK markers |
| `intellsmi.comment-translate`            | Comment translation (select English, get Chinese) |
| `ms-ceintl.vscode-language-pack-zh-hans` | VS Code Chinese interface language pack |
| `christian-kohler.npm-intellisense`      | npm package name completion  |
| `tushortz.pygame-snippets`               | Pygame code snippets         |
| `leetcode.vscode-leetcode`               | LeetCode practice extension  |

> `wayou.vscode-todo-highlight` was removed (Todo Tree covers it), as was `shardulm94.trailing-spaces` (the native `"files.trimTrailingWhitespace": true` does the job). `tushortz.pygame-snippets` is only useful in Pygame projects and can go if that is not a general scenario.

## For Vim users

| Extension ID    | Purpose                                      |
| --------------- | -------------------------------------------- |
| `vscodevim.vim` | Vim key binding emulation (operator-pending mode, macro recording, and more) |

> If enabled, set `"vim.useCtrlKeys": false` in `settings.json` to keep only Vim's navigation mode and avoid clashing with VS Code's native shortcuts.

## Other tools

| Extension ID                           | Purpose                                   |
| -------------------------------------- | ----------------------------------------- |
| `github.vscode-github-actions`         | Syntax highlighting and validation for GitHub Actions workflow files |
| `juanallo.vscode-dependency-cruiser`   | Visualised project dependency graphs      |
| `sidhantsriv.visor`                    | Code overview and minimap enhancements (thumbnail-style navigation) |
| `redhat.vscode-xml`                    | XML language support (highlighting, validation, formatting) |
| `redhat.vscode-yaml`                   | YAML language support (highlighting, validation, completion) |
| `ms-dotnettools.vscode-dotnet-runtime` | .NET runtime support (for running .NET projects) |

> These serve specific scenarios; if the day job involves no GitHub Actions, dependency analysis, XML/YAML editing or .NET development, disable them as needed.

## Totals

**Current total: 82 extensions**

By category:

| Category               | Count  |
| ---------------------- | ------ |
| Python toolchain       | 10     |
| Java / Spring          | 13     |
| C / C++                | 5      |
| Dart / Flutter         | 2      |
| Web / front end        | 5      |
| Git tooling            | 2      |
| Code quality / formatting | 7   |
| Databases / SQL        | 6      |
| Docker / K8s           | 4      |
| Markdown / documentation | 5    |
| Themes / visuals       | 8      |
| Productivity           | 8      |
| Vim bindings           | 1      |
| Other tools            | 6      |
| **Total**              | **82** |

## Cleanup plan for the current list

These extensions are the first to clear out:

| Extension                                                | Problem                                                 | Action |
| -------------------------------------------------------- | ------------------------------------------------------- | ------ |
| `pleiades.java-extension-pack-jdk`                       | Overlaps Java Pack + Boot Dev Pack; redundant once the JDK is configured | Remove |
| `oracle.oracle-java`                                     | Overlaps `redhat.java`, which is the more active project | Remove |
| `lacroixdavid1.vscode-format-context-menu`               | `Shift+Alt+F` or `formatOnSave` covers it              | Remove |
| `hoovercj.vscode-power-mode`                             | A novelty; enable on demand or remove                   | As needed |
| `tushortz.pygame-snippets`                               | Only useful in Pygame projects, not general             | Remove |
| `zhucy.project-tree`                                     | One-off tool, not required                              | Remove |
| `ms-mssql.data-workspace-vscode` / `sql-bindings-vscode` | Azure Data Studio experimental features, removable when not needed | As needed |
| `mtxr.sqltools`                                          | Removable if only SQL Server is used                    | As needed |

Clearing out along these lines should cut **8–12 extensions**, bringing the total to **71–75** and further reducing startup cost and memory use.

## Conclusion

What is worth reading in this inventory is not the number 82 but the note after each category — only three kinds really need a decision: the ones whose functionality is already covered (GitLens replacing githistory, Todo Tree replacing todo-highlight), the ones carrying both an old and a new identifier (`ms-azuretools.vscode-containers` is the deprecated name), and the one-off ones (`zhucy.project-tree` and other directory diagram generators).

After the cleanup one problem remains: these extensions are spread across languages, and opening a Python and a Java project at the same time activates all of them. VS Code's Profiles feature[^5] exists for exactly this — build a few extension sets per project type, and switching profile loads only the matching set.

## References

- [VS Code Profiles: the current configuration](vscode-profiles.md): configuration split by purpose
- [Front Matter CMS: managing a Hugo blog inside VS Code](front-matter-cms.md): the one extension you need for writing blog posts
- [Choosing a programming font: from monospace to Maple Mono](../devtool/programming-font-choosing.md): editor fonts

[^1]: [VS Code Extension Marketplace](https://marketplace.visualstudio.com/vscode)

[^2]: [Vue Volar documentation](https://github.com/vuejs/language-tools)

[^3]: [GitLens documentation](https://gitlens.amod.io/)

[^4]: [EditorConfig](https://editorconfig.org/)

[^5]: [VS Code Profiles documentation](https://code.visualstudio.com/docs/editor/profiles)
