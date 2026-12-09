---
aliases: ["Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.13678"
url: "http://arxiv.org/abs/2612.13678v1"
published: "2026-12-08T18:55:21Z"
ingested: "2026-12-09T19:56:42Z"
authors:
  - "Niladri Shekhar Dutt"
  - "Hyeonho Jeong"
  - "Niloy J. Mitra"
  - "Jakub Fiser"
---

# Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation

## Abstract

> Precise spatiotemporal control is essential for creative video generation, yet text and image
> prompts leave layout, motion, and timing largely underspecified. Denser controls such as point
> tracks or 3D proxies over time are hard to author and edit predictably when several objects move
> together. We argue that a control representation should (i) encode multiple factors (such as
> identity, location, motion, timing, stacking order, and camera movement) in a unified control
> space that can be used to supervise a video generator, and (ii) be easy for users and LLM agents
> to author and revise predictably. We introduce Program2Video, which controls video with compact
> visual programs written in our domain-specific language (DSL), from which a compiler computes
> the motion. The compiled program is rasterized into a control video that can be previewed and
> edited before a video model is invoked. Heterogeneous controls compile into one shared
> vocabulary and can be combined, and users edit the programs directly, either as text or through
> an interactive control UI. For training, we extract keyframes from augmented professional
> motion-graphics templates, whose deterministic execution gives the exact geometry and timing of
> every entity, and fine-tune a pretrained video diffusion transformer with low-rank adapters.
> Trained solely on motion graphics, the model follows these programs more closely than existing
> controls, including on realistic videos and editing. On realistic and motion-graphics benchmarks
> with exact spatiotemporal references, Program2Video achieves better geometric and temporal
> accuracy than multiple baselines and commonly used input representations, which a user study and
> a VLM judge additionally confirm. On Physics-IQ Verified, it lifts the base model Wan 2.2 by +12
> pts. Code and benchmarks will be released upon acceptance. Project webpage at
> https://program2video.github.io/

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

