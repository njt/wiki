---
url: https://lethain.com/security-strategy/
title: "Approaching security as risks accelerate"
author: Will Larson (lethain)
date_fetched: 2026-12-13
date_published: 2026-12 (recent; references the NSA advisory and 2026 tooling)
topics:
  - security-and-sandboxing
  - agent-coding-workflow
---

Will Larson lays out the security strategy Imprint is running as AI makes attackers faster, cheaper, and more numerous. His diagnosis: attackers have crossed a capability threshold (he cites abliterated models), they're shifting pressure to low-value targets because the big ones are saturated, the cryptographic mathematics underpinning defenses is itself in flux (the NSA advisory), and yet defenders still hold the structural advantages — more capital, more context, and only one company to defend.

The response is a policy-plus-operations stack: standardize on well-connected security vendors, give your security harness complete context over your infrastructure (his example: moving Cloudflare config into Terraform so scanners see everything), automate detection/triage/ticketing into a centralized bucket, auto-draft initial resolutions, and — the core move — automatically cluster findings into categories that experienced engineers then *design out* permanently, in Ousterhout's sense of "defining errors out of existence." A weekly human review keeps the pipeline unblocked.

The worked example is a two-week side project: typed sensitive values (`string.SSN`, `string.PAN`) with redaction-aware loggers, migrated across the whole codebase in under 200 PRs — possible only because Imprint's centralized agent harness handled 100+ merge conflicts invisibly. He argues code review is the wrong place to enforce these constraints (unreliable, and it couples categorical fixes with feature changes); deterministic lints and type-level design are the right place. New problem classes (like post-quantum crypto) become just another category to design out.
