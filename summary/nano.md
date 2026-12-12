---
url: https://github.com/nano-rs/nano
title: "nano — a self-hosted SIEM in Rust"
author: NanoSIEM Team (nano-rs)
date_fetched: 2026-12-13
date_published: 2026 (ongoing; v2.0.38)
topics:
  - databases-and-data
  - developer-tools
---

nano is an open-core, self-hosted SIEM (security information and event management system) written in Rust. It ingests security logs from firewalls, endpoints, cloud accounts and apps via Vector, normalises them to the OCSF schema, stores them in ClickHouse, and lets analysts query them with nPL — a short piped query language in the Splunk style (`class_uid=3002 activity_id=1 | stats count by src_endpoint.ip | where count > 10`). Scheduled detection rules turn matches into alerts.

Architecturally it is a multi-service Docker Compose stack: Vector (parsing) → ClickHouse (events) → `nano-api` on Postgres (rules, alerts, users, audit) plus `nano-search` (query execution and field stats) and `nano-jobs` (scheduled detections, Git sync), behind a React web UI and nginx. The Rust workspace splits into `nanosiem-core` (~470K lines — the bulk: query engine, detection scheduler, OCSF schema, parsers), `nanosiem-api` (HTTP layer), `nanosiem-search` (search service) and `nanosiem-api-lib`.

The technically interesting parts: a nom-based piped-query parser with hard DoS limits (max 25 pipe stages, max nesting depth 50, bounded boolean chains), a ClickHouse SQL generator that deliberately emits `hasToken()` to hit tokenbf_v1 bloom-filter indexes, ClickHouse materialised views for 10–30s real-time IOC detection, a distributed detection scheduler where API nodes compete for due rules via `SELECT FOR UPDATE SKIP LOCKED` instead of leader election, and a data-driven OCSF field-resolution registry (promoted dotted paths → physical columns, everything else → JSONPath against the raw event JSON).

Unusually for infrastructure software, it ships a coding-agent deployment skill: `skills/nano-deploy/SKILL.md` is a Claude Code/Codex skill that sizes, installs and operates the paid tier over SSH with strict safety rules (never print secrets, read-only preflight, per-step confirmation, never weaken security to pass a check).

Licensed AGPL-3.0-or-later with a commercial paid tier (HA, object storage, Kubernetes, air-gapped).
