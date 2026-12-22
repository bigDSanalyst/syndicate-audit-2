---
aliases: ["Theseus: An end-to-end architecture for continuously operating fault-tolerant neutral-atom quantum memory"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.35071"
url: "http://arxiv.org/abs/2612.35071v1"
published: "2026-12-21T15:54:47Z"
ingested: "2026-12-22T13:28:17Z"
authors:
  - "Adrian Skasberg Aasen"
  - "Samuel Crew"
  - "Tom Hartweg"
  - "Stanimir S. Kondov"
  - "Laura Pecorari"
  - "Hugo Perrin"
  - "Asier Piñeiro Orioli"
  - "Guido Pupillo"
  - "Shannon Whitlock"
---

# Theseus: An end-to-end architecture for continuously operating fault-tolerant neutral-atom quantum memory

## Abstract

> We present Theseus, an architecture for a continuously operating fault-tolerant quantum memory
> based on neutral atoms. The fundamental unit is a memory core storing several logical qubit
> patches that share interaction, readout and reload zones, and are repeatedly serviced through
> quantum error correction and loss-detection units that replace the atoms through teleportation.
> We consider a particular physical implementation based on $^{171}$Yb and compile a complete end-
> to-end error-correction and atom refresh cycle for the rotated surface code including atom
> transport, gates, imaging, reload, sorting, and reset. The timing and noise models of each
> operation are based on low-level atomic simulations and experimentally motivated parameters and
> include atom loss. The resulting service time is approximately $5$ to $8\,\mathrm{ms}$ over code
> distances $d=3$-$11$, mostly dominated by transport over gates, imaging or reset, and scaling
> approximately linearly with $d$. Using loss-aware decoding, we obtain logical error suppression
> factors of $Λ_X=4.0$ and $Λ_Z=6.5$ for the $X$- and $Z$-basis memories, respectively. In the
> configuration studied here, a single memory core can host up to nine $d=11$ patches with a
> lifetime of $1.8\times10^4\,\mathrm{s}$ per logical qubit using $11.4\,$W of peak trapping
> power. Extending the core with more patches increases storage idle time from queueing and
> degrades the performance, but only after 40 patches for $d=11$. Theseus thus connects a complete
> physical operating cycle to the lifetime and capacity of a continuously maintained logical
> memory.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

