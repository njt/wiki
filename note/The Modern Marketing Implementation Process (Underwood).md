# The Modern Marketing Implementation Process (Underwood)

Chris Underwood's essay on what installing a marketing or analytics tag should look like in 2026: a legally-mandated gauntlet of risk assessments, third-party vendor reviews, data processing agreements, consent management, privacy controls and security programs that turns an afternoon's work from the 2010s into a multi-month, multi-stakeholder process — with cyber-insurance eligibility as the quiet pragmatic stake.

---

The piece is framed as nostalgia inverted: digital analytics used to be "easy", and now the same task sits under a decade of privacy law. Underwood walks the lifecycle in order — risk assessment before any data collection, procurement with documented third-party risk management *before* contracting, then implementation, then annual (and event-driven) vendor review. The details are US-centric but specific: California requires C-level executive attestation to the State from 2028 for both the risk-assessment and security-program processes; Delaware defines the minimum third-party assessment; Minnesota explicitly requires a data inventory. AI features pull in additional obligations like model bias testing.

## Key quotes

> "it can be *very tempting* to just grab a pixel off the internet and install it – this should be avoided as it exposes the business to immense legal risk."

The whole essay in one sentence. The tag manager's copy-paste snippet is the seduction; everything after it — DPAs, consent gates, inventories — is the reckoning. It's the marketing-analytics equivalent of "it works on my machine": technically true, legally irrelevant.

> "Having a working consent manager is one of the easiest to check things that may indicate the company is not in compliance."

Underwood keeps returning to what's *checkable*: consent managers, Global Privacy Control signals, privacy notices. Enforcement bodies audit the easy-to-verify surface first. That's a design principle hiding in a compliance essay — build for the auditor's path of least resistance, because that's the path they will take.

> "Content Security Policy and Subresource Integrity work to protect against supply chain attacks from the vendor being compromised (such as recently happened to Optimizely)."

The most engineer-flavoured passage: your marketing pixel is third-party code running on your page, so the vendor's compromise is your breach. The Optimizely mention is the concrete hook.

> "it took me over four pages to describe this process at a **high level**"

Honest accounting. The essay's real thesis is that the *unit of work* for shipping a vendor integration has changed — code is now the smallest part of it.

## Themes

#concept #pattern #comparison

- **Compliance as pre-implementation artifact** — risk assessments, DPAs and inventories precede code, echoing spec-before-code arguments.
- **Third-party code as attack surface** — CSP, SRI and supply-chain framing.
- **Checkability** — regulators audit what's easy to verify; so should reviewers.
- **Insurance as silent enforcer** — cyber-insurance baselines may move compliance faster than laws do.

## Analysis

This is not an essay about coding agents, and that's precisely its value in this wiki: it documents a domain where the *process around* the artifact dwarfs the artifact, which is the same inversion the agentic-engineering sources describe from the other direction. When generation becomes nearly free, everything that surrounds it — assessment, contracting, verification, auditability — is what's left. Underwood's process is what that looks like in a heavily regulated corner of shipping, and it is unglamorous, document-heavy, and signed by executives rather than written in markdown.

Two honest criticisms. First, the essay is US-state-law tourist-guide territory: comprehensive but listing-heavy, and it will age as fast as the statutes it cites — the 2028 California attestation dates are the pieces most likely to still be standing. Second, it never engages with automation. A process this document-heavy — questionnaires, inventories, attestations, suppression lists — is exactly the kind of work agents will be pointed at next, and the essay neither fears nor invites that. Someone will build the compliance-skill version of this checklist, and it will inherit this essay's structure.

## Relation to the wiki

- [[Supply Chain Security for Software Developers]] — this source gives that page's abstract supply-chain advice a concrete consumer-facing instance: the vendor pixel as third-party code running in your users' browsers, defended with CSP and Subresource Integrity after Optimizely's compromise.
- [[NIST AI RMF Core (2023)]] — both argue risk assessment must precede deployment; Underwood extends the pattern from AI systems to the far more mundane case of an analytics tag, showing the "assess before you ship" norm has spread well beyond AI.
- [[Ship Safe]] — that page's ship-gate discipline for AI features finds a legal mirror here: Underwood's gates (consent verified, notice live, contract signed) are release criteria enforced by regulators rather than by engineering culture.

---
*Sources: [[raw/the-modern-marketing-implementation-process]], [[summary/the-modern-marketing-implementation-process]]*
*Last updated: 2026-12-06*
