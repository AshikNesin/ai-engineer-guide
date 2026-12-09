---
title: Render Claude Code-Style Terminal UIs in React
url: til/claude-code-style-terminal-ui-in-react
tags:
  - bookmark
status: published
date: 2026-12-09T00:00:00.000Z
noindex: true
qblog_id: 582a83e8-ca9d-48ee-9fd1-72f0040e1a02
---

[brainless](https://brainless.swerdlow.dev/) is a shadcn registry that helps you to render terminal UI similar to Claude Code, Codex or Grok as React components.

![brainless rendering a Claude Code session](https://cdn.qblog.nesin.io/f_auto,q_auto/qblog/AIEngineerGuide/2026-12/lorffdmw7bkp3zdeqtep)

## How to get started?

```shell
npx shadcn@latest registry add @brainless=https://brainless.swerdlow.dev/r/{name}.json
npx shadcn@latest add @brainless/claude-session
```

Swap `claude-session` for `codex-session` or `grok-session` for the other agents.
