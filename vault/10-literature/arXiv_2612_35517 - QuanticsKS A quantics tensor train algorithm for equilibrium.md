---
aliases: ["QuanticsKS: A quantics tensor train algorithm for equilibrium and time-dependent density functional theory calculations"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.35517"
url: "http://arxiv.org/abs/2612.35517v1"
published: "2026-12-21T18:59:22Z"
ingested: "2026-12-22T13:28:21Z"
authors:
  - "Luochen Kuang"
  - "Jiyu Chen"
---

# QuanticsKS: A quantics tensor train algorithm for equilibrium and time-dependent density functional theory calculations

## Abstract

> We develop QuanticsKS, an efficient algorithm solving the equilibrium and time-dependent Kohn--
> Sham equations for self-consistent density functional theory (DFT) calculations. QuanticsKS
> extends the application of quantics tensor trains and quantics tensor cross interpolation from
> the compression of correlation functions in lattice models to the adaptive learning of the
> efficient representation of Kohn--Sham orbitals and Hamiltonians. Our algorithm reduces orbital
> storage by more than a factor of 500 in a hydrogen chain with 100 atoms on a grid of over four
> million points and by a factor of $\sim$15 in monolayer graphene. The total-energy difference of
> monolayer graphene is below $10^{-5}$~eV per unit cell, and the estimated orbital infidelities
> relative to Octopus are of order $10^{-9}$. For the hydrogen chain on the finest grid,
> QuanticsKS reaches self-consistency in about one-third of the time required by the dense-grid
> solver and uses over 90\% less peak memory. We also simulate an $\mathrm{H}_2$ molecule under
> weak perturbations, obtaining a linear absorption spectrum with an error of order $10^{-6}$
> compared to Octopus and reproducing its high-harmonic generation spectrum under strong driving.
> These results motivate extending QuanticsKS to larger supercells and combining the compressed
> Kohn--Sham orbitals with correlation functions to treat electron correlation beyond standard DFT
> in equilibrium and real time.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

