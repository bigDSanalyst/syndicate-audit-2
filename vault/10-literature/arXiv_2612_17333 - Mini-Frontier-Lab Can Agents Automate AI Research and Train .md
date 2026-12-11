---
aliases: ["Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.17333"
url: "http://arxiv.org/abs/2612.17333v1"
published: "2026-12-10T18:59:30Z"
ingested: "2026-12-11T22:50:33Z"
authors:
  - "Jiacheng Zhu"
  - "Yuxiang Wei"
  - "Fred Zhang"
  - "Kilian Lieret"
  - "John Yang"
  - "Yichuan Wang"
  - "Zhifei Li"
  - "Andy Su"
  - "Dinghuai Zhang"
  - "Pengcheng Yin"
  - "Yi Zhang"
  - "Yining Yang"
  - "Chao Zhou"
  - "Chen Liang"
  - "JX Lin"
  - "Joseph E. Gonzalez"
  - "Matei Zaharia"
  - "Tri Dao"
  - "Naila Murray"
  - "Luke Zettlemoyer"
  - "Tianhe Yu"
  - "Zhiqing Sun"
  - "Madian Khabsa"
  - "Siqi Zuo"
  - "Rui Hou"
---

# Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?

## Abstract

> AI systems are becoming increasingly capable of building their successors, turning recursive
> self-improvement (RSI) from an idea into a measurable capability. However, most existing
> benchmarks on RSI cover only limited settings with a focus on small models and limited GPU
> access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of
> frontier models. Our benchmark consists of 29 long-horizon, open-ended research tasks on large-
> scale architectures, realistic LLM training stacks and an 8-GPU node. Key to the realism and
> difficulty of the benchmark is \emph{chain-of-environments}, where an agent carries its
> deliverable from one task into the next, an evaluation setup that mirrors the full R\&D cycle of
> frontier models. For instance, in the ``full-loop'' setting, we take 5 of the 29 tasks, on pre-
> training, mid-training, SFT, RL and RLHF, and evaluate an agent in building an LLM from scratch.
> We complement each open-ended task with a frontier bar: a level of performance, set by human
> experts, that an agent must reach to solve the task. We find our benchmark extremely difficult
> for current models: across 8 frontier models, the best can reach the bar at a rate of 3.4\%
> (pass@1). Overall, our benchmark suggests a meaningful gap between current AI capabilities and
> full RSI.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

