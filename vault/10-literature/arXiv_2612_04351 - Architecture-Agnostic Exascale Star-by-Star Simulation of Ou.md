---
aliases: ["Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.04351"
url: "http://arxiv.org/abs/2612.04351v1"
published: "2026-12-02T18:59:18Z"
ingested: "2026-12-03T06:11:23Z"
authors:
  - "Keiya Hirashima"
  - "Naoto Harada"
  - "Takayuki R. Saitoh"
  - "Kentaro Nomura"
  - "Masaki Iwasawa"
  - "Dennis Bollweg"
  - "Kohji Yoshikawa"
  - "Yohei Miki"
  - "Tetsuro Asano"
  - "Yutaka Hirai"
  - "Takashi Okamoto"
  - "Kana Moriwaki"
  - "Junichiro Makino"
  - "Matthew T. Bettencour"
  - "Laura Morgenstern"
  - "Mathis Bode"
  - "Michiko S. Fujii"
---

# Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy

## Abstract

> Resolving individual stars in simulations of the Milky Way (MW), where we live, is essential to
> understanding its formation and time evolution. Recent multi-wavelength, multi-modal
> observations have shown the detailed structures of the MW. Correspondingly, high-resolution
> simulations that resolve individual stars with multiphysics are required. Leveraging exascale
> systems, we present PHEASANT: star-by-star MW Galaxy simulations including physics across
> multiple spatiotemporal scales with up to 5.4 trillion particles, $\sim$10,000 times more
> particles than the state-of-the-art. On Aurora, our code processes 144 billion particles per
> second using 60,236 GPUs, approximately three times the throughput of a state-of-the-art
> $N$-body/smoothed particle hydrodynamics simulation, while its gravitational interaction kernel
> achieved 976~PFLOP/s in FP32. The code is highly portable, achieving 101 billion and 135 billion
> particles processed per second with 37,908 GPUs on OLCF Frontier and 20,736 GPUs on JSC JUPITER,
> respectively, while maintaining high kernel performance across Intel, AMD, and NVIDIA GPUs.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

