---
url: https://cunderwood.dev/2026/12/06/the-modern-marketing-implementation-process/
title: "The Modern Marketing Implementation Process"
author: Chris Underwood
date_fetched: 2026-12-06
date_published: 2026-12-06
topics:
  - software-engineering-craft
  - security-and-sandboxing
---

Chris Underwood's essay argues that installing something as mundane as a marketing or analytics tag has become a heavyweight, legally-driven process — a far cry from the "slap a GA tag on the site" era of the early 2010s. The process he lays out is sequenced before any code is written: a documented risk assessment (with California requiring C-level attestation to the State from 2028), then procurement with a third-party risk assessment of the vendor and a data processing agreement signed before any data flows.

Only after the paperwork comes implementation, and even that is dominated by compliance mechanics: consent management that gates whether the vendor's tag fires at all, Global Privacy Control handling, client-vs-server tagging trade-offs, data mapping inventories, a security program (IAM, secrets management, CSP and Subresource Integrity to blunt supply-chain attacks like the recent Optimizely compromise, encryption calibrated against 50+ breach-notification laws), DSAR fulfilment, data-broker suppression lists, and privacy notices that must go live in lockstep with the tag.

Underwood's conclusion is blunt: it took him four pages to describe the process *at a high level*, so a vendor pixel that used to take hours can now take months as stakeholder count grows. The payoff is regulatory protection, consumer trust, reduced fine exposure, and — quietly the most pragmatic point in the piece — keeping cyber insurance claims payable, since insurers deny payouts when vendors can't meet documented baselines.
