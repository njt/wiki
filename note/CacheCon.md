# CacheCon

The website of CacheCon, a first-year one-day infosec conference in Fort Collins, Colorado (April 23, 2027), reads less like an event announcement than a design document for what a hacker conference should be: privacy-forward to the point of structural refusal (no badge data, no lead lists, no app, no analytics), skill-forward to the point of demanding demos over slides, and deliberately engineered so that a room of strangers actually meets.

---

## What It Is

Memory corruption, protocol abuse, malware, hardware, radio, practical privacy — "no AI talk, that is all slides." One main room, nothing gated, keynotes from Joseph Menn and Jason Haddix, an all-day hands-on room called the Island of Misfit Toys, and a band at the end. Tickets priced at cost, free tickets on request.

## Key Quotes

> "An all white, all male lineup is a failure condition here rather than a disappointment, and if that is what this turns into, it does not happen."

Diversity stated as a circuit breaker, not an aspiration — with the second half of the mechanism promised in the CFP.

> "Nothing on your badge can be scanned. No chip, no barcode, no QR... Nobody can scan you because there is nothing on you to scan."

Privacy done by removal of the attack surface, not by policy around it. The same move recurs everywhere: no lead lists because no names are collected, no analytics because the site is static HTML, no app because a web page and a sheet of paper don't need a push token.

> "Consent is a conversation, not a colored lanyard."

The sharpest line on the site — the lanyard-colour system that most conferences use for photo consent is rejected as a substitute for actually asking.

> "Four people who already know each other, standing in a ring with their backs out, is not networking. Leave a gap in the circle."

The best example of the site's habit of naming a universal conference experience as a design failure. The mechanism behind it: staff and volunteers have, as an explicit second job, spotting the person standing alone and fixing it — "If you came alone, knew nobody, and went home having met nobody, we failed."

> "There is no longer document behind it."

The Leave No Trace seven principles mapped onto data practice *are* the privacy policy: no name collected at all, one-year retention justified concretely (late CPE claims), nothing "archived or anonymized and kept for analysis."

> "No cloud account, no work email and no leaderboard that follows you home."

Even the CTF refuses the standard instrumentation.

> "Sponsors are told all of this in writing before they are allowed to pay us."

The commercial model is honest about being adversarial to the sponsor-lead-pipeline: sponsors get a table, a sign, and whoever walks up.

## Key Themes

- #concept — privacy as architecture: refusing collection beats governing it. The badge, the ticket, the form and the web server are all designed so there is nothing to leak.
- #concept — conference as engineered social space: scheduled fifteen-minute post-talk gaps, forced-mingle room design, the /dev/urandom vendor-honesty session drawn from a hat so no one picks the targets.
- #tool — the hacker ethic, old sense: "not a job title, not a certification, and definitely not a market segment." Amateurs welcome at cost or gratis.
- #pattern — anti-vendor theatre as content: "no product demos," "no compliance theater," "no maturity models" as the description of the AppSec track.

## Analysis

This is the rare conference site where the constraints are the product. Most event privacy policies describe what an organisation does with data it has already decided to collect; CacheCon removes the collection points one by one and calls the removal the policy. That it goes further and writes the *enforcement mechanism into public view* — "if we break one of these, hold us to it in public. That is the only enforcement mechanism that has ever worked" — is a governance idea worth stealing well beyond conferences.

It is also refreshingly specific about what it refuses: the badge-scan/lead-list/sponsor-intro pipeline, the conference app's push tokens, the scavenger-hunt-as-booth-visit-tracker. The /dev/urandom session (random vendor drawn from a hat, doors shut, no recording, the room says what it actually experienced) is a genuinely novel format for the vendor-honesty problem, and the honest admission that villages-with-badges let you stay inside your own expertise is correct — the one-room Island of Misfit Toys is a real design answer, not just a budget constraint dressed up.

The limitations are the ones any first-year conference has: everything except the principles is TBA, the band "is a hope rather than a promise," and whether an anti-instrumentation ethos can survive contact with sponsors paying at all is the test the site itself flags. But as a statement of what the medium of "technical conference" could be if it were designed rather than inherited, this is one of the most thoughtful documents of its kind.

## Relations

- [[Kernel Recipes 2026 — Security in the LLM Age]] shares the practitioner-first, no-vendor-theatre ethos — but where Kernel Recipes documents the grinding reality of receiving AI-generated security noise, CacheCon simply bans the AI talk outright ("no AI talk, that is all slides"), a blunter answer to the same weariness.
- [[Security Is Hard, Y'all]] complicates CacheCon's confidence: Eric Lawrence shows how even legitimate security UX produces phishing-shaped signals, a reminder that "practical privacy" as a taught skill runs on infrastructure nobody fully controls.
- [[Agent Skills for Security Testing]] is the agentic mirror image of CacheCon's hands-on ethos — distilling HackerOne bug-bounty craft into agent-loadable skills — which makes CacheCon's "no AI talk" line read as a deliberate cultural boundary rather than technophobia.
- [[Cybersecurity Is Proof of Work Now]] argues security credibility now comes from demonstrated work; CacheCon's "show the work" rule (demos, repos, capture files required, slides optional) is that thesis instantiated as conference policy.

---
*Sources: [[raw/cachecon-com]], [[summary/cachecon-com]]*
*Last updated: 2026-12-01*
