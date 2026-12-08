---
aliases: ["Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.11706"
url: "http://arxiv.org/abs/2612.11706v1"
published: "2026-12-07T18:58:55Z"
ingested: "2026-12-08T17:38:29Z"
authors:
  - "Zixiang Zhao"
  - "Yanfei Gong"
  - "Hyojun Go"
  - "Ping Liu"
  - "Konrad Schindler"
---

# Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation

## Abstract

> Generating visually appealing videos with plausible physical dynamics requires aligning distinct
> objectives under a limited inference budget. For conventional Best-of-N selection, one must
> fully generate every candidate, while reward guidance on decoded videos incurs repeated
> reconstruction and differentiation costs. We propose PALA (Physics-first, Aesthetics-Later
> Alignment), a framework that reallocates inference compute across denoising stages to
> efficiently align physical plausibility and visual quality. Motivated by the observation that,
> during denoising, structure and motion emerge before detailed appearance, PALA separates
> physics-based selection from aesthetic refinement. Many independent trajectories are explored
> but ranked and pruned early with the help of a learned surrogate function for a physics reward,
> derived from a latent world model. Pruning avoids completing implausible candidates, thus
> enabling a larger initial candidate pool under the same inference budget. PALA then applies late
> denoising steps with aesthetic gradients only to the best candidate trajectory, limiting
> interference with structure and motion. Both stages adapt reward stitching to score noisy video
> latents directly and avoid intermediate video decoding, while keeping the generator parameters
> fixed. Experiments with Wan2.2 and Cosmos3-Nano demonstrate that PALA improves both physical
> plausibility and aesthetic quality, while at the same time reducing inference cost. Systematic
> analyses further support PALA's staged alignment strategy across denoising stages.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

