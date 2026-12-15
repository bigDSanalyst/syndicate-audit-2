---
aliases: ["SSTC: Towards a Fundamental Understanding of Sample-Specific and Sample-Agnostic Triggers in Backdoor Attacks"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.19015"
url: "http://arxiv.org/abs/2612.19015v1"
published: "2026-12-11T18:55:43Z"
ingested: "2026-12-15T00:29:24Z"
authors:
  - "Jianyao Yin"
  - "Luca Arnaboldi"
  - "Pascal Berrang"
  - "Mark Ryan"
---

# SSTC: Towards a Fundamental Understanding of Sample-Specific and Sample-Agnostic Triggers in Backdoor Attacks

## Abstract

> Existing backdoor attack evaluation paradigms primarily analyze the relationship among attack
> success rate, poisoning rate, and perturbation intensity, while largely overlooking the sample-
> specificity of triggers. Neglecting this factor can render comparisons between attacks
> incomplete and potentially misleading, since differences in input-dependent behavior which
> influence the learnability of backdoor attacks remain unaccounted for. In this paper, we argue
> that a principled metric for measuring sample-specificity is necessary to enable fair and
> comprehensive evaluation. We first establish a universal representation of the poison sample
> generation process and theoretically demonstrate that sample-specificity arises exclusively from
> its nonlinear components. Based on this structural insight, we propose a dual-model evaluation
> framework, termed Sample-Specific Trigger Complexity (SSTC), which quantifies sample-specificity
> and supports ordinal comparison across attacks. The SSTC evaluation framework can measure any
> valid poison sample generation process, including both white-box and black-box ones. It can also
> exclude all known confounding factors when performing the measurement, including linear
> transform complexity, trigger appearance, perturbation intensity, showing the SSTC evaluation
> framework being both universal and accurate. Theoretical analysis and empirical results support
> the discriminative capability of SSTC and its consistency with the proposed characterization. We
> therefore advocate the adoption of SSTC in future backdoor attack studies to provide a more
> complete and structurally grounded evaluation.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

