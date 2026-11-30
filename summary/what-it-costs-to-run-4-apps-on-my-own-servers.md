---
url: https://akashrajpurohit.com/blog/what-it-costs-to-run-4-apps-on-my-own-servers/
title: "What It Costs to Run 4 Apps on My Own Servers"
author: Akash Rajpurohit
date_fetched: 2026-12-01
date_published: 2026-11-24
topics:
  - software-engineering-craft
  - ai-infrastructure-and-hardware
---

Akash Rajpurohit runs four real SaaS products (paying customers, background workers, scheduled jobs, real databases) on a single self-managed server for ~$45/month, versus $360–$960/month for the equivalent on managed platforms like Vercel/Render/Heroku. The bill: one 12-core/32GB/1TB NVMe box at $40, a few dollars of off-site backup storage, and free Cloudflare and uptime checks.

The gap is real but not free money: the post itemises everything a managed platform does for you and how he covers it himself — wal-g point-in-time recovery plus daily GPG-encrypted dumps to object storage, Kamal-based deploys with health-checked rollbacks, Tailscale-only SSH behind Cloudflare, a Grafana monitoring stack, and — the thing he'd keep above all — the entire server defined as Ansible code in git, so a dead box is rebuildable in about an hour.

The honesty is in the failure log: every database ran on stock Postgres defaults for months because a tuning step silently never ran (nothing alerted, queries were just quietly slow); one shared-proxy restart took all four apps down at once; a stuck deploy process blocked every subsequent deploy forever; and the real backup test was a full server migration restored from off-site backups. He closes with a scaling path (second server is one playbook run, Postgres streaming replication, apps lift to their own boxes) and a candid "when you shouldn't do this" section: stay on managed hosting if the bill is small or nobody can own the hourly maintenance.
