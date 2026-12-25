---
aliases: ["Motion World Models for Robot Control"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.41448"
url: "http://arxiv.org/abs/2612.41448v1"
published: "2026-12-24T18:59:23Z"
ingested: "2026-12-25T13:01:43Z"
authors:
  - "Xiang Li"
  - "Yichi Zhang"
  - "Kanchana Ranasinghe"
  - "Ryan Burgert"
  - "Michael S. Ryoo"
---

# Motion World Models for Robot Control

## Abstract

> We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that
> jointly predicts future RGB frames, dense pixel motion, and relative depth with RGB-only visual
> conditioning. MWMs adapt a pretrained image-text-to-video diffusion model into a Motion Dreamer.
> Given the current RGB observation and a language instruction, the Motion Dreamer predicts a
> video using view tiling to combine camera views and all three modalities in each frame. The
> predicted motion and geometry make future scene changes explicit, providing richer cues for
> robot control than RGB alone. Then a transformer Action Expert maps the Motion Dreamer's
> internal features to robot action chunks in one forward pass. Our joint training design makes
> effective use of the pretrained diffusion model, enabling adaptation with limited data and
> modest fine-tuning. Joint motion and depth prediction also improves the quality of predicted RGB
> frames. Across multiple robot learning benchmarks, MWMs achieve higher task success rates than
> strong baselines, including RGB-only world models. We release the code and models at
> https://lostxine.github.io/MWMs/.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

