---
aliases: ["Strongly Language-Centric Causal World Models"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.41447"
url: "http://arxiv.org/abs/2612.41447v1"
published: "2026-12-24T18:59:21Z"
ingested: "2026-12-25T13:01:43Z"
authors:
  - "Shengqu Cai"
  - "Jiuhai Chen"
  - "Zhiyang Xu"
  - "Hansheng Chen"
  - "Boyang Deng"
  - "Ceyuan Yang"
  - "Zhengzhong Liu"
  - "Lvmin Zhang"
  - "Maneesh Agrawala"
  - "Leonidas Guibas"
  - "Gordon Wetzstein"
---

# Strongly Language-Centric Causal World Models

## Abstract

> World models predict how a scene progresses given actions, instructions, or goals. Much of this
> progression can be effectively modeled in text, yet today's video world models mostly use
> language as a shallow prompt or a plan written once per clip. We define language centricity
> along two dimensions: language granularity, measured by text tokens per frame and text update
> frequency, and language integration, how closely the language model and video generator work
> together. Arguing that language is a more effective way than pixels for a world model to handle
> cause and effect, we push language centricity along both dimensions: every few frames, a
> language model generates the next dense state, a fine-grained description that tries to capture
> as much as possible, and a flow-matching video generator acts only as a renderer for whatever
> the text leaves out. The two share attention over the interleaved history and are trained
> jointly, narrowing the information gap between text and video. We evaluate on the two central
> challenges of world models, rollout stability (drifting) and memory, and find that this strongly
> language-centric design greatly improves both.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

