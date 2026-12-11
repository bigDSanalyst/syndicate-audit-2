---
aliases: ["The Power of Depth in QAOA"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.17208"
url: "http://arxiv.org/abs/2612.17208v1"
published: "2026-12-10T17:59:29Z"
ingested: "2026-12-11T22:50:29Z"
authors:
  - "Dylan Herman"
  - "Guneykan Ozgul"
  - "Sami Boulebnane"
  - "Junhyung Lyle Kim"
  - "Ruslan Shaydulin"
  - "Shouvanik Chakrabarti"
---

# The Power of Depth in QAOA

## Abstract

> We establish a query-complexity hierarchy for the quantum approximate optimization algorithm
> (QAOA). For every fixed $p\geq1$, we construct a classically hard ensemble of oracle objectives
> $C$ on $N$-bit strings. Starting from the uniform superposition, a $p$-layer QAOA circuit with
> the standard transverse-field mixer and fixed, instance-independent angles finds an optimal
> solution on every instance in polynomial time with probability $1-2^{-Ω(N)}$. Under quantum
> evaluation access by coherent modular addition, every quantum algorithm fixed independently of
> the sampled instance and making fewer than $p$ total queries has success probability at most
> $2^{-Ω(N)}$ on average over the ensemble. The same bound holds for randomized adaptive classical
> algorithms making $2^{o(N)}$ evaluation queries. To our knowledge, this is the first constant-
> versus-exponential quantum-classical oracle-query separation for optimization using standard
> constant-depth QAOA. We further construct a single fixed oracle for which, at every fixed depth
> $p$, a $p$-layer QAOA solves a search problem outside the $(p-1)$-query level of bounded-error
> quantum polynomial-time search ($\mathsf{FBQP}$). This yields strict total evaluation-query
> hierarchies for QAOA and $\mathsf{FBQP}$. Additionally, we show that $(p-1)$-layer QAOA still
> fails to solve the $p$-th oracle problem even when provided angles that are optimized separately
> for each sampled objective, further solidifying the power of depth in QAOA.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

