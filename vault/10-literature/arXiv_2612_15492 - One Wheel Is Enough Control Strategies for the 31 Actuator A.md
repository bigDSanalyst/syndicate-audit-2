---
aliases: ["One Wheel Is Enough: Control Strategies for the 3+1 Actuator Architecture Across Small Satellite Mission Profiles"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.15492"
url: "http://arxiv.org/abs/2612.15492v1"
published: "2026-12-09T18:59:55Z"
ingested: "2026-12-10T21:56:36Z"
authors:
  - "Niclas Scheuer"
  - "Patrick McKeen"
  - "Kerri Cahoy"
---

# One Wheel Is Enough: Control Strategies for the 3+1 Actuator Architecture Across Small Satellite Mission Profiles

## Abstract

> Small satellites commonly employ either magnetorquers alone or a full reaction-wheel set for
> attitude control, leaving intermediate actuator architectures comparatively unexplored. This
> paper investigates one such architecture, the "3+1" architecture, consisting of three orthogonal
> magnetorquers and a single variable-speed reaction wheel. Geometric analysis shows that the
> additional wheel substantially expands the instantaneous control authority of the magnetorquer
> system: in most attitudes, the combined actuators can generate three-axis torque while the wheel
> contributes to disturbance rejection. The 3+0, 3+1, and 3+3 architectures are compared in
> disturbance-inclusive 6U simulations using both vector and quaternion attitude objectives.
> Across the disturbance-inclusive 6U simulations, median final attitude errors ranged from
> 89$^\circ$--135$^\circ$ for 3+0, 0.72$^\circ$--0.97$^\circ$ for 3+1, and
> 0.72$^\circ$--0.96$^\circ$ for 3+3, demonstrating that one reaction wheel recovers most of the
> full configuration's nominal pointing performance. First-order sizing studies relate actuator
> authority to disturbance-rejection and momentum-management requirements, providing practical
> design guidance for the 3+1 architecture. The principal limitation of 3+1 is not nominal
> pointing authority but momentum management. We compare discrete pointing/desaturation mode
> switching, continuous pointing-and-unloading co-allocation, and a finite-horizon planner that
> exploits predicted magnetic geometry to jointly manage attitude error, wheel momentum, and
> actuator constraints. The results show that the progression from 3+0 to 3+3 is strongly
> nonlinear: under the conditions studied, a single reaction wheel moves system performance much
> closer to 3+3 than to 3+0, making 3+1 a potentially attractive SWaP-C architecture for missions
> whose pointing requirements are compatible with active momentum management.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

