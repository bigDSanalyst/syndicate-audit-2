---
aliases: ["Experimental advantages from tunable space-time tradeoffs in quantum circuits"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.27216"
url: "http://arxiv.org/abs/2612.27216v1"
published: "2026-12-16T18:58:13Z"
ingested: "2026-12-17T12:20:30Z"
authors:
  - "David T. Stephen"
  - "Oliver Hart"
  - "Daniel Mills"
  - "Alexey V. Gorshkov"
  - "Dominik Hangleiter"
  - "Michael J. Gullans"
  - "Andrew C. Potter"
  - "Michael Foss-Feig"
---

# Experimental advantages from tunable space-time tradeoffs in quantum circuits

## Abstract

> Adaptive quantum circuits use ancilla qubits, mid-circuit measurements, and classical
> feedforward to reshape quantum logic. However, the additional qubits and operations required to
> implement adaptive circuits can outweigh their benefits at experimentally relevant scales.
> Building on the principles of measurement-based quantum computation, we introduce Quantum
> Universal Adaptive Circuits (QUACs), a unifying framework for compiling arbitrary unitary
> circuits into logically equivalent adaptive circuits with a specified number of ancilla qubits.
> By adjusting the number of ancilla qubits, QUACs enable tunable space-depth tradeoffs, and we
> use a mapping to matrix product states to prove that entangling gate depth scales inversely with
> ancilla count. We apply QUACs to a suite of real-world algorithms, observing a universal scaling
> law for space-depth tradeoffs and identifying simple circuit parameters that predict the
> performance of QUACs. We then demonstrate the experimental advantages of QUACs on a 98-qubit
> trapped-ion quantum processor. On benchmark circuits representing digitized time evolution on 64
> qubits, we observe that QUACs can simultaneously halve the circuit runtime and error per time-
> evolution step using only 8 ancilla qubits. By combining QUACs with hybrid quantum-classical
> circuit compression techniques, we also sample from deep 500-qubit circuits with up to 100 T
> gates with high fidelity [estimated $\overline{\text{XEB}} = 0.36(7)$]. Finally, we use QUACs to
> rederive and extend existing low-depth adaptive circuit constructions, prove new bounds on the
> space and depth requirements of measurement-based quantum computation, and identify
> opportunities for more flexible compilation in fault-tolerant architectures.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

