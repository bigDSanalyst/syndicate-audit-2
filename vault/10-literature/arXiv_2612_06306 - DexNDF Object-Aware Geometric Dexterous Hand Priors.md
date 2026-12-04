---
aliases: ["DexNDF: Object-Aware Geometric Dexterous Hand Priors"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.06306"
url: "http://arxiv.org/abs/2612.06306v1"
published: "2026-12-03T18:59:04Z"
ingested: "2026-12-04T14:18:01Z"
authors:
  - "Zuhao Liu"
  - "Tolga Birdal"
---

# DexNDF: Object-Aware Geometric Dexterous Hand Priors

## Abstract

> Learning dexterous manipulation priors requires modeling object-dependent robot-hand
> configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment,
> object-aware geometric neural distance field. We represent revolute joints on a product of
> circles via our TorusHand. Through embodiment-specific embeddings, object-aware grasp pooling,
> and negative sampling, we learn a shared conditional field, which is formulated as an energy-
> based model, that connects distance-field gradients to the Riemannian score, yielding a score
> direction supervision alongside distance regression. Our novel stochastic tempered geodesic
> projection unifies denoising and sampling. To zero-shot generalize to unseen hands, we train
> only a lightweight adapter using kinematic correspondences, requiring no target-hand interaction
> data. Over six training embodiments and one unseen hand, we demonstrate improved denoising and
> manipulation performance across pose denoising, pose generation, dexterous grasping, RL-based
> imitation learning, and model predictive control.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

