---
aliases: ["Lightning Context Parallel"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.04363"
url: "http://arxiv.org/abs/2612.04363v1"
published: "2026-12-02T18:59:56Z"
ingested: "2026-12-03T06:11:23Z"
authors:
  - "Aryan V S"
  - "Guande He"
  - "Tianpei Gu"
  - "Nan Liu"
  - "Chris Rockwell"
  - "Yanke Song"
  - "Xun Huang"
---

# Lightning Context Parallel

## Abstract

> Context parallelism (CP) scales attention to long sequences by sharding the sequence across GPUs
> and exchanging queries, keys, values, or partial outputs between them. Existing implementations
> keep the attention kernel unchanged and exchange data through separate collectives and layout
> copies, which leaves the kernel waiting on transfers or competing with collectives for streaming
> multiprocessors when overlapped on another stream. We present Lightning Context Parallel (LCP),
> which fuses this communication into a single FlashAttention-4 kernel supporting Ulysses, K/V
> all-gather, pass-Q, and unified CP algorithms. In each thread block, a warp unused by
> FlashAttention-4 copies Q, K, and V over NVLink into peer GPUs in the layout attention expects,
> while the compute warps attend to blocks as they arrive. In algorithms where a GPU computes
> attention for another GPU's tokens, the kernel writes finished output tiles back to that peer's
> memory and merges partial outputs in-kernel. This eliminates separate collectives and
> intermediate layout copies while keeping all streaming multiprocessors dedicated to attention.
> Across bidirectional, streaming, causal prefill, and chunked prefill workloads on 2, 4, and 8
> NVIDIA B200 GPUs, LCP achieves 1.12x, 1.23x, and 1.39x geometric-mean kernel speedups over the
> fastest of 13 open-source CP libraries. In vLLM-Omni, SGLang, and FastFrames, LCP reduces
> transformer forward-pass latency by up to 15% on bidirectional video, 28% on streaming video,
> 35% on image diffusion, and 4-17% on LLM prefill. Project Page: https://a-r-r-
> o-w.github.io/lightning-context-parallel/

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

