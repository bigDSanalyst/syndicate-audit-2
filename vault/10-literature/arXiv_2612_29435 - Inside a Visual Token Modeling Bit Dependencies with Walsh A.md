---
aliases: ["Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.29435"
url: "http://arxiv.org/abs/2612.29435v1"
published: "2026-12-17T18:59:19Z"
ingested: "2026-12-18T11:57:47Z"
authors:
  - "Zehao Chen"
  - "Guojun Liu"
---

# Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes

## Abstract

> Multiplying exact bit marginals can still underestimate the probability of common visual tokens.
> WalshDeg2 models the bits jointly by reweighting a learned product distribution with squared
> degree-two Walsh amplitudes and a positive tail. One network pass per context branch supports
> exact likelihoods and $O(Mk^2)$ sampling for $M$ channels and $k$ bits. On two frozen Imagenette
> contexts, four channels recover about 74% of the validation NLL gain from independent bits to
> bit autoregression, versus 28% for a parameter-matched Bernoulli mixture. On frozen BitDance-B
> and H, the gated eight-channel head generates single images about four times as fast as official
> 20-step diffusion on an RTX 4090 at a cost of about one ImageNet-1k FID point.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

