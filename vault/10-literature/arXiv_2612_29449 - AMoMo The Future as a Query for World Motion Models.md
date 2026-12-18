---
aliases: ["AMoMo: The Future as a Query for World Motion Models"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.29449"
url: "http://arxiv.org/abs/2612.29449v1"
published: "2026-12-17T18:59:59Z"
ingested: "2026-12-18T11:57:47Z"
authors:
  - "Xiaoqian Liang"
  - "Hongyuan Chen"
  - "Yongshan Zhu"
  - "Binbin Huang"
  - "Anpei Chen"
---

# AMoMo: The Future as a Query for World Motion Models

## Abstract

> We introduce AMoMo, a world motion model that uses the future as a query to predict contact and
> the subsequent metric 3D motion from a single RGB image and a language instruction. In one
> forward pass of a pretrained video diffusion transformer, we aggregate the attention from future
> tokens to the observed tokens on the image grid and fuse it with instruction-conditioned
> features from observed frame, without generating any future image. A decoder combines this
> readout with the observed depth to predict a heatmap and a depth map for each waypoint, and
> camera geometry lifts them into 3D. We train the decoder jointly with LoRA adapters in the video
> DiT, using trajectory supervision only. Across seven test sets, AMoMo lowers the average
> displacement error to 13.8 cm from 24.7 cm for the strongest baseline, and runs in 0.35 s per
> prediction. The code and data are available at https://yubel426.github.io/AMoMo

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

