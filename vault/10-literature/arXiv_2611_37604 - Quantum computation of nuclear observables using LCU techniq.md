---
aliases: ["Quantum computation of nuclear observables using LCU techniques"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2611.37604"
url: "http://arxiv.org/abs/2611.37604v1"
published: "2026-11-27T15:25:45Z"
ingested: "2026-11-30T18:19:04Z"
authors:
  - "Rohit M. Shinde"
  - "Chandan Sarma"
  - "Praveen C. Srivastava"
---

# Quantum computation of nuclear observables using LCU techniques

## Abstract

> We present a quantum computing framework for calculating the reduced matrix elements of the
> electric quadrupole ($\mathcal{M}_{E2}$) and magnetic dipole ($\mathcal{M}_{M1}$) moments within
> the nuclear shell model. The operators are expanded as weighted sums of Pauli strings, and their
> expectation values are obtained using the Hadamard test of linear combination of unitaries
> (HoLCU); this method combines the linear combination of unitaries (LCU) with a Hadamard test.
> HoLCU requires a single circuit and the measurement of a single qubit, without post-selection on
> the ancilla register. The state-preparation part of the LCU uses the Grover--Rudolph algorithm,
> decomposed with the Möttönen decomposition, and the selection part uses unary iteration, so that
> all multi-controlled gates are replaced by 1- and 2-qubit gates. This comes at the cost of a few
> auxiliary qubits, but it reduces the circuit depth and the number of 2-qubit gates by up to two
> orders of magnitude. We use this method to evaluate the reduced matrix elements for two lighter
> two-nucleon systems: $^6$He and $^{18}$O. We further use another method, HoLCU-div, primarily
> for the noisy simulations of $^{18}$O, in which the circuit size is reduced by grouping Pauli
> strings with the same weights, but it requires running multiple quantum circuits. We apply these
> methods to the first excited state ($2^+$) of these two nuclei, obtained by following a
> variational quantum eigensolver (VQE) method. After initial testing with a noiseless simulator,
> the circuits were executed on a noisy simulator (\texttt{FakeFez}) followed by error-mitigation
> techniques including zero-noise extrapolation (ZNE) and readout-error mitigation (REM). Finally,
> we executed the $^6$He circuits for both observables on IBM hardware (\textit{ibm\_fez})
> followed by error mitigation techniques.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

