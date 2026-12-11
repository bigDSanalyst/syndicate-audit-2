---
aliases: ["Code as Pixels: Language Model Programs for Better Image Diffusion"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.17346"
url: "http://arxiv.org/abs/2612.17346v1"
published: "2026-12-10T18:59:58Z"
ingested: "2026-12-11T22:50:33Z"
authors:
  - "Hongyang Du"
  - "Yunfei Xie"
  - "Cheng Wan"
  - "Xiaoyan Cong"
  - "Shihang Gui"
  - "Shitian Zhao"
  - "Vitor Guizilini"
  - "Chen Wei"
  - "Junjie Ye"
  - "Yue Wang"
---

# Code as Pixels: Language Model Programs for Better Image Diffusion

## Abstract

> Traditional computer graphics separates building a scene's layout and geometry from rendering it
> into pixels. By contrast, diffusion and flow-matching models dominate image generation and
> editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify
> exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via
> inversion, velocity editing, or attention manipulation, yet entangled latent representations
> remain hard to control. We argue that precise control belongs instead in explicit pixel space,
> and introduce Code as Pixels, a training-free framework that guides image diffusion with
> language model programs. At an intermediate step, we decode the one-step clean latent estimate
> for a coding agent to inspect and edit pixels, then re-encode and denoise only the modified
> region. In single-round text-to-image generation, Code as Pixels sets open-source state of the
> art on six of seven benchmarks, surpassing Qwen-Image and Nano-Banana-Pro overall. Within three
> refinement rounds, it enables frozen text-to-image models to perform single-turn and drift-free
> multi-turn editing without fine-tuning, surpassing Nano-Banana-2 and GPT-Image-2. Scaling test-
> time compute further lifts frozen MiniMax-H3-Image past proprietary Nano-Banana-3. Code as
> Pixels thus pairs deterministic code for precise control with diffusion for realistic generation
> and editing.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

