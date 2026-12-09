---
url: https://marcelouemura.dev/posts/when-coding-agents-change-their-own-rules/
title: "When coding agents start changing their own rules"
author: Marcelo Uemura
date_fetched: 2026-12-10
date_published: 2026-12
topics:
  - guardrails-and-feedback-loops
  - agent-coding-workflow
---

Marcelo Uemura runs a one-person lab (email triage, home infrastructure, purchases, code reviews) operated continuously by coding agents over a version-controlled markdown vault. Once agents generate clean refactors and rule edits faster than he can read diffs, safely evolving the system's own behavior — not automating execution — becomes the hard part.

He argues standard PR review breaks at agent speed for three reasons: volume trains rubber-stamping; some risk only appears in composition (two individually-safe PRs combine into an arbitrary-code-execution path); and time invalidates old approvals when the surrounding environment shifts. Git guardrails (branch protection, CODEOWNERS, policy-as-code) only go partway — CODEOWNERS can't recognize machine identities, merge-time checks can't restrict ambient read access, and static path rules can't track changing prose invariants. His attempt at a fix — a seven-row "decision card" agreed before code is written, checked by a blind reviewer against the raw diff — cuts diff noise but remains a static, merge-time specification that shifts rubber-stamping to design time.

The positive contributions: a **scope** model of context-bounded generalists (each unit owns bounded responsibilities, state, scripts), and a four-outcome contract every component returns — `OK`, `KNOWN:<code>`, `UNFORESEEN`, and the crucial `PROPOSE:scope`, where a callee attaches a structured scope-widening proposal (tagged `intent: bug-fix | drift`) for the parent to grant, relocate, or deny. This turns runtime exceptions into the evolutionary loop: scripts call scripts on the hot path, inference wakes only when reality breaks an assumption, and each resolved failure bundle becomes an offline regression test.

He also describes a **gradual formalization ladder** (prose → typed classifiers → deterministic code → decompilation back to prose), with a measured limit: pruning all prose once code exists fails. In an 18-question test, code+pruned-spec scored 8/8 on "how does this work" but 0/4 on "what is this supposed to do" — confidently misreading silence as "there is no rule". Regenerate "how" from code; keep invariants in prose until compiled into checks.

Finally, escalation economics: his attention is the tightest constraint, and the health metric is escalations trending down without rising regret. A question ledger with blind predictions (41% of 107 sampled questions were already settled by written rules) is to gate a graduation from *ask*, to *decide with post-hoc audit*, to *decide within rate caps* — with hard floors (control-plane widening, sensitive egress, irreversible actions) permanently retained. Four unsolved walls remain: ambient authority in flat checkouts, external agent identity, correlated drift on model upgrades, and tests that mask requirement drift.
