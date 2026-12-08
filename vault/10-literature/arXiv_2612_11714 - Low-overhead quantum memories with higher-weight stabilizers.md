---
aliases: ["Low-overhead quantum memories with higher-weight stabilizers"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.11714"
url: "http://arxiv.org/abs/2612.11714v1"
published: "2026-12-07T18:59:47Z"
ingested: "2026-12-08T17:38:29Z"
authors:
  - "Zijian Liang"
  - "Guangqi Zhao"
  - "Yiqiu Han"
  - "Xiaotong Ni"
  - "Yu-An Chen"
---

# Low-overhead quantum memories with higher-weight stabilizers

## Abstract

> Bivariate bicycle codes can encode more logical qubits than the surface code. Allowing each
> stabilizer check to act on more qubits can improve both the encoding rate and the code distance,
> but measuring a larger check requires more gates and might create more faults. In this work, we
> investigate this tradeoff for bivariate bicycle codes with check weights from 6 to 14, combining
> an algebraic search for codes with exact distance verification that exploits their translation
> symmetry. At fixed weight $w$, several of our constructions encode more logical qubits $k$ and
> achieve larger code distances $d$ than previously known codes, while using no more data qubits
> $n$. For example, the weight-14 $[[360,64,30]]$ code has $kd^2/n=160$, compared with $kd^2/n =
> 1$ for a surface-code patch. Among the codes we found, $kd^2/n$ grows approximately linearly
> with $n$ at fixed $w$, and the slope of each line increases approximately linearly with $w$. We
> simulate seven codes with $120$ data qubits and check weights 6 through 12 under a circuit-level
> noise model. At a physical error rate of $0.3\%$, the weight-8 $[[120,18,12]]$ code gives the
> largest estimated reduction in data-qubit overhead among the seven codes. We estimate that 18
> rotated surface-code patches would require about $4{,}000$ to $5{,}000$ data qubits to achieve a
> comparable normalized logical error rate. Our circuit-level simulations suggest that the
> increase in block logical error rate mainly arises from the number of two-qubit gates needed to
> measure higher-weight checks. We also outline a neutral-atom implementation plan and show that
> the number of collective moves per measurement round is bounded above by a linear function of
> the check weight. These results support treating check weight as a design resource for quantum
> memories that balance logical capacity, error suppression, and measurement cost.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

