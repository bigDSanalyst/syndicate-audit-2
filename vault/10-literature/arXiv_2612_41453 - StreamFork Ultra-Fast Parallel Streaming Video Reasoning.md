---
aliases: ["StreamFork: Ultra-Fast Parallel Streaming Video Reasoning"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.41453"
url: "http://arxiv.org/abs/2612.41453v1"
published: "2026-12-24T18:59:52Z"
ingested: "2026-12-25T13:01:43Z"
authors:
  - "You Qin"
  - "Bobo Li"
  - "Roger Zimmermann"
  - "Hao Fei"
---

# StreamFork: Ultra-Fast Parallel Streaming Video Reasoning

## Abstract

> Streaming video assistants decide at every update whether to stay silent, record or reply, but
> replies are rare, so their cost is dominated by waiting. Common proactive designs call the
> answer generator for each waiting decision, and separate monitors for concurrent requests re-
> encode the same frames. We present StreamFork, a dual-system framework for parallel streaming
> video reasoning. A lightweight monitor scores each decision without decoding and calls a frozen
> responder only when needed. Each update is encoded once into a bounded cache shared by all
> requests, and AV-Fork Attention gives each request a private branch that matches a separate pass
> in exact arithmetic. A cumulative-sum rule and episode tuning time the first alert. With a
> visual 4B monitor, StreamFork improved all four proactive benchmarks with 41.4% to 99.4% fewer
> calls to OneStreamer-4B and raised OmniMMI-PA first-alert accuracy from 50.5% to 64.0%. It cut
> service time per update by 3.53$\times$ on ProactiveVideoQA, and shared encoding made monitoring
> 8.36$\times$ faster with 16 concurrent requests.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

