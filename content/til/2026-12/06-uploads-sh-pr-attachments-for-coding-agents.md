---
title: uploads.sh - PR attachments for coding agents
url: til/uploads-sh-pr-attachments-for-coding-agents
tags:
  - bookmark
status: published
date: 2026-12-06T00:00:00.000Z
noindex: true
qblog_id: 03e95a30-fcf7-4a15-89a1-1c45f17a93d5
---

Coding agents like Claude Code, Codex, Pi might not have access to add screenshots, attachments in the pull requests.

But they look much better when you add them like before and after comparision

![2026-12-06-at-20.50.412x.png](https://cdn.qblog.nesin.io/f_auto,q_auto/qblog/AIEngineerGuide/2026-12/fawahxubserztrkoqpci)

That's what [uploads.sh](https://uploads.sh/) tries to solve.

![2026-12-06-at-20.13.182x.png](https://cdn.qblog.nesin.io/f_auto,q_auto/qblog/AIEngineerGuide/2026-12/mnhzxejjrsf3hwb1zsqz)

You can use it as a MCP or CLI to upload files.

## How to get started?

```markdown
Help me set up uploads (uploads.sh) and attach my first screenshot to a GitHub pull request.

uploads.sh is the missing upload tool for coding agents: it hosts screenshots, screen recordings, and other artifacts (test reports, logs, JSON, PDFs, zips) at stable URLs and keeps them in a single managed attachments comment on the PR or issue. It's open source, and free to start in the cloud.

Setup:
1. Add the hosted MCP server at https://agents.uploads.sh/mcp. Claude Code: claude mcp add --transport http uploads https://agents.uploads.sh/mcp. Codex: codex mcp add uploads --url https://agents.uploads.sh/mcp. In any other client, tell me where to add a remote MCP server URL.
2. Sign in: the server opens a browser sign-in on first use. Wait for me to approve it. If the uploads tools don't show up afterwards, ask me to restart the session.
3. Optional, when you run on my machine: install the CLI with npm install -g @buildinternet/uploads, then uploads login and uploads install. It adds page capture (uploads screenshot <url>) and a reminder before you open a PR.

Then get the staged loop working end to end:
- While you're still working, before there's a PR, capture a screenshot at each visual milestone. Call sign_upload_url with the file name, repo, branch, and state (before or after), then run the curl line it returns. No shell? Call put with the file instead.
- With the CLI, uploads put <file> --state after does the same from a checkout, and uploads screenshot <url> --redact '<css selector>' blacks out a secret before the capture is hosted.
- Check what's queued anytime with list_staged_media.
- Open the PR (gh pr create or the GitHub UI). With the GitHub App installed, the staged files promote automatically and the single attachments comment appears. Without it, call promote with the branch and the PR number.
- Already have an open PR or issue? Pass pr or issue instead of branch.
- Tag uploads with metadata (e.g. path: /settings) so we can find them again later with find_files.

Last: tell me to install the GitHub App at https://github.com/apps/uploads-sh — you can't, it needs my browser and repo-owner permission. With it, comments post as the `uploads-sh` bot and staged screenshots promote themselves when the PR opens.

Finally, update AGENTS.md (or CLAUDE.md) so that whenever UI changes, screenshots get captured at each milestone as you work going forward.

Docs: https://uploads.sh/docs
Agent guide: https://uploads.sh/github-screenshots
Source (and where to look if something breaks): https://github.com/buildinternet/uploads
```
