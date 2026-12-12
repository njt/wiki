# SI RMF 2.0 — NIST's Super Intelligence Risk Management Framework

The initial public draft of NIST SP 2400-101 updates the 2023 AI Risk Management Framework into the "Super Intelligence Risk Management Framework" (SI RMF 2.0), per a September 2026 Executive Order that renamed the whole domain from AI to SI. It keeps the four-function core — GOVERN, MAP, MEASURE, MANAGE — adds an OECD-derived lifecycle with TEVV at the centre, and reframes trustworthiness as a set of tradeoff-laden characteristics to be balanced against organizational risk tolerance. Comments close February 8, 2027.

---

## What it is

- **A rename with consequences.** The September 29, 2026 Executive Order directed agencies to update use of "artificial intelligence" to "super intelligence"; this document is the mandated successor to AI RMF 1.0. The mechanics are largely inherited — the same four functions, backwards-compatible crosswalks and profiles — but the framing has moved from "trustworthy AI" to risk management for systems with agency.
- **Voluntary and contextual.** It is emphatically not a compliance regime: characteristics apply "to varying degrees based on the specific use case, risk tolerance, and deployment environment."
- **Built in the open, partly by AI.** A disclosure notes the document "was created with the assistance of Google Gemini (various versions)" for brainstorming, critique, and wording, with authors verifying all content.

## Key quotes

> "SI risk cannot be evaluated in the abstract – it requires a contextual understanding of an SI system's use including domain … degree of autonomy (decision support, autonomous); and/or the SI actors who are involved."

The refusal to abstract is the framework's most defensible instinct. Risk scores without deployment context are theatre; this is the same lesson practitioners keep relearning with agent harnesses.

> "The application of traditional IT risk management approaches may not provide the necessary level of assurance (e.g., point-in-time system accreditation) to account for these dynamics."

A quiet bombshell for anyone running accreditation programs: point-in-time approval is admitted to be the wrong tool for systems whose behaviour drifts — which is precisely what continuous verification loops in this wiki argue.

> "Agentic SI systems may be designed with clear scope constraints, traceable logging, and comprehensive permission controls (e.g., identity management, least-privilege design) to prevent unauthorized decision-making."

The framework's concrete advice for agents collapses into the same triad practitioners converge on: scope, logging, least privilege — governance-grade language for what [[The Agent Access Model]] and [[NIST Design Tenets for Agentic Identity]] build operationally.

> "There is not yet a consensus on robust and verifiable metrics for measuring SI system risks in many deployment settings."

The honesty is refreshing but uncomfortable: the MEASURE function — the framework's whole evaluation spine — rests on metrics NIST concedes don't yet exist in reliable form.

## Key themes

#concept #tool #pattern

- **Governance as the cross-cutting function.** GOVERN is deliberately foundational: policies, roles, risk tolerance, third-party risk, incident response, decommissioning. The bet is that organizational structure, not technique, is the binding constraint.
- **TEVV as continuous spine.** Test, Evaluation, Verification and Validation sit at the centre of the lifecycle diagram, feeding both mid-course remediation and post-hoc risk management — an institutional analogue of the verification loops the software-factory sources here keep rediscovering.
- **Trustworthiness as tradeoffs, not checklist.** Accuracy vs. explainability, safety vs. utility; the framework explicitly wants organizations to prioritize rather than satisfy everything.
- **Named gaps.** Novel post-deployment risks, missing metrics, opaqueness, absent human baselines, third-party uncertainty — the draft reads as much as a research agenda as a framework.

## Opinionated take

The document is more interesting as a signal than as a text. Renaming the framework to "Super Intelligence" under executive order, while the body content stays recognisably the 2023 AI RMF with sharper agentic language, is a study in how governments absorb frontier-lab rhetoric into standard-setting vocabulary: the apocalyptic connotations of "superintelligence" are laundered into a voluntary enterprise-risk checklist. That is either prudent de-escalation or category error, depending on whether you think [[Superintelligence — The Idea That Eats Smart People]] correctly dismantled the Bostrom premises. Meanwhile the genuinely hard part — MEASURE — is where the draft is weakest, and it is candid about that. A framework that cannot tell you how to measure risk can still be useful for structuring accountability (who signed off, what was documented), which is arguably the GOVERN function's real product. Practitioners should read it as an accountability scaffold, not an assurance method.

The Gemini-assistance disclosure deserves more attention than it will get: NIST writing its own trustworthiness standard with a frontier model in the loop, under a "all content has been reviewed and verified by the authors" caveat, is a small live experiment in exactly the human-oversight-under-delegation problem that [[Oversight Degrades the Overseer]] describes.

## Related pages

- [[NIST AI RMF Core (2023)]] — the direct ancestor: this draft is its 2.0 successor, keeping the four-function loop and ~60 subcategories while re-anchoring them on agentic SI systems; the 2023 page's note that a revision was in progress is now answered.
- [[NIST Design Tenets for Agentic Identity]] — companion NIST work: SI RMF 2.0's GOVERN 2/3 and the secure-and-resilient section's "identity management, least-privilege design" language points straight at the tenets' attenuating delegation and zero standing privilege.
- [[Real-World Lessons from Agentic Authority Overreach]] — Thoughtworks translated agent containment into board-level governance; SI RMF 2.0 is the government-side counterpart of the same move, and its GOVERN subcategories (accountability of executive leadership, third-party contingency) fill out that framework's tiered-oversight vocabulary.
- [[Oversight Degrades the Overseer]] — the draft's reliance on human review roles (GOVERN 2–4, TEVV stakeholder input) is exactly the oversight apparatus the position paper argues erodes under delegation — including, now, in the framework's own authorship.

---
*Sources: [[raw/nist-sp-2400-101-ipd-pdf]], [[summary/nist-sp-2400-101-ipd-pdf]]*
*Last updated: 2026-12-13*
