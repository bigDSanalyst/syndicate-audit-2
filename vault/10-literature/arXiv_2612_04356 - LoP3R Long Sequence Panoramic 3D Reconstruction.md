---
aliases: ["LoP3R: Long Sequence Panoramic 3D Reconstruction"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.04356"
url: "http://arxiv.org/abs/2612.04356v1"
published: "2026-12-02T18:59:43Z"
ingested: "2026-12-03T06:11:23Z"
authors:
  - "Mungyeom Kim"
  - "Jahyeok Koo"
  - "Jongmin Lee"
  - "Honggyu An"
  - "Minkyeong Jeon"
  - "Jaeyeong Kim"
  - "Wonjun Seong"
  - "Hyeongbok Kim"
  - "Seungryong Kim"
---

# LoP3R: Long Sequence Panoramic 3D Reconstruction

## Abstract

> Panoramic cameras capture the full $360^\circ$ surroundings in a single shot, allowing large
> environments to be scanned efficiently as long panoramic sequences. Existing methods reconstruct
> such sequences by projecting each panorama into perspective views and processing them in short
> chunks with feed-forward geometry transformers. However, they either ignore the fact that views
> from the same panorama share an optical center and have fixed relative rotations, or exploit it
> only before optimization, leaving the poses within each chunk unrefined. We propose LoP3R, which
> incorporates this panoramic structure into global optimization. Its panoramic pose graph
> represents each panorama as a single node from which the perspective view poses are derived
> through fixed rotations, so that the structure holds by construction, while the per-view motion
> estimates serve as edges that jointly refine camera motion. Experiments on multiple benchmarks
> show that LoP3R achieves state-of-the-art accuracy with high computational efficiency and
> consistent gains across reconstruction backbones.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

