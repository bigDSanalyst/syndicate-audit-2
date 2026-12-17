---
aliases: ["Efficiency of the Pairing Heap"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.27212"
url: "http://arxiv.org/abs/2612.27212v1"
published: "2026-12-16T18:57:01Z"
ingested: "2026-12-17T12:20:30Z"
authors:
  - "Xiaoyang Xu"
  - "Robert E. Tarjan"
---

# Efficiency of the Pairing Heap

## Abstract

> The pairing heap is a "self-adjusting" implementation of a heap (priority queue) that is widely
> used in practice for its simplicity and efficiency, but the exact amortized complexity of
> decrease-key has remained open for four decades. We prove an amortized bound of $O(\log\log n)$
> time per decrease-key, $O(\log n)$ time per delete-min, and $O(1)$ per insert/meld. Thus, with
> regard to Fredman's lower bound, the new upper bound is tight. We obtain our result by applying
> the recent analysis by Sinnamon and Tarjan of multipass pairing heaps to standard pairing heaps.
> Our main novelty is to organize heap items into groups. The links internal to a group retain the
> local structure needed for the multipass analysis. Links that violate this structure, including
> the relevant links done by assembly passes, occur across group boundaries and are charged
> separately. This grouping lets us apply the multipass potential argument locally, while
> isolating the additional cost introduced by the assembly pass of standard pairing heaps.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

