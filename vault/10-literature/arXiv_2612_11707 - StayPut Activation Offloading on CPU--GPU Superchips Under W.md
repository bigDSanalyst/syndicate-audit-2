---
aliases: ["StayPut: Activation Offloading on CPU--GPU Superchips Under Write-Out, CPU and Read-Back Limits"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.11707"
url: "http://arxiv.org/abs/2612.11707v1"
published: "2026-12-07T18:58:57Z"
ingested: "2026-12-08T17:38:29Z"
authors:
  - "Xun Zhou"
  - "Zhufan Gu"
  - "Hui Feng"
---

# StayPut: Activation Offloading on CPU--GPU Superchips Under Write-Out, CPU and Read-Back Limits

## Abstract

> CPU-GPU superchips such as GH200 and GB200 connect the GPU to up to 480 GB of LPDDR5X through
> NVLink-C2C at 450 GB/s per direction, so swapping saved activations to host memory looks free.
> We test this with an analytical event-driven model of three Transformers at 8K-128K tokens per
> micro-batch and HBM capacity on four platforms, and find three limits. The device-to-host engine
> must write activations out during the forward pass; long sequences let a GH200 GPU, even one of
> a quad node with 170 GB/s copy engines, free them all in time, while a GB200 GPU, which shares
> its link, frees 0.38-1.00 of them, like an H100 on PCIe. With model states offloaded, the CPU's
> Adam step sits between the last gradient of one step and the first forward op of the next: half
> a Grace needs 2.08 s for Llama-13B, up to 6.1x a GB200 GPU's backward pass, so the GPU must keep
> the optimizer of the lowest layers at 5.1 GB of HBM each. A prefetched tensor needs its full
> size in HBM, which streaming to compute-bound consumers avoids. StayPut sizes write-outs to the
> forward pass, recomputes the rest, streams where it pays and chooses the optimizer split jointly
> with the activation plan. With states in HBM, planned offloading keeps 97.7-100% on superchips
> (99.7% or more, whole-layer offloading included, where the host holds the offloaded bytes),
> recomputation 82.1-99.9% and managed memory 58.3-98.0%, and planned offloading trains up to 4.0x
> longer sequences than recomputation there. With states offloaded on a GB200 GPU, the joint split
> keeps 97.2-100% where a split sized for model states alone leaves no HBM for Llama-13B's
> activations at 8K tokens, and gains up to 2.8 points at small accumulation; serving the CPU
> before the copy engines at the LPDDR5X would add up to 7.7 points on a GH200 and 1.6 on a GB200
> GPU. At real capacity on superchips, streaming adds at most 0.3 points and host-memory planning
> at most 2.0.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

