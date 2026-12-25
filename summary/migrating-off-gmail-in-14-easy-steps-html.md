---
url: https://leahneukirchen.org/blog/archive/2026/12/migrating-off-gmail-in-14-easy-steps.html
title: "Migrating off Gmail in 14 easy steps"
author: Leah Neukirchen
date_fetched: 2026-12-25
date_published: 2026-12 (updated 2026-12-24)
topics:
  - personal-agents
  - developer-tools
---

Leah Neukirchen, a Gmail user since the 2004 beta, documents a full migration to mailbox.org after Google announced (November 2026) it would deprecate sending mail via foreign SMTP servers — the one feature that made Gmail usable as the backend for her `leah@vuxu.org` identity. (A 2026-12-24 update notes Gmail reversed the decision, but she'd already migrated and sees no reason to return.)

Her requirements were deliberately narrow — good IMAP and IPv6 on the MX — which left almost nothing: Gmail or mailbox.org. She picked mailbox.org (3€/month, 20 GB, technically capable operators) despite a mediocre webmailer, because her real mail workflow is Unix-side: Maildir on the laptop, mblaze and a local Dovecot feeding Gnus. The migration's core was swapping `offlineimap` for the faster C-based `mbsync` and Gmail's IMAP for mailbox.org's.

The technical heart of the post is a digression on IMAP UID semantics: `mbsync` builds a bijection between server and local UIDs, and on first sync it assigns fresh consecutive UIDs, breaking the delivery-order implicit in `offlineimap`'s stored UIDs. Neukirchen wrote a small patch to `mbsync` — needed only for the import step — to preserve existing UIDs.

The result is a 14-step runbook (lower DNS TTLs, export Gmail filters to Sieve via `gmail-to-sieve`, quiesce Postfix, final sync, patched import of 430k mails / ~12 GB in under 2 hours, new MX/DKIM/DMARC, Gmail forwarding for the legacy address, retarget the local OpenSMTPd relay). Sync dropped from ~40s to ~4s; the murky Postfix/PostSRSd forwarding-into-Gmail setup was deleted. Remaining rough edges: bad webmail search and no automatic saving of sent mail.
