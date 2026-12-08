---
title: Calling Upsy.ai tools via its API
url: til/upsy-ai-api
tags:
  - bookmark
status: published
date: 2026-12-08T00:00:00.000Z
noindex: true
qblog_id: 0047229c-8b21-4c7f-b48b-c4b631f77ec1
---

[Upsy.ai](https://upsy.ai) now supports official API access using which we can directly use the upsy tools in any of the harness without having to go via the MCP connection route.

## How to get started?
Get your API key from **Settings › API keys** and the key will start with `upsy_sk_`

Then you need to install the sdk

```shell
npm install @upstash/upsy
```

And you can now use it in the website like this
```ts
import { Upsy } from "@upstash/upsy";

const upsy = new Upsy({ apiKey: process.env.UPSY_API_KEY });

// What this key may use
const tools = await upsy.listTools();
console.log(tools.map((t) => t.name));

// Run one; JSON comes back parsed
const threads = await upsy.call("search_threads", { query: "invoice newer_than:7d" });
```

## Reference
- https://upsy.ai/guides/upsy-api