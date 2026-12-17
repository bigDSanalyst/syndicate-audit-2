---
aliases: ["Stellar and Planetary Oscillations including Rotation and Tides (SPORT): GPU-accelerated, non-perturbative calculations of normal modes and driven waves in rapid rotators"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.27218"
url: "http://arxiv.org/abs/2612.27218v1"
published: "2026-12-16T18:58:52Z"
ingested: "2026-12-17T12:20:30Z"
authors:
  - "Janosz W. Dewberry"
  - "Christopher R. Mankovich"
  - "Guangyi Zhang"
  - "Yubo Su"
  - "Samantha C. Wu"
  - "Mithi Alexa C. de los Reyes"
---

# Stellar and Planetary Oscillations including Rotation and Tides (SPORT): GPU-accelerated, non-perturbative calculations of normal modes and driven waves in rapid rotators

## Abstract

> Rapid rotation complicates the process of computing asteroseismic oscillations and tidally
> driven waves in stars and gaseous planets. Centrifugal flattening and the Coriolis force add
> significantly to the numerical expense of such calculations, by making the eigenvalue and
> boundary value problems governing linear oscillations irreducibly two-dimensional. We present a
> domain-decomposed collocation method for computing both the oscillation modes and dynamical
> tides of centrifugally flattened fluid bodies that is fully non-perturbative with respect to the
> effects of barotropic rotation. Our approach includes a new spheroidal coordinate mapping, a
> parallelizable method for building global solutions from discrete boundary Green's functions
> computed independently in local subdomains, and an improved treatment of viscous dissipation in
> distorted bodies. We provide an open-source implementation of our method that uses JAX to enable
> GPU-acceleration and automatic differentiation.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

