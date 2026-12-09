---
aliases: ["Experimentally Certifiable Quantum Advantage for Oscillator Model Verification"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.13595"
url: "http://arxiv.org/abs/2612.13595v1"
published: "2026-12-08T17:56:01Z"
ingested: "2026-12-09T19:56:39Z"
authors:
  - "Malte Schade"
  - "Rolando D. Somma"
  - "Guang Hao Low"
  - "Ryan Babbush"
  - "Scott Keating"
  - "Cyrill Bösch"
  - "Andreas Fichtner"
---

# Experimentally Certifiable Quantum Advantage for Oscillator Model Verification

## Abstract

> We develop a framework using measurements from a physical experiment to certify in advance a
> quantum runtime upper bound for deciding whether a candidate oscillator model can reproduce the
> experiment's response within tolerance. We contribute three advances for coupled classical
> oscillator networks with N spatial degrees of freedom. First, we derive a spectral-projection
> verification algorithm, Quantum Spectral Verification (QSV), adapting classical variable
> projection via singular value thresholding. We prove an O(1) versus Ω(\sqrt{N}) quantum oracle
> separation at constant failure probability between QSV and methods accessing the candidate only
> through its unnormalized time-evolved state, such as standard L^2 comparisons. Second, we block-
> encode a candidate model via Hamiltonian simulation, introducing data-based temporal weighting
> and split spectral amplification to polynomially reduce the encoding normalization. Third, we
> show how classically processed experimental responses certify the spectral truncation threshold,
> yielding an a priori quantum runtime upper bound. Combining these, we prove end-to-end QSV costs
> covering experimental acquisition, classical certification, and quantum verification. We study a
> two-dimensional benchmark in heterogeneous media, where favorable certified parameters yield a
> conditional end-to-end classical and quantum cost of O(\sqrt{N}), versus Ω(N^{3/2}) for
> classical explicit full-field time stepping. Numerical simulations indicate that these
> parameters can coexist, suggesting super-quadratic speedups for locally coupled dynamics
> provided classical hardness holds under the same experimental access and constant factors are
> optimized. We further show BQP-completeness of QSV for succinctly specified oscillator networks,
> establishing worst-case quantum advantage assuming BPP \ne BQP.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

