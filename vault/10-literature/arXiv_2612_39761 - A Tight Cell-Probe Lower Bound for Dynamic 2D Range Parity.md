---
aliases: ["A Tight Cell-Probe Lower Bound for Dynamic 2D Range Parity"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.39761"
url: "http://arxiv.org/abs/2612.39761v1"
published: "2026-12-23T18:59:26Z"
ingested: "2026-12-24T13:13:05Z"
authors:
  - "Young Kun Ko"
---

# A Tight Cell-Probe Lower Bound for Dynamic 2D Range Parity

## Abstract

> In dynamic two-dimensional range parity, a set of points in $[n]^2$ is maintained under
> insertions, and a query asks whether an axis-parallel rectangle contains an odd number of
> points. We prove that every zero-error randomized data structure with word size $Θ(\log n)$ and
> polylogarithmic amortized insertion time needs $Ω((\log n/\log\log n)^2)$ expected query time in
> the cell-probe model. This is tight. The bound comes from a lower bound for dynamic path parity
> on butterfly graphs, a variant of a problem from Larsen, Weinstein, and Yu [SICOMP'20].
> Consequently, the same lower bound also holds for rectangle stabbing parity, range selection and
> range median. In seminal work, Larsen [STOC'12 Best Paper] proved a lower bound of this order
> for weighted range counting, where every point carries a $Θ(\log n)$-bit weight and a query
> returns a sum of weights. For parity the answer is a single bit, and the best previous lower
> bound was $\widetildeΩ(\log^{3/2}n)$, due to Larsen, Weinstein, and Yu [SICOMP'20]. Our bound
> matches the upper bound of He and Munro [CGTA'14] for counting, and resolves Problem 4 in
> Thorup's obituary of Mihai Pătraşcu [SIGACT News'13].

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

