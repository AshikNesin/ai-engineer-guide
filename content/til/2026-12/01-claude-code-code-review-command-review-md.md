---
title: Claude Code's /code-review now reads your REVIEW.md
url: til/claude-code-code-review-command-review-md
tags:
  - bookmark
status: published
date: 2026-12-01T00:00:00.000Z
noindex: true
qblog_id: 9eb30969-1144-4484-89b1-07d7a353b955
---

Claude Code has [/code-review](https://code.claude.com/docs/en/code-review-local) which lets you review the code that you have in your branch or on a PR.

It now let's you write instruction in a dedicated file called `REVIEW.md` similar to `AGENTS.md` but specifically for code review.

You need to place it at the root of your director. And when you run the /code-review command it'll always read from origin/HEAD (your **default branch**) not the current branch.

https://code.claude.com/docs/en/changelog#2-1-333