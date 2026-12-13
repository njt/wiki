---
url: https://spaf.cerias.purdue.edu/pers/Spafford-DontBlameTheAuditor-preprint.pdf
title: "Don't Blame the Auditor: Why the Vulnerability Flood Is 40 Years of Willful Technical Debt"
author: Eugene H. Spafford
date_fetched: 2026-12-14
date_published: 2026-11/12 (IEEE Security & Privacy, vol. 24 no. 6)
topics:
  - software-engineering-craft
  - security-and-sandboxing
---

Spafford's argument, in an essay for IEEE Security & Privacy, is that the 2026 flood of vulnerability disclosures — Microsoft patching 570 flaws in one July release, on the way to 950 by September; over 51,000 CVEs by mid-August — is not an AI crisis but an audit. AI tools found flaws that were already present, some for decades: a 1998 OpenBSD TCP-stack bug, seventeen years to find a FreeBSD NFS root hole, a glibc flaw from 2000 disclosed in 2024. "A census does not create a population."

He names the debt "willful": the industry kept the statistics (Microsoft's 70%-of-CVEs-are-memory-safety figure from 2019, CISA's 2023 written notice) and kept shipping. Hoare's 1980 Turing lecture on bounds checking, the C11 bounds-checking annex that died for lack of adopters, and Android's demonstrated 76%→24% memory-safety decline after moving new code to safe languages all anchor the case that the knowledge existed and the choice was economic. The defense — that deferring remediation was sound expected-value economics while discovery was expensive — carries an expiration date, and Spafford dates it: after 2024's public milestones, continuing the same practices is no longer a bet made in ignorance.

The costs land in labor and readiness rather than engineering: curl shutting its bug bounty under AI-generated "slop" reports, Apple barring AI-discovered reports from its program, the NVD retreating to prioritised enrichment, Air Force personnel locked out of machines by patch-tempo-driven quarantines. OT (industrial control) gets its own section: frozen code has a finite defect population, but operators cannot absorb a 570-fix month, and NERC CIP-007-6 requires evaluating patches without ever requiring installation.

Remedies: memory-safe languages and specification for new code, AI-assisted rewriting of legacy components (with the honest caveat that verifying a machine rewrite is an open problem), and procurement that reads patch history like an actuary reads loss experience — while warning via Campbell's Law that patch-count metrics invite gaming. The closing pressure is legal: liability disclaimers that financed the deferral are being written out of European law (the revised product liability directive, the Cyber Resilience Act), and "the evidence that would support a liability claim accumulates monthly in the vendors' own advisories."
