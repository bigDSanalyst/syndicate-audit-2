---
aliases: ["Simulating Quantum Dynamics with GPU-Accelerated Pauli Propagation Beyond Trotter"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.15253"
url: "http://arxiv.org/abs/2612.15253v1"
published: "2026-12-09T16:30:47Z"
ingested: "2026-12-10T21:56:33Z"
authors:
  - "Matthew Hagan"
---

# Simulating Quantum Dynamics with GPU-Accelerated Pauli Propagation Beyond Trotter

## Abstract

> We develop a Pauli propagation method that replaces Trotter-based algorithms with a Jacobi-Anger
> approximation to the solution of Liouville's equation $O(t) = e^{i \mathcal{L} t} \circ O$,
> where $\mathcal{L} \circ O = [H, O]$. We compare our implementation on one H100 GPU against the
> leading CPU and GPU Trotter implementations, Monoprop on a 64-core node and cuPauliProp on the
> same H100, and find three main benefits. First, the Liouvillian is more efficient on
> Hamiltonians that do not exhibit clear commutator structure. At $χ= 10^{-6}$ it is up to 16
> times faster over Lithium Hydride (cc-pVDZ) and Methane (STO-6G) at comparable or lower error,
> and on the Sachdev-Ye-Kitaev (SYK) model with $n = 20$ modes it reaches errors 33 to 70 times
> lower in at most 2.7 times the runtime. Second, whereas Trotter must balance step size against
> truncation, provable $\log(1/\varepsilon)$ error scaling leaves the truncation cutoff $χ$ as the
> Liouvillian's only parameter to tune. On the one-dimensional Heisenberg model at $t = 6$, where
> Trotter is expected to perform well, the untuned Liouvillian at the smallest cutoff completed
> has 2.2 to 6.3 times lower error than second order Trotter at three of the five step sizes we
> ran; at the other two, Trotter has at most 2.6 times lower error. Third, we demonstrate GPU
> acceleration of commutator kernels. The runtimes of our method are 12.8 to 18.5 times faster on
> an H100 compared to 64 CPU threads and in terms of the number of Pauli strings processed per
> second per Trotter step or commutator we observe a 1.5 to 6.2 times improvement of the
> Liouvillian compared to state-of-the-art Trotter based propagations.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

