---
aliases: ["Fast and differentiable integrals over products of Bessel functions for cosmological inference with pylevin"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.15473"
url: "http://arxiv.org/abs/2612.15473v1"
published: "2026-12-09T18:54:04Z"
ingested: "2026-12-10T21:56:36Z"
authors:
  - "Robert Reischke"
---

# Fast and differentiable integrals over products of Bessel functions for cosmological inference with pylevin

## Abstract

> We present an update to pylevin that evaluates integrals over products of up to three Bessel
> functions using Levin's collocation method. Because the method is linear in the integrand, each
> integral becomes a fixed quadrature rule after the first call. Repeated evaluations on a CPU are
> two orders of magnitude faster than previously. Via JAX, the exported rules make the integrals
> differentiable and ready for GPUs. Additionally, we improved convergence. We benchmark pylevin
> on non-Limber angular power spectra, comparing with SwiftCl, Blast.jl, cloelib, and CCL, using
> the N5K challenge and versions of it with narrower redshift bins. On the default N5K, pylevin is
> the most accurate code and 3-6 times faster than the next fastest. It stays accurate for narrow
> bins, where codes with a fixed comoving-distance grid lose accuracy, and resolves Gaussian
> kernels down to $σ_χ= 25\,$Mpc. For GLASS-like top-hat shells projected onto a $3\times2$pt data
> vector for Rubin-LSST Y10, it biases the cosmological parameters by at most $0.003σ$ at $16\,$ms
> per call. The Gaussian real-space $3\times2$pt covariance of an N5K-like survey takes $4.5\,$s
> on a single core, at $10^{-6}$ accuracy. For correlation-function multipoles, pylevin is 10-100
> times faster than hankl on a CPU and more accurate. On a single L4 GPU, a chain of redshift-
> space multipoles takes $48\,$s, about $19\, μ$s per likelihood evaluation, of which $2\,μ$s come
> from the integration with pylevin, and automatic differentiation gives the Fisher matrix at
> almost no extra cost. With pylevin, oscillatory integrals are no longer the bottleneck in
> cosmological inference.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

