---
aliases: ["Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.13701"
url: "http://arxiv.org/abs/2612.13701v1"
published: "2026-12-08T18:59:59Z"
ingested: "2026-12-09T19:56:42Z"
authors:
  - "Byungjun Kim"
  - "Hyunsoo Cha"
  - "Shengze Wang"
  - "Alex Trevithick"
  - "Shalini De Mello"
  - "Hanbyul Joo"
---

# Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models

## Abstract

> When several people act in a shared virtual world, a change made by one must persist after it
> leaves view and appear to everyone who looks later. Video generators can synthesize realistic
> interactions, but maintaining the resulting object states across views and over time remains
> difficult. We introduce Twin-in-the-Loop, which couples a video generator with a shared digital
> twin: the generator produces interactions, and the twin stores the resulting object poses. Given
> renders of the twin and the participants' body motions, the generator jointly produces the two
> participants' egocentric views. Recovering shared object states from partial views requires
> linking the generated observations to the same object geometry. Our geometry interpreter
> predicts object IDs, NOCS maps, and depth to establish correspondences between generated pixels
> and the twin's known geometry. We combine these correspondences across views to recover object
> poses, which update the twin and condition later views through its renders. We construct two-
> person interaction data with synchronized egocentric videos and ground-truth object states for
> training and evaluation. Our experiments show that updating the twin from generated video makes
> later views more consistent with object changes made by another participant. Our demonstrations
> in rooms reconstructed from real captures show how video generation and persistent shared state
> can support worlds that evolve through participants' interactions.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

