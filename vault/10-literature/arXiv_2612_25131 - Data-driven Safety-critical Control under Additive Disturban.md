---
aliases: ["Data-driven Safety-critical Control under Additive Disturbances: Safety, Feasibility, and Stability"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.25131"
url: "http://arxiv.org/abs/2612.25131v1"
published: "2026-12-15T18:56:53Z"
ingested: "2026-12-16T16:40:39Z"
authors:
  - "Xiaoyu Luo"
  - "Berrydal Moshe"
  - "Ricardo de Castro"
---

# Data-driven Safety-critical Control under Additive Disturbances: Safety, Feasibility, and Stability

## Abstract

> Safety-critical control of unknown nonlinear systems is challenging when actuator-side
> disturbances compromise prediction accuracy and limited control authority restricts safety
> enforcement. In this paper, we develop a robust data-driven safety-critical control framework
> for unknown nonlinear control-affine discrete-time systems subject to bounded additive
> disturbances. Specifically, we first construct a data-driven one-step predictor incorporating a
> residual-driven compensation filter to partially compensate for the lumped disturbance arising
> from actuator-side disturbances and model mismatch. Then, we derive an explicit upper bound on
> the prediction error in terms of the disturbance bounds and filter parameters, and incorporate
> it into a robust discrete-time control barrier function (R-DTCBF) condition to establish forward
> invariance of the safe set under feasible safety corrections, without requiring an exact model,
> unbiased disturbance estimation, or vanishing prediction errors. Since this condition is
> generally nonlinear in the control input, we derive conservative affine sufficient conditions
> for the R-DTCBF constraints and establish necessary and sufficient feasibility criteria for both
> individual and simultaneous affine safety constraints under box-constrained inputs. Furthermore,
> we characterize the maximum admissible prediction uncertainty, revealing the interplay among
> prediction uncertainty, safety requirements, and available control authority. Finally, under a
> nominal tracking-contraction condition and bounded safety-correction variations, we establish
> uniform ultimate boundedness of the closed-loop tracking error, explicitly quantifying the
> effects of prediction uncertainty and safety-filter interventions. Physics-based simulations of
> a six-joint robotic manipulator validate the effectiveness of the proposed control strategy.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

