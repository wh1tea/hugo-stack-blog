---
title: Choosing an Open-Source Licence on GitHub
slug: github-license
date: 2025-12-07
description: Keeping commercial use out of a personal project — CC, GPL and MIT licences compared, with a quick LICENSE template.
tags:
  - github
  - open-source
categories:
  - git
---

The most common wish when adding a licence to a personal practice project is "nobody else gets to use this commercially". The licences usually seen on GitHub split into two camps on the question: the NC family forbids commercial use outright, the GPL family permits it but is contagious enough that companies steer clear, and MIT / Apache put no obstacle in the way at all. Which to pick depends on whether you want a legal prohibition or a practical deterrent.

## Licence comparison

| Licence | Commercial use | Modification | Distribution requirement | Notes |
| ---------------- | ----------- | -------- | ---------------- | ------------------------------------ |
| CC-BY-NC-4.0 | Forbidden | Allowed | Keep the copyright notice | The clearest ban on commercial use; even AI training crawls filter it out |
| GPL v3 | Allowed but very hard | Allowed | Must open-source | Strongly contagious; commercial use requires open-sourcing all derived code |
| AGPL v3 | Same as GPL, harsher | Allowed | Even network services must open-source | Even SaaS use requires open-sourcing |
| CC-BY-NC-SA-4.0 | Forbidden | Allowed | Must use the same licence | Anyone modifying it is still restricted to non-commercial use |
| MIT / Apache 2.0 | Fully allowed | Allowed | Keep the copyright notice | The most permissive; cannot prevent commercial use |

## Recommendations for a personal project

**Want a plain ban on commercial use** → pick `CC-BY-NC-4.0`: the NC label is recognised worldwide, its legal meaning is clear, and almost no company will touch it.

**Want to keep the option of going legitimate later** → pick `GPL v3`: large companies see GPL and give up on commercial use (all the code would have to be open-sourced), so the practical effect is close to a ban; the copyright stays with you, and you can move to a more permissive licence whenever you like.

## A LICENSE template

The simplest route with CC-BY-NC-4.0: create a `LICENSE` file in the project root and paste in the following:

```text
Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)
https://creativecommons.org/licenses/by-nc/4.0/

This work is licensed under a Creative Commons Attribution-NonCommercial
4.0 International License.

You are free to share and adapt the material for non-commercial purposes only.
```

With GPL v3, either select the GPL v3 template when creating the repository on GitHub, or copy the [official full text](https://www.gnu.org/licenses/gpl-3.0.html).

## Conclusion

If you do not want your work taken for free, use `CC-BY-NC-4.0`: the NC label is the only option that directly forbids commercial use in law. If you want the project to stay able to go properly open source, use `GPL v3` — it does not forbid commercial use, but it forces derived code to be open-sourced, which in practice is close to a deterrent. The difference between the two is not whether they can prevent it, but whether they defend the law or the intent. Adding a LICENSE file costs almost nothing; picking the wrong one is expensive to undo.[^1]

## References

- [Building a Blog with GitHub Pages: A Minimal Starting Workflow](../hugo/setting-up-github-io-blog.md): starting from zero with a public repository
- [Git Cheat Sheet: Common Commands by Task](git-cheat-sheet/index.md): everyday repository commands at a glance

[^1]: [Licensing a repository](https://docs.github.com/zh/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
