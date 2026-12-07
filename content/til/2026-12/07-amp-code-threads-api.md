---
title: Trigger Amp Code Threads from Anywhere
url: til/amp-code-threads-api
tags:
  - bookmark
status: published
date: 2026-12-07T00:00:00.000Z
qblog_id: b4169f53-f9d5-45a6-8032-e2dd16becc71
---

You can now access [Amp Code](https://ampcode.com) threads via an API.

This opens up lot of automations like investigating error alerts, auto fixing the CI issues or any other workflows that you need to do everyday.

## How to get started?
Just get the API key from [Settings → Access Tokens](https://ampcode.com/settings/access-tokens) with the following roles

```
amp.api:threads:write
amp.api:threads.meta:read
amp.api:threads.contents:read
```

You can perform all the core operations like creating a thread, retrieving it, adding follow up, etc

![2026-12-07-at-08.00.04.png](https://cdn.qblog.nesin.io/f_auto,q_auto/qblog/AIEngineerGuide/2026-12/esa3jlpmby496pegew8v)

### Example - Auto investigate production issues
Let's say you're getting a production issues on sentry. Instead of starting the research from scratch it can do the ground works for you.

```
curl https://ampcode.com/api/v2/threads \
  -H "Authorization: Bearer $AMP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "project": "my-workspace/my-project",
    "title": "Investigate: TypeError in checkout",
    "labels": ["sentry"],
    "message": "Investigate this production error and find the root cause: https://sentry.io/organizations/org/issues/123/. If it is a clear bug, fix it and open a PR."
  }'
```

### Core API Endpoints

```shell
curl https://ampcode.com/api/v2/threads \
  -H "Authorization: Bearer $AMP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "project": "my-workspace/my-project",
    "title": "Fix CI on main",
    "labels": ["ci-failure"],
    "message": "Fix this CI failure: https://github.com/org/repo/actions/runs/1"
  }'
```

### Reading a thread
```shell
curl "https://ampcode.com/api/v2/threads/$THREAD_ID/messages?limit=100" \
  -H "Authorization: Bearer $AMP_TOKEN"
```

### Follow up
```shell
curl https://ampcode.com/api/v2/threads/$THREAD_ID/messages \
  -H "Authorization: Bearer $AMP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message": "Add a regression test for this failure."}'
```

And you can find the other apis in the [docs](https://ampcode.com/api/external#threads-create)

## Reference
- https://ampcode.com/news/thread-creation-api