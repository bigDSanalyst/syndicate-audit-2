---
aliases: ["Noise-Aware Simulation and Finite-Check Analysis of Local-Operations Quantum Secret Sharing"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.10926"
url: "http://arxiv.org/abs/2612.10926v1"
published: "2026-12-07T12:16:11Z"
ingested: "2026-12-08T17:38:25Z"
authors:
  - "Kartick Sutradhar"
---

# Noise-Aware Simulation and Finite-Check Analysis of Local-Operations Quantum Secret Sharing

## Abstract

> Quantum secret sharing (QSS) distributes a secret among spatially separated participants so that
> only an authorized coalition can reconstruct it. Local operations and classical communication
> (LOCC) provide an attractive recovery model because participants need not perform a joint
> quantum operation. This paper presents a reproducible simulation-based performance study of the
> standard $(2,n)$ LOCC-QSS construction based on orthogonal multipartite $d$-qudit states. The
> study is motivated by the local distinguishability and security framework of Yang \emph{et al.}
> and does not claim a new quantum sharing primitive. We formulate a transparent stochastic
> channel model in which each transmitted qudit is independently replaced by a maximally mixed
> state with probability $p$. This yields a closed-form check-error probability and a finite-
> sample probability of falsely aborting an honest session. We compare these quantities with a
> deliberately simplified intercept-measure- resend benchmark in which a disturbed check outcome
> is uniformly randomized. Monte Carlo experiments use $200\,000$ trials per parameter point,
> prime dimensions $d\in\{3,5,7,11\}$, $n=d$ participants/qudits, and four channel noise levels.
> The results show the expected trade-off: increasing the number of check rounds improves
> detection of the benchmark attack but also increases the probability of an honest abort under
> channel noise. We report analytic values alongside simulation estimates, standard errors,
> assumptions, and limitations so that the numerical results are auditable. The paper provides a
> baseline for subsequent density-matrix and device-level studies of LOCC-QSS.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

