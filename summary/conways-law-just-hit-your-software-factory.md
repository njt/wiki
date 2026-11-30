---
url: https://www.robert-glaser.de/conways-law-just-hit-your-software-factory/
title: "Conway's Law Just Hit Your Software Factory"
author: Robert Glaser
date_fetched: 2026-12-01
date_published: 2026-11
topics:
  - agent-coding-workflow
  - software-engineering-craft
---

Glaser argues that the "software factory" demo pattern — ticket in, coding agent, PR out — is too narrow a mental model, because it merely automates the handoffs and delays an organisation already has. CI/CD only ever centralised integration and deployment while craft stayed local; a factory moves parts of *every* role's work (product, design, compliance) into one shared system.

The core move: Conway's law applies to the factory itself, since it is a designed system. If only engineering builds it, the factory reproduces engineering's boundaries — product and design stay outside, submitting inputs and waiting for outputs, and existing silos get baked into tooling. Citing Stefan Tilkov's two-way constraint (fixed organisation limits architecture, and vice versa), Glaser argues the factory should be designed jointly by the whole product team, but scoped at product-team/domain level — not one central corporate factory. He adds a nice term: a good factory should have *terroir* — it should show where it came from, since runners are becoming interchangeable but a team's domain rules and product judgement are not.

The material itself changes rather than disappearing: designers stop fixing individual screens and start tightening design systems and automated checks, because agents stress-test loose guidelines harder than humans ever did. Glaser lands on "learning sociotechnical delivery system": lessons enter the repository as versioned, tested changes to rules, skills, and evals — improvement that is stepwise and human-driven, not recursive self-improvement.
