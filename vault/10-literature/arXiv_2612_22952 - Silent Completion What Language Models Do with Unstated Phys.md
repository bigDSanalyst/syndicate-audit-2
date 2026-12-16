---
aliases: ["Silent Completion: What Language Models Do with Unstated Physical Premises"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.22952"
url: "http://arxiv.org/abs/2612.22952v1"
published: "2026-12-14T18:59:13Z"
ingested: "2026-12-16T01:53:14Z"
authors:
  - "Arkan Kautsar"
  - "Shibo Jin"
---

# Silent Completion: What Language Models Do with Unstated Physical Premises

## Abstract

> Physics problems often leave standard idealisations unstated, such as a frictionless ramp or a
> uniform rod, and a solver can match the reference key simply by filling in the usual convention.
> Final-answer grading cannot see that choice. We study this silent completion across four
> frontier language models by pairing each physics problem with two single-edit versions: one that
> deletes a physical premise and one that injects a physical contradiction. Across all four
> models, solvers catch nearly every contradiction yet leave deleted premises largely unflagged,
> even on open gaps that textbook conventions do not settle. Asking solvers to compare two
> explicit readings restores gap flagging without raising false alarms, and flagging drops away
> when the alternative reading does not change the physical answer. Asking models to state their
> assumptions before solving has a different effect: it makes the adopted premise visible in
> worked solutions far more often, yet raises false alarms on intact problems and does not improve
> gap detection. Recording assumption disclosure and gap flags alongside accuracy lets physics
> benchmarks see which physical choices a model makes, instead of grading only whether it shares
> an unstated convention.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

