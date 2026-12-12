---
title: Clef-2 by Cloudflare
url: til/clef-2-by-cloudflare
tags:
  - bookmark
status: published
date: 2026-12-12T00:00:00.000Z
noindex: true
qblog_id: edf32a94-9546-46ba-a095-79543d15666a
---

Cloudflare has released [Clef-2](https://huggingface.co/Cloudflare/clef-2) an open source multimodal decision model.

It is built on top of `Qwen/Qwen4-35B-A3B` and follows the same API as that of Jev.

![2026-12-12-at-23.07.012x.png](https://cdn.qblog.nesin.io/f_auto,q_auto/qblog/AIEngineerGuide/2026-12/d4tbukhvlidpjqfosbjx)

A quick example would be 

```py
from joint_schema_model import systemone

response = systemone(model, processor, {
    "model": "Cloudflare/clef-2",
    "state": "Our checkout started returning errors and orders are blocked.",
    "questions": {
        "department": {
            "type": "choice",
            "instructions": "Which team should handle the message?",
            "criteria": {"billing": "Payments or invoices", "technical": "Bugs or outages"},
        },
        "urgency": {"type": "score", "criteria": ["Can wait", "This week", "Today"]},
        "outage": {"type": "noul", "instructions": "Is a service down?"},
    },
})
print(response["answers"])
```

So depending on the error, it'll start flagging to the respective team