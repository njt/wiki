---
url: https://github.com/recursiveascent/pqc
title: "pqc — Post-Quantum Readiness Audit CLI"
author: recursiveascent
date_fetched: 2026-12-03
date_published: 2026-11-30
topics:
  - security-and-sandboxing
  - coding-agents-and-frameworks
---

`pqc` is a local-first, read-only Rust CLI (v0.1.0, ~10k lines across two crates) that audits machines and named network endpoints for post-quantum cryptography readiness against the December 2026 NSA advisory (PP-26-4956) and CNSA 2.0. It inspects OpenSSH state, X.509 certificates and trust stores, `age`/`sops` identities, WireGuard/Tailscale configs, and nginx/Caddy/HAProxy/Apache TLS configuration, and it actively probes explicitly-named SSH/TLS hosts using protocol handshakes only — no sweeps, no wildcards, no credential use.

Its architecture separates collection from evaluation: collectors gather facts with explicit coverage gaps into an immutable SQLite snapshot; a pure, offline evaluator then scores that snapshot under one of three policy profiles (`IMMEDIATE_HYBRID`, `CNSA_2_0_STRICT`, `STOPGAP_NO_256_ECC`). The policy itself is a data file (`policy/v1/bundle.json`) embedded in the binary, with each rule mapped across all three profiles and citing its sources.

What makes it distinctive is the agent-facing surface: versioned canonical JSON envelopes, well-defined exit codes (0 pass, 3 findings, 4 partial coverage, 6 retryable lock), `pqc prompt` for copy-paste remediation prompts, and `pqc packet` — a remediation packet built exclusively from trusted templates and catalog ids, with remote banners, cert subject strings, and key comments stripped out to be prompt-injection-safe. An embedded agent skill (`pqc skill` → `skills/pqc/SKILL.md`) documents the audit-and-verify loop for coding agents, including invariants like weakest-anchor (a weak key left in `authorized_keys` keeps the whole set failing) and "unobserved is not resolved" in diffs. Repeatable inventories, expiring operator decisions with optimistic concurrency, and snapshot diffs make it a migration tracker rather than a one-shot scanner.
