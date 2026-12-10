---
aliases: ["Quasipolynomial-size Private Simultaneous Messages, Improved PIR and LDC"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.15483"
url: "http://arxiv.org/abs/2612.15483v1"
published: "2026-12-09T18:57:30Z"
ingested: "2026-12-10T21:56:36Z"
authors:
  - "Marshall Ball"
  - "Vladimir Podolskii"
  - "Morgan Prior"
---

# Quasipolynomial-size Private Simultaneous Messages, Improved PIR and LDC

## Abstract

> We prove that every function $f:\{0,1\}^n\to\{0,1\}$ admits a multiparty private simultaneous
> messages (PSM) protocol in which each party holds a single input bit, with communication and
> randomness $n^{O(\log n)}$. Such protocols are also known as decomposable randomized encodings
> (DRE) or information-theoretic garbling schemes (Ishai and Kushilevitz, 2002; Applebaum, 2017).
> The previous general bound for both resources was $O(n^3 2^{n/2})$ (Beimel, Kushilevitz, and
> Nissim, 2018). The protocol splits evaluation into a function of a uniform prefix and a low-
> degree correction. This gives the following improved bounds for private information retrieval
> (PIR) and locally decodable codes (LDCs). (1) Two-server PIR for an $N$-bit database uses
> $2^{O((\log\log N)^2)}$ bits of communication, improving the previous bound of $2^{O(\sqrt{\log
> N\log\log N})}$ (Dvir and Gopi, 2016). (2) Three-query binary LDCs for $N$-bit messages have
> constant relative distance and block length $2^{2^{O((\log\log N)^2)}}$, improving the previous
> block-length bound of $2^{2^{O(\sqrt{\log N\log\log N})}}$ (Efremenko, 2012). The same
> techniques yield improvements for symmetric PIR, distributed point functions, and conditional
> disclosure of secrets.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

