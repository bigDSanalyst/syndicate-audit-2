---
aliases: ["Depth-Size Tradeoffs for the Walsh-Hadamard Transform"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.27217"
url: "http://arxiv.org/abs/2612.27217v1"
published: "2026-12-16T18:58:41Z"
ingested: "2026-12-17T12:20:30Z"
authors:
  - "Lixi Ye"
---

# Depth-Size Tradeoffs for the Walsh-Hadamard Transform

## Abstract

> The Walsh-Hadamard transform of order $N=2^n$ is a Kronecker power, and the classical algorithm
> computes it with $d$ layers of $N^{1+1/d}$ wires each when $d$ divides $n$. We show that linear
> circuits of depth $d$ need far fewer wires: $d^{O(1)}N^{1+O(1/d^2)}$ suffice, with integer
> coefficients. Together with the recent lower bound $dN^{1+1/(2d^2)}$ of Obuchi, this determines
> the tradeoff between depth and size: the cost per layer and per coordinate is $2^{Θ(n/d^2)}$, up
> to a factor polynomial in $d$. The upper bound holds for Kronecker products of arbitrary square
> matrices over any commutative ring. It is optimal for an explicit zero-one matrix of every order
> over all fields at once, and, with the constant of the Walsh-Hadamard matrix, for generic
> matrices in every characteristic. In our circuits, different paths do different amounts of work
> in the same layer. Every batch of operations is triggered by the rising edge of a control bit;
> the control bits are borrowed from the data, computed recursively, and restored by an identity
> of Whitehead; and the tail of the binomial distribution pays for the long paths. Earlier
> constructions applied a circuit of depth two to groups of coordinates, which cannot give an
> exponent below $1+0.41/d$. In depth two we obtain the exponent $1.3779$, improving the recent
> $1.3933$ of Iizumi, by sharing middle gates among the monomials of his expansion through nested
> covers. At depth $O_\varepsilon(n^{1/2+\varepsilon})$ the size is $O_\varepsilon(N
> n^{1/2+\varepsilon})$ for every fixed $\varepsilon>0$, where both exponents $1/2$ are optimal,
> and for $d\ge n^{1/2+\varepsilon}$ the trivial bound $dN$ is attained asymptotically. For a
> fixed number of factors of growing order, we determine the order of the excess exponent as well.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

