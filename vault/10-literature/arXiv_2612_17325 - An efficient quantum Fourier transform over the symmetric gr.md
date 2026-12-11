---
aliases: ["An efficient quantum Fourier transform over the symmetric group"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.17325"
url: "http://arxiv.org/abs/2612.17325v1"
published: "2026-12-10T18:58:45Z"
ingested: "2026-12-11T22:50:29Z"
authors:
  - "Joel Rajakumar"
  - "Dikshant Rathore"
  - "Leo Zhou"
---

# An efficient quantum Fourier transform over the symmetric group

## Abstract

> We construct an explicit circuit implementation of the quantum Fourier transform (QFT) over the
> symmetric group $S_n$ using $\widetilde{O}(n^{5/2})$ one- and two-qubit gates and
> $\widetilde{O}(n)$ qubits. This improves upon the prior state of the art using
> $\widetilde{O}(n^{3})$ gates by Bruinsma, Grinko, and Ozols (2026) via the inductive
> construction of Beals (STOC 1997). Our reduction in gate complexity is achieved via replacing
> the $O(n)$-step inner loop in the Beals-type construction that uncomputes an ancilla register by
> an $O(n^{1/2})$-step oblivious amplitude amplification protocol. To facilitate future
> implementation and improvement, we compute logical resource estimates for the QFT over $S_n$ at
> arbitrary $n$ in an open-source repository, and we identify the dominant constant factor costs.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

