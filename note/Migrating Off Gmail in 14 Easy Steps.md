# Migrating Off Gmail in 14 Easy Steps

Leah Neukirchen's runbook for leaving Gmail after 22 years, triggered by Google's (later reverted) plan to drop foreign-SMTP sending: mailbox.org for IMAP, `offlineimap` replaced by a UID-preserving-patched `mbsync`, Gmail filters converted to Sieve, and a 14-step cutover with planned downtime for 430k mails.

---

## What happened

Neukirchen used Gmail since its 2004 beta, but as the backend for her own domain — `From: leah@vuxu.org` with replies sent through her own SMTP. When Google announced in November 2026 that sending via foreign SMTP would be removed in January 2027, that was the end:

> "I expected the writing on the wall already, as Google has a good track record of ruining all services they once were popular for."

The punchline is very 2026: on 2026-12-24 Gmail **reversed the decision** — but she had already planned and executed the migration, and "have no reason to go back now." A deprecation scare was enough to break two decades of lock-in even without the deprecation itself.

## The migration

Her requirements were ruthlessly minimal — real IMAP, IPv6 on the MX — and "made the list extremely short": Gmail or mailbox.org. She chose mailbox.org at 3€/month for 20 GB, explicitly tolerating a weak webmailer because her actual mail life is Unix-side: Maildir, mblaze, a local Dovecot serving Gnus.

The interesting engineering is IMAP semantics. `mbsync` computes a bijection between server and local UIDs, and on first sync assigns fresh consecutive UIDs — which destroys the delivery-order encoded in `offlineimap`'s stored UIDs and scrambles time-ordered views in Gnus. Her fix is a small import-only patch:

> "This patch is only necessary for the import step; after the UID mapping is created you can use the regular upstream `mbsync`."

The 14 steps themselves are a model of a boring, correct cutover: drop DNS TTLs the day before, quiesce Postfix, final `offlineimap` sync, backup the Maildir, patched import (430k mails, ~12 GB, under 2 hours on a 40mbit uplink), then MX/DKIM/DMARC, Gmail forwarding for stragglers, and finally re-point the local OpenSMTPd relay — keeping the old Gmail relay only for mail sent `From: ...@gmail.com`. "It would have been possible to do this without downtime, but mail is robust enough a few hours of downtime don't hurt."

## Payoffs and leftovers

Sync time fell from ~40s to ~4s, and an "ancient Postfix and PostSRSd" forwarding chain with no DKIM or DMARC was deleted outright. The honest residue: webmail search times out and has no stemming, and mailbox.org doesn't auto-save sent SMTP mail — "I'll probably investigate local search engines for this."

## Take

This is the best kind of infrastructure write-up: one person's real dependency graph, measured in UIDs and DNS TTLs, with a patch upstreamed rather than a workaround cherished. Two things stand out. First, the trigger was never actually pulled — Google blinked, and the migration happened anyway, which is the honest accounting of lock-in: you leave when the *credible threat* arrives, not when the feature dies. Second, the whole thing only works because her mail was never really "in Gmail" — it was in a Maildir that Gmail merely fed. Twenty years of keeping the data format local is what made the exit a two-hour import instead of an archaeology project. The cost was paid upfront, invisibly, for two decades.

## Related pages

- [[AI 'Prepping' for the Medium Term]] — Madhavapeddy's advice to own your digital identity (Fastmail, self-hosting) is exactly the posture this post enacts; this source strengthens it with a concrete, costed exit runbook and proof the switch can *improve* the daily workflow.
- [[A Home for Personal Context (Duncan Davidson)]] — Davidson argues the user-controlled repository is the trust boundary that matters; Neukirchen's Maildir is the twenty-year-old, pre-LLM version of that argument, complicating the framing by showing the hard part is the format and sync protocol, not the storage location.
- [[Google Workspace CLI]] — Both are about operating on a Google-hosted data plane from the outside; this source is the terminal case, where the outside access Google granted was withdrawn and the answer was to leave the platform entirely.

---
*Sources: [[raw/migrating-off-gmail-in-14-easy-steps-html]], [[summary/migrating-off-gmail-in-14-easy-steps-html]]*
*Last updated: 2026-12-25*
