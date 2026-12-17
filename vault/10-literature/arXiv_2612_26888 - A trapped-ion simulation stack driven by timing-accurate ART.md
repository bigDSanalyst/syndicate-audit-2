---
aliases: ["A trapped-ion simulation stack driven by timing-accurate ARTIQ emulation"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.26888"
url: "http://arxiv.org/abs/2612.26888v1"
published: "2026-12-16T16:23:04Z"
ingested: "2026-12-17T12:20:27Z"
authors:
  - "Duanyang Wang"
  - "Lu Qi"
  - "Yuanheng Xie"
  - "Norbert M. Linke"
  - "Kenneth R. Brown"
---

# A trapped-ion simulation stack driven by timing-accurate ARTIQ emulation

## Abstract

> Predicting the behavior of a trapped-ion quantum processor requires modeling not only the atomic
> dynamics, but also the timing and internal state evolution of the control system. While ARTIQ
> (Advanced Real-Time Infrastructure for Quantum physics) is a widely used control system,
> existing simulators of its programs treat control sequences functionally and omit real-time
> device-level states that can alter the fields delivered to the ions. Here, we present a
> hardware-accurate trapped-ion simulation stack that combines cycle-level emulation of compiled
> ARTIQ control programs with reusable physical models parameterized by independent apparatus
> calibrations. We validate this framework against hardware logic records and the signals from a
> single $^{171}$Yb$^{+}$ ion, reproducing Ramsey phase shifts across synthesizer frequency steps
> and resets, multilevel off-resonant light shifts, coherent rotation errors, and photon-count
> statistics in measurement-based feedback loops. We extend this program to sequence design on a
> simulated $^{40}$Ca$^{+}$ system, by using a detailed description of joint internal-motional
> gate dynamics to diagnose and compensate coherent light-shift errors in a Mølmer-Sørensen gate
> and simulate a complete seven-qubit Steane code error-correction round. We show that control
> decoherence channels and shelving errors dominate the logical failure probability over
> entangling-gate infidelities, and that a stochastic Pauli approximation underestimates the cost
> of omitting the program's phase corrections. Finally, by deploying large-language-model agents
> on the stack, we demonstrate a workflow for parallel, hardware-free experimental development and
> protocol verification.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

