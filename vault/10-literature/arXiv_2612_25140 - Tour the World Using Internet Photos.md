---
aliases: ["Tour the World Using Internet Photos"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.25140"
url: "http://arxiv.org/abs/2612.25140v1"
published: "2026-12-15T18:58:38Z"
ingested: "2026-12-16T16:40:39Z"
authors:
  - "Laith Tahboub"
  - "Vinayak Gupta"
  - "Hadi Alzayer"
  - "Jia-Bin Huang"
---

# Tour the World Using Internet Photos

## Abstract

> Rendering smooth flythroughs from a few Internet photos is hard: the photos cover the scene
> sparsely and vary in lighting, weather, and transient content. Reconstruction methods are
> faithful to the observed views but require dense view coverage, while generative models produce
> sharp frames but can hallucinate. We present WorldTour, a method that generates long, camera-
> controlled videos in the appearance of a chosen reference photo, without per-scene optimization.
> We fine-tune a pretrained video world model to condition on the reference photo, the supporting
> photos, and its own generated frames, using both point-cloud projections and a spatial memory.
> The model takes scene structure from all photos, appearance from the reference, and temporal
> continuity from the generated frames. To learn these roles, we train on multiview captures,
> editing the supporting photos to vary lighting, weather, season, and transient objects while
> keeping the reference and target video unchanged. On MegaScenes, WorldTour produces coherent
> flythroughs, including full 360-degree orbits. On both the NeRF-OSR and Wild DL3DV datasets,
> WorldTour achieves favorable results compared with state-of-the-art methods.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

