---
aliases: ["Praxis-1: From Video Pretraining to Robot Control"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.04352"
url: "http://arxiv.org/abs/2612.04352v1"
published: "2026-12-02T18:59:18Z"
ingested: "2026-12-03T06:11:23Z"
authors:
  - "Aarush Gupta"
  - "Anastasis Germanidis"
  - "Andy Chen"
  - "Anton Pankratov"
  - "Áron Filkey"
  - "Baptiste Bellot-Gurlet"
  - "Cindy Wang"
  - "Cole Garry"
  - "Daniel Mendelevitch"
  - "Ethan Rosenthal"
  - "Georgy Savva"
  - "Hui Zhang"
  - "Jill Couser"
  - "Jimei Yang"
  - "Kyra Mozley"
  - "Lucas Kabela"
  - "Omar El Khalifi"
  - "Oscar Fossey"
  - "Pablo Pernías"
  - "Pedro Gengo"
  - "Piero Esposito"
  - "Rik Heijdens"
  - "Tarek Ayed"
  - "Thomas Rossi"
  - "Wei Zhang"
  - "Yassine Tahi"
  - "Ziyi Tang"
---

# Praxis-1: From Video Pretraining to Robot Control

## Abstract

> Praxis-1 is a visuomotor policy built on a 27B-parameter mixture-of-experts video foundation
> model. A small action expert reads the video backbone while both denoise the next chunk of video
> and actions, so the actions are conditioned on the future the model imagines. To locate the
> remaining error, we compare actions read off the true future with actions read off the imagined
> one on held-out DROID windows. The error is about five times larger with the imagined future, so
> most of it comes from predicting the future, not from turning it into actions, which points to
> better video prediction as the source of the next gains. Fine-tunes from later checkpoints of
> one mid-training run tend to score higher in closed-loop simulation, on a robot seen in mid-
> training and on one never seen. For the DROID and YAM checkpoints, two joint denoising steps are
> enough for real-time control on a single GPU. Fine-tuned on DROID, Praxis-1 is the top world
> action model and the top open-source robot foundation model on NVIDIA's RoboLab-120 leaderboard
> at the time we published the weights, and it adapts to new robots with a short fine-tune. We
> release four checkpoints and the code to run, serve, simulate and fine-tune them under the
> Apache 2.0 license.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

