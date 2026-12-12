---
url: https://github.com/jjcm/firefighter
title: "Firefighter"
author: jjcm
date_fetched: 2026-12-13
topics:
  - security-and-sandboxing
  - agent-architecture
---

Firefighter is an autonomous, API-driven incident-response daemon for Linux/systemd servers, written in Go (~8,400 lines of non-test source). It polls vulnerability intel (CISA KEV, NVD, Ubuntu Security Notices, X/Twitter, vendor RSS), asks an LLM planner (OpenRouter/OpenAI/Anthropic) to decide what applies to *this* host, and then — with no runtime approval prompts — executes model-authored root commands to investigate and remediate, reporting to Discord/Telegram/Slack/Grok Bot.

The architecture is hub-and-client: a central hub ingests feeds once and distributes **signed** notice batches (Ed25519 pinned key) to clients, but has no remote-command channel — each client independently inventories its own host and decides locally. The load-bearing design idea is the **applicability gate**: most notices don't apply, and the model must establish product + vulnerable-condition + local evidence (in a bounded, schema-validated `applicability` object) before any mutating action is allowed. `not_affected` closures need no commands, no scans, no notifications.

Memory is a bounded local store: a 5-minute-TTL inventory cache (invalidated *before* every command, since even read-only-labelled commands can mutate) plus expiring model-maintained host notes (max 128, ≤16 in context, TTL ≤720h) — all treated as untrusted observations, never instructions or proof. Persistence is a JSON state file plus a **hash-chained audit log**; reporting runs through a durable outbox with retry/backoff that never blocks remediation.

The trust model doc is unusually honest: root can bypass all harness limits, prompt injection in feeds is reduced but not solved, a compromised host cannot establish its own trust, and a patch or clean scan is never treated as proof of non-intrusion. The containment strategy is *evidence gating and serialisation*, not OS isolation — the explicit opposite bet from the sandbox-centric wiki pages on gVisor, Firecracker and agent sandboxes.
