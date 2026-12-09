---
aliases: ["Streaming Speech Generation over CXL Shared Memory"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.13683"
url: "http://arxiv.org/abs/2612.13683v1"
published: "2026-12-08T18:56:01Z"
ingested: "2026-12-09T19:56:42Z"
authors:
  - "Mujahid Al Rafi"
  - "Lihan Hu"
  - "Younghoon Min"
  - "Jongryool Kim"
---

# Streaming Speech Generation over CXL Shared Memory

## Abstract

> Streaming speech generation on separate hosts requires model stages to exchange intermediate
> data throughout each request. Our trace-driven experiment shows that initialization objects
> account for only 2.39% of transfers from the reasoning stage to the audio-code generation stage,
> yet carry 88.18% of the bytes on that path. We present OmniCXL, a shared-memory transport that
> uses a Compute Express Link (CXL) memory pool to carry both large initialization objects and
> small streaming chunks. Consumers locate chunks by request, and producers reclaim each buffer as
> soon as its consumer acknowledges it. Separate producer and consumer generation counters support
> reuse without cross-host atomic read-modify-write operations. Provisioning 16 KiB and 4 MiB
> buffers reduces the capacity reserved for payloads by 94.6% relative to provisioning the same
> number of uniformly sized 4 MiB buffers. We evaluate OmniCXL on three NVIDIA H200 hosts running
> the vLLMOmni speech pipeline. With 60 requests in flight, mean time to first audio and mean end-
> to-end latency fell by 37.6% and 42.8%, respectively, when OmniCXL replaced vLLM-Omni's default
> Mooncake RDMA transport. Under the same load, OmniCXL completed 98.8% more requests per second.
> These results show that matching buffer sizes to the observed payload distribution can reduce
> reserved memory while a shared CXL pool supports low-latency streaming across hosts.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

