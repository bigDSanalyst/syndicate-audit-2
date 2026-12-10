---
aliases: ["DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.15485"
url: "http://arxiv.org/abs/2612.15485v1"
published: "2026-12-09T18:58:13Z"
ingested: "2026-12-10T21:56:36Z"
authors:
  - "Yeji Choi"
  - "Paul Hyunbin Cho"
  - "Claire Kim"
  - "Jaewon Min"
  - "Jin Hyeon Kim"
  - "Jihye Park"
  - "Hyunhee Park"
  - "Park Min Kyu"
  - "Hyungju Chun"
  - "Jeany Son"
  - "Seungryong Kim"
---

# DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion

## Abstract

> Distractor-free 3D reconstruction aims to recover static scenes from casually captured images,
> where transient objects, or distractors, cause occlusions. Existing approaches filter out
> distractors, either as outliers during per-scene optimization, which requires dense captures, or
> as low-confidence regions in feed-forward 3D foundation models. Such filtering, however, only
> removes distractors without recovering the static content they occlude, leaving holes in the
> reconstruction. We present DiFF3R, a feed-forward framework that approaches distractor-free
> reconstruction as a completion task, performed directly in the representation space of a 3D
> foundation model. Our key insight is that this space inherently supports both identifying the
> distractor-corrupted tokens and retrieving the occluded content from other views. DiFF3R learns
> a flow-matching model that transports the features of each view toward their distractor-free
> counterparts, requiring no distractor masks at inference. A novel-view synthesis branch and
> distractor-aware supervised contrastive loss aid cross-view completion, while token-wise
> adaptive inference enables efficient sampling. We also construct Distract3D, a paired clean-
> distractor dataset where inserted objects act as transient distractors or as static objects,
> forcing the model to distinguish them by cross-view consistency. Experiments on real-world
> distractor benchmarks demonstrate the effectiveness of DiFF3R.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

