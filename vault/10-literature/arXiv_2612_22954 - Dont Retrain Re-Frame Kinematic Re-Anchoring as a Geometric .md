---
aliases: ["Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.22954"
url: "http://arxiv.org/abs/2612.22954v1"
published: "2026-12-14T18:59:19Z"
ingested: "2026-12-16T01:53:14Z"
authors:
  - "Wenxuan Hu"
  - "Zhiguo Zeng"
---

# Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs

## Abstract

> Dual-system robot architectures pair a slow planner (System 2) that knows what to manipulate and
> where it is with a fast vision-language-action (VLA) policy (System 1) that knows how. VLAs
> fine-tuned from a few demonstrations fail when an object is moved from its demonstrated
> position, yet current interfaces carry no coordinate frame, require training the low-level
> policy, or take the skill away from it. We propose a geometric interface. Once per episode,
> System 2 sends the identities of the grasped object and the placement target and their offsets
> from the demonstrated positions. System 1 is the frozen VLA inside a test-time kinematic re-
> anchoring wrapper that maps the policy's state and images into the training frame, maps its
> actions back through the robot's kinematics, and hands the anchor from the object to the target
> as transport progresses. The interface is training-free and model-agnostic; with real images it
> adds under 1% to per-step latency. On LIBERO-PRO's pure position shifts of 7-28 cm, the state-
> reading pi0.5 rises from 335 to 713 of 750 scenes (95%) when a consistent view is synthesized
> from one fixed camera with true masks and offsets, and to 706 with deployable perception and no
> large language model (LLM). Under the official LIBERO-PRO position protocol, which swaps
> objects, true offsets raise the same policy from 269 to at least 1151 of 2000 episodes with
> simulator-rendered training-frame views, and a state-free pi0.5 from 692 to 1133 with real
> images; on a simulated 5-DoF arm, with such views, they raise a single-position SmolVLA from 26
> to 235 of 256. Offset errors of 5 mm caused no measurable loss. On an agentic harness's scenes,
> a two-call harness on the interface solves 10 of a step-by-step planner's 17 at a twentieth of
> its LLM cost. Geometric messages are a training-free first tier for frozen VLAs, to try before
> step-by-step planning.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

