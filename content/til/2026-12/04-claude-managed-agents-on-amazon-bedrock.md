---
title: Claude Managed Agents on Amazon Bedrock
url: til/claude-managed-agents-on-amazon-bedrock
tags:
  - bookmark
status: published
date: 2026-12-04T00:00:00.000Z
noindex: true
qblog_id: 0f3dc512-476a-4a6e-8020-b754f2511499
---

If you on AWS infrastructure and prefer to use a managed service for AI agents then you can consider using [Claude Managed Agents](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents) in AWS bedrock.

```ts
import { AnthropicBedrockMantle } from "@anthropic-ai/bedrock-sdk";

const client = new AnthropicBedrockMantle({
  awsRegion: "us-east-1"
});

const message = await client.messages.create({
  model: "anthropic.claude-opus-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello World" }]
});

const textBlock = message.content.find((block) => block.type === "text");
if (textBlock) {
  console.log(textBlock.text);
}
```
It has support for all the recent models as well

![2026-12-04-at-23.49.392x.png](https://cdn.qblog.nesin.io/f_auto,q_auto/qblog/AIEngineerGuide/2026-12/dz4rhxkvauqr2mncfjce)
