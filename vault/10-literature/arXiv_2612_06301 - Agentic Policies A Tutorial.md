---
aliases: ["Agentic Policies: A Tutorial"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.06301"
url: "http://arxiv.org/abs/2612.06301v1"
published: "2026-12-03T18:58:38Z"
ingested: "2026-12-04T14:18:01Z"
authors:
  - "Benjamin A. Christie"
  - "Simon Stepputtis"
  - "Dylan P. Losey"
---

# Agentic Policies: A Tutorial

## Abstract

> General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot
> foundation models on as much robot data as possible, as internet-scale data did for language
> models. But robot data is scarcer and more expensive than language and vision data. Agentic
> policies take a different route: they pair an off-the-shelf language or vision-language model
> with a harness that the designer builds to connect the model to the robot. The model is never
> trained on the robot or task. Instead, it uses its common-sense reasoning in a closed loop: it
> decides what to sense or how to move, observes the result, and decides again. This tutorial
> guides designers who want to build their own agentic policies. We first formalize an agentic
> policy and the loop it runs. We then identify what the designer must provide: the model, and a
> harness made of the tools, the prompt, and the runtime. Each component comes with step-by-step
> code for a minimal implementation on a simulated Push-T task, listed in the manuscript and
> provided online in interactive form, so readers can build and test their own agentic policy. We
> then outline three central challenges for more complex agentic policies: (1) grounding the model
> in the physical world, (2) learning over time without retraining the model, and (3) improving
> the safety of these black-box systems. For each challenge we show where the agentic policy falls
> short, extend our Push-T code, and lay out the design decisions and the tensions that remain
> unresolved. We conclude with next steps for designers, including an interactive website where
> they can apply agentic policies to simulated robot arms. The accompanying website is available
> at https://agenticpolicies.org.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

