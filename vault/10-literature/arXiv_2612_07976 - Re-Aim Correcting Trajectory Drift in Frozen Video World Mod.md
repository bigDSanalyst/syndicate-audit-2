---
aliases: ["Re-Aim: Correcting Trajectory Drift in Frozen Video World Models"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.07976"
url: "http://arxiv.org/abs/2612.07976v1"
published: "2026-12-04T18:59:07Z"
ingested: "2026-12-07T18:25:05Z"
authors:
  - "Alican Karaomer"
  - "Yordanka Velikova"
  - "Liming Kuang"
  - "Luca Collorone"
  - "Sarah Parisot"
  - "Mert Kiray"
  - "Weihang Li"
  - "HyunJun Jung"
  - "Benjamin Busam"
---

# Re-Aim: Correcting Trajectory Drift in Frozen Video World Models

## Abstract

> Camera-controlled video world models enable long-horizon scene exploration, yet their realized
> camera trajectories can drift substantially from the commanded ones. Standard trajectory
> alignment can obscure this drift, masking 75 to 95 percent of the position error across six
> released models. We introduce Re-Aim, a training-free, plug-and-play closed-loop controller that
> corrects camera drift in frozen world models. After each generated chunk, Re-Aim estimates the
> realized camera pose from generated frames and re-aims subsequent commands towards the planned
> trajectory. An online motion-response gain further compensates for generators that move farther
> than commanded. Evaluated with an independent pose estimator and recorded reference views, Re-
> Aim reduces position error across all eight tested models, by factors of 3 to 18 on five of
> them, while generally improving viewpoint agreement. These results establish closed-loop camera
> feedback as an effective and broadly applicable approach to improving controllability in video
> world models.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

