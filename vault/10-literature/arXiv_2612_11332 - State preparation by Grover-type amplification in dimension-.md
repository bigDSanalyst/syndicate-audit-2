---
aliases: ["State preparation by Grover-type amplification in dimension-reducing Hilbert spaces"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.11332"
url: "http://arxiv.org/abs/2612.11332v1"
published: "2026-12-07T15:45:25Z"
ingested: "2026-12-08T17:38:25Z"
authors:
  - "Fengyu Xu"
---

# State preparation by Grover-type amplification in dimension-reducing Hilbert spaces

## Abstract

> We study a sequential method for preparing n-qubit states of the form "a few prescribed
> amplitudes on |0>,...,|K-1> followed by a uniform tail". Starting from the uniform
> superposition, the method amplifies the basis states |0>,|1>,... one after another with Grover-
> type iterations that live in the subspace of the states not yet processed, so the amplitudes
> already fixed are left untouched. The iterations require the reflection about the uniform
> superposition over the suffix {k,...,N-1}, N = 2^n, not a Hadamard sandwich. We give an
> explicit, ancilla-free circuit for this reflection with O(n^2) elementary gates per iteration,
> built from a uniform-range state preparation and a global bit flip, and we make each step land
> exactly on its target amplitude by replacing only the last Grover iteration with a phase-matched
> one. Each step amplifies its basis state only to the prescribed amplitude, not to unit
> amplitude, so it costs far fewer than sqrt(N) iterations when the target is comparable to the
> uniform amplitude. We prove that the total number of iterations is at most K + (pi/4) N
> sqrt(ln(1/w)), where w is the weight of the uniform tail, so the total gate count is O(n^2 (K +
> N sqrt(ln(1/w)))). This is tight up to constants (Theta(N^(3/2)) for exponentially decaying
> targets) and is O~(N) for polynomial dynamic range; for K amplitudes boosted by at most a factor
> r over the uniform background the iteration count is O(K(1+r)), independent of N. The circuit is
> deterministic, uses two parametrised modules (an oracle and a diffuser) in classically
> controlled loops, and every prefix of the chain is itself a valid state of the same family.
> Gate-level simulations up to n = 10 reproduce the prescribed states with errors below 3e-12. We
> do not claim an asymptotic advantage over optimal generic state-preparation circuits; we discuss
> where the construction is competitive and what remains open.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

