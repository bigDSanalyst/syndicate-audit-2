---
aliases: ["What Dating Apps Show About Us: A Sociotechnical Measurement Study of Security and Privacy Weaknesses in Android Dating Applications"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.07974"
url: "http://arxiv.org/abs/2612.07974v1"
published: "2026-12-04T18:58:17Z"
ingested: "2026-12-07T18:25:05Z"
authors:
  - "Ayush Daga"
  - "Laraib Asif"
  - "Sanchari Das"
---

# What Dating Apps Show About Us: A Sociotechnical Measurement Study of Security and Privacy Weaknesses in Android Dating Applications

## Abstract

> Dating applications process highly sensitive personal data, including location, relationship
> intent, sexual orientation, and intimate communications, whose exposure can lead to documented
> real-world harms such as stalking, coercion, outing, and reputational damage. We present a
> measurement study of 127 Android dating applications, each with at least one million downloads,
> using an automated MobSF-based static analysis pipeline. We examine four dimensions of risk:
> permission declarations, manifest-level misconfigurations, cryptographic weaknesses, and third-
> party tracker integration. Across the corpus, we identified 964 permission declarations spanning
> three protection-level categories, of which 915 were classified as dangerous-level under our
> Android-based classification, with a mean of 7.20 and a median of 7 dangerous-level permissions
> per application. We also identified 708 exported-activity instances, 7 applications permitting
> cleartext traffic, and 12 applications using CBC encryption with PKCS padding. Applications
> contained an average of 2.06 trackers, with a median of zero, and most contained no MobSF-
> detected third-party tracker SDK. Applications with higher tracker counts declared fewer, not
> more, dangerous-level permissions ($ρ= -0.281$, $p = 0.001$, $n = 127$), a result inconsistent
> with a simple shared-SDK-integration explanation. We report findings from prior general-app
> tracking and dating-app studies, while noting that differences in samples, years, and analysis
> pipelines preclude direct statistical comparison. Overall, our findings characterize recurring
> security and privacy weaknesses in applications that process uniquely sensitive personal data
> and highlight opportunities for improved developer practices, platform review, and future user-
> centered research.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

