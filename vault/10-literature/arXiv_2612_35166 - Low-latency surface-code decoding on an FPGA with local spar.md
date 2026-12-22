---
aliases: ["Low-latency surface-code decoding on an FPGA with local sparse matching and neural network fallback"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.35166"
url: "http://arxiv.org/abs/2612.35166v1"
published: "2026-12-21T16:38:13Z"
ingested: "2026-12-22T13:28:17Z"
authors:
  - "Ziqi Li"
  - "Yuqing Wang"
  - "Angrui Du"
  - "Yujia Wu"
  - "Wenjun Zhang"
  - "Wenlan Chen"
---

# Low-latency surface-code decoding on an FPGA with local sparse matching and neural network fallback

## Abstract

> Quantum error correction with mid-circuit feedback requires decoders that are both fast and
> accurate. We present a hybrid surface-code decoder in which a simple local sparse matcher
> resolves most syndromes and a compact neural network decodes the rest. The network receives the
> matcher's intermediate state, which allows much smaller networks to approach the accuracy of
> minimum-weight perfect matching (MWPM) on the hardest records: at code distance d=7, a network
> with 0.8 million parameters is more accurate than detector-only networks with up to 251 million.
> On a field-programmable gate array (FPGA) at physical noise strength p=0.001, the decoder
> reaches mean latencies of 9-59ns for d=3,5,7. This is 1.7-4.5$\times$ lower than SpinalHelios on
> the same device and an estimated 4.7-18$\times$ lower than Micro Blossom, with a logical error
> probability close to that of MWPM.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

