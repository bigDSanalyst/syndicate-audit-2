---
aliases: ["GeoCompass: A Camera-Aware Geometric VLM for Spatial Perception and Reasoning"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.13697"
url: "http://arxiv.org/abs/2612.13697v1"
published: "2026-12-08T18:59:35Z"
ingested: "2026-12-09T19:56:42Z"
authors:
  - "Yunshan Li"
  - "Runyi Yang"
  - "Qiaoyu Zhu"
  - "Zihao Yan"
  - "Zhongang Qi"
  - "Kanzhi Wu"
---

# GeoCompass: A Camera-Aware Geometric VLM for Spatial Perception and Reasoning

## Abstract

> An image records a projection of a three-dimensional scene, so the apparent positions and sizes
> of objects depend jointly on scene structure and camera configuration. Viewing geometry
> therefore provides a common reference for reconstructing the scene and reasoning about its
> spatial relationships. We introduce GeoCompass, a camera-aware geometric vision-language model
> that makes this connection explicit by treating camera geometry as both an input modality and a
> prediction target. A dedicated camera encoder integrates supplied camera parameters into the
> multimodal representation, where camera tokens interact with geometric and semantic features
> through shared attention. Joint geometric and language learning couples camera estimation with
> depth and three-dimensional scene structure, retaining geometric supervision as the model learns
> to answer spatial questions. The same camera interface supports RGB-only inference through
> learned queries, allowing scene reconstruction and spatial reasoning directly from images.
> Experiments demonstrate improved geometric perception and spatial reasoning, with all public
> benchmark results obtained from RGB input alone. GeoCompass achieves the highest RE-VSI average
> among the evaluated models below 7B and the highest MindCube score among the compared methods.
> Our code, checkpoints, and data will be publicly available soon.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

