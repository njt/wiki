---
url: https://github.com/lsgrep/engineering-playbooks/blob/main/playbooks/engineering-review-lenses.md
title: "Engineering Review Lenses"
author: lsgrep (engineering-playbooks repo)
date_fetched: 2026-12-29
date_published: unknown
topics:
  - software-engineering-craft
  - ai-code-review
---

A structured review playbook built around named "lenses" — each a core question, what it catches, a probe (the cheapest discriminating test), false positives, and a decision rule. Rather than a checklist of code smells, it is a method: bound the review, write the invariant, pick one or two lenses aimed at the riskiest assumption, run a cheap probe, check both directions (can the probe catch a known failure, and does the suspected failure vanish when a guard exists?), then decide and stop.

The playbook organises work into review modes (pull request, architecture, performance, simplification, reliability, migration, design, and — notably — a dedicated *Agent* mode), each with starting lenses and the evidence needed to finish. Evidence is graded: *Measured* (you observed it, with a reproducible command), *Traced* (a reachable path with specific lines), or *Suspected* (name the check that would settle it). Severity is explicitly recalibrated for an agent-generated world: since agents produce code at near-zero cost while comprehension and recovery remain finite, "unnecessary wrappers, speculative flags or tangled abstractions" are not low-priority cleanup — bloat frozen into a public API, stored schema or wire format is P0, and generated ceremony for a small job is P1 even in private modules.

Findings are gated in order — compactness first ("should this exist?"), then irreversible harm (data loss, authority leaks), then contracts/lifecycles/verification, and only then throughput and scale — on the argument that you should never spend review budget tuning scaffolding that should be deleted. The lens catalogue itself is a dense catalogue of distilled principles (Chesterton's Fence, Hyrum's Law, idempotency, single source of truth, metastable failure, backpressure, Little's Law, USE Method, confused deputy, toxic data…) each grounded in real incidents: Knight Capital's dead flag, GitLab's 2017 backup failure, the CrowdStrike/Cloudflare config-deploy outages, CircleCI's 2022 token compromise, the October 2025 AWS DNS/DynamoDB incident, Debian's 2008 OpenSSL entropy bug.
