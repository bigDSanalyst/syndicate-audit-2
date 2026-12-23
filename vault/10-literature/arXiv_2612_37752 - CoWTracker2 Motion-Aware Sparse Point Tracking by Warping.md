---
aliases: ["CoWTracker2: Motion-Aware Sparse Point Tracking by Warping"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.37752"
url: "http://arxiv.org/abs/2612.37752v1"
published: "2026-12-22T18:59:56Z"
ingested: "2026-12-23T13:04:34Z"
authors:
  - "Zihang Lai"
  - "Tom Monnier"
  - "Andrea Vedaldi"
---

# CoWTracker2: Motion-Aware Sparse Point Tracking by Warping

## Abstract

> Feature warping has emerged as an excellent alternative to correlation volumes for dense point
> tracking. Yet many applications need tracks for only a few points, which sparse trackers provide
> more efficiently, flexibly and precisely. We thus introduce CoWTracker2, which ports warping to
> sparse tracking. The key is to restore the local context that sparse tracking loses by co-
> tracking support points around the queries. We use the fact that warping preserves raw image
> features to predict whether each point moves in the world with a single additional linear layer.
> Fine-tuned only on synthetic data, CoWTracker2 outperforms the state of the art on TAP-Vid and
> RoboTAP, including dense trackers that process the whole image, improving over the strongest
> prior tracker by 2.0 AJ on average and 4.5 AJ on DAVIS. The gains carry over to downstream
> tasks: lifted to 3D with a reconstruction network, its tracks achieve state-of-the-art results
> on TAPVid-3D, and, used for bundle adjustment, its tracks and motion states raise the average
> AUC@3 on five dynamic benchmarks from 77.2 for MegaSaM to 86.8.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

