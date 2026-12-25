---
aliases: ["Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.41457"
url: "http://arxiv.org/abs/2612.41457v1"
published: "2026-12-24T18:59:57Z"
ingested: "2026-12-25T13:01:43Z"
authors:
  - "Shengqiong Wu"
  - "Michael Ying Yang"
  - "Long Chen"
  - "Angela Dai"
  - "Ranjay Krishna"
  - "Hao Fei"
---

# Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions

## Abstract

> Scene graphs were introduced to describe the objects in an image and the relations between them.
> Researchers have since extended them to environments observed from many viewpoints, to scenes
> that change over time, and to states over which embodied agents plan and act. Multimodal
> foundation models are trained to answer questions about objects, their attributes, and their
> relations without explicit scene graphs, so it is not evident when an explicit scene graph is
> worth building. This survey examines that question for scene graphs extracted at test time to
> reason or act, and for those used in training. We study scene graphs of images, text, videos, 3D
> scenes, and 4D sequences, how they represent space and time, and how they support downstream
> tasks. For each task, we ask whether a scene graph keeps all the information that the task
> needs, which we call state sufficiency, and how far published experiments show it. For
> construction, foundation models supply the vocabulary and the commonsense knowledge, whereas
> associating entities across observations and updating their states remain open. For use,
> controlled comparisons show that scene graphs contribute to retrieval, question answering,
> generation, and simulated navigation, and in the few studies that test it, a model that reads
> the scene graph alone scores lower than one that reads the raw input. The object states that
> manipulation needs come mostly from annotation or simulators, and no system yet learns to
> predict how a scene graph that it estimates itself changes under its own actions. For
> evaluation, existing metrics measure agreement with sparse annotation, and no standard protocol
> tests consistency across views or the correctness of updates. We conclude that explicit scene
> graphs remain worth maintaining for content that has to be checked independently of a foundation
> model, queried over time, edited, or reused across tasks.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

