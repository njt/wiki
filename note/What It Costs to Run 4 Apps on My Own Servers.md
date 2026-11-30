# What It Costs to Run 4 Apps on My Own Servers

Akash Rajpurohit's itemised account of running four real, revenue-producing SaaS products on one self-managed server: ~$45/month all-in versus $360–$960 on managed platforms, with the full list of what that markup buys (backups, deploys, security, monitoring) and how he covers each himself — plus a candid failure log of what broke and when you shouldn't do this.

---

## Key quotes

> "Until you've restored a backup, you don't have backups. You have files."

The best line in the piece, and the one most self-hosters skip. His proof wasn't a drill but a real migration: he rebuilt the new server entirely from off-site restores rather than copying disks. That's the difference between having a backup plan and having a tested one.

> "The entire server, from users and firewall rules to Postgres settings, backup schedules and monitoring agents, lives as Ansible code in a git repo. I started doing this for my homelab years ago, and it's the best habit I ever picked up."

Infrastructure-as-code is what converts a solo operation from fragile to recoverable: a dead box is an hour, not a week of archaeology. Notably the habit came from the homelab — hobby practice paying for itself in production.

> "It never ran. ... Nothing was broken, so nothing alerted. Queries were just slower than they should have been, quietly, everywhere."

The scariest story: a Postgres tuning step silently never applied, so every database ran on laptop defaults (`random_page_cost = 4.0` for NVMe) for months. No error, no alert — just uniformly degraded performance. His fix is the right pattern: the setup now reads back the running values and complains if they don't match. Verify applied state, not intent.

> "So stay on managed hosting if: your bill is small, and moving would save less than your time is worth."

The rare honesty in a post that is, at bottom, a sales pitch (he sells the migration as a service, from $2,500). He names the actual trade — someone must own the hour per month — rather than pretending self-hosting is universally right.

## Themes

#concept — the managed-hosting markup is real work, not rent; you pay a platform or you become the platform
#pattern — verify applied configuration, not just the presence of the automation
#tool — wal-g, Kamal, Ansible, Tailscale, Cloudflare: boring tools composed carefully
#concept — one server as a deliberate, reversible choice with a documented scaling path

## Analysis

This post is strongest where it refuses to be a victory lap. The failure log is the actual content: the silent tuning step, the shared-proxy blast radius, the deploy that blocked all deploys. Each one is a textbook microcosm of what the managed-platform markup actually buys — and each has a named countermeasure, which is what distinguishes competent self-hosting from winging it. The proxy-restart story is the honest cost of the architecture that makes $45 possible: the same shared proxy that amortises one box across four apps concentrates every customer's outage into one point.

The economics deserve a skeptical read, though. $45/month against $360–$960 compares his time at zero. His own framing concedes this ("someone has to own that hour"), and the weeks of setup are amortised away entirely. The honest comparison for a team with billable engineers is closer than the headline suggests — which is exactly why he sells the migration as a service and prices it at $2,500. The post is the top of his funnel, and it's a well-built funnel: the checklist, the runbook, the free production-readiness quiz.

Still, the core claim survives scrutiny: for a solo operator with the skills already, most small-SaaS managed bills are paying for headroom that never gets used, and the discipline described here (tested restores, read-back config verification, runbooks) is the same discipline managed platforms sell. The insight generalises far beyond hosting: the cheaper your generation of systems gets, the more your floor is set by operations you can actually verify.

## Related pages

- [[Self-Hosted Sandboxed Agentic Software Factory]] — Jake Saunders' homelab factory and this post are the same movement from opposite ends: one self-hosts to give agents a cheap playground, the other to keep revenue products off managed markup; both lean on boring tools and no-fancy-steps discipline.
- [[Unit Economics of AI Software]] — Rajpurohit's $45 vs $360 is hosting unit economics laid bare; that page's framing of per-unit cost versus platform markup sharpens the same argument at the compute layer.
- [[The GUS Stack — Go, Unix, SQLite]] — Zoschke's "boring, training-data-dense stack" thesis and Rajpurohit's Kamal/Ansible/Postgres choices both argue that unglamorous, well-documented technology is the cheapest to operate and to reason about.

---
*Sources: [[raw/what-it-costs-to-run-4-apps-on-my-own-servers]], [[summary/what-it-costs-to-run-4-apps-on-my-own-servers]]*
*Last updated: 2026-12-01*
