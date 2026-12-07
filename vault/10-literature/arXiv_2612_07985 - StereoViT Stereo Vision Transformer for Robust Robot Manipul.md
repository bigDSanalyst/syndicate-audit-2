---
aliases: ["StereoViT: Stereo Vision Transformer for Robust Robot Manipulation"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.07985"
url: "http://arxiv.org/abs/2612.07985v1"
published: "2026-12-04T18:59:58Z"
ingested: "2026-12-07T18:25:05Z"
authors:
  - "Dingxi Zhang"
  - "Alexey Gavryushin"
  - "Bernt Schiele"
  - "Marc Pollefeys"
  - "Haofei Xu"
---

# StereoViT: Stereo Vision Transformer for Robust Robot Manipulation

## Abstract

> Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has
> been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision,
> stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on
> cost volumes, feature warping, and iterative refinement, so their geometry emerges over many
> refinement steps, leaving intermediate features less suited for direct reuse. Inspired by recent
> evidence that these inductive biases are not strictly necessary for accuracy, we present
> StereoViT, a streamlined stereo vision transformer that provides both accurate disparity and
> transferable stereo features for robotic manipulation. StereoViT first uses a depth-pretrained
> ViT to encode each view, and then a transformer decoder to relate the stereo pair with
> attention, predicting disparity in a single feed-forward pass. With one checkpoint, StereoViT
> ranks first on KITTI 2012 and 2015 (all metrics), ETH3D (BP-0.5), Middlebury (BP-4), and Spring
> (all metrics) and is 1.5-4.8% faster than most competing methods. Its depth yields the highest
> grasp success among stereo methods, while its frozen stereo features match the strongest
> diffusion policy baselines in clean scenes and achieve much higher success rates under domain
> randomization on the RoboTwin 2.0 benchmark. Real-world experiments further confirm these gains
> in unseen scenes. Project Page: https://kristen-z.github.io/projects/stereovit

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

