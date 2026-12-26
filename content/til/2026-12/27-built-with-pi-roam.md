---
title: Built with Pi Roam
url: til/built-with-pi-roam
tags:
  - bookmark
status: published
date: 2026-12-27T00:00:00.000Z
qblog_id: 9a6eb57d-6b61-4ccf-9f25-c42341954578
---

Mario has released [Built with Pi Roam](https://radius.earendil.com/artifact/01makybv7aff2rv55mqxpqecmm) which keeps updated every 1 hour.

Yes, it uses pi roam under the hood obviously.

It is a good inspiration to learn how people are building with Pi Rome.

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">built a shitty live dashboard that shows me what people around the web built with and say about pi roam.

https://t.co/i1Gqt0guLg

naturally, it's just a pi roam session that uses the discord plugin, an x api key, and scrapers for HN/Reddit. the agent set up 2 automations.

one triggers it every hour, deterministically pulls in new data, has clef categorize it, has a one-off subagent translate to english, and finally merges the data and publishes an update. all in codemode.

the other triggers it once a day at 9am to post a summary of what happened since the last update the day before to our discord.

at the end of each scheduled run, it uses its handoff tool, to reset its context with a single message that keeps just the instructions and scripts in context. that means its super low cost, as the context is basically only a few thousand tokens each turn. and most token hungry stuff is done by scripts, and doesn't go through context. costs about 7-8 cents per scheduled run on opus 5.5. could switch to a cheaper model, but meh,

it took 10 minutes to set up and works with zero maintenance. if a scraper fucks up, it can self-heal it on the spot without me needing to know. if shit really hits the fan, it can tag me on discord.

and if i want more sources, stats, analysis, etc. i just prompt that into existance right in that session.

think outside the coding agent box, even if it looks like a shitty coding agent box.</p>&mdash; Mario Zechner (@badlogicgames) <a href="https://x.com/badlogicgames/status/2136911579555807479?ref_src=twsrc%5Etfw">December 26, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>
