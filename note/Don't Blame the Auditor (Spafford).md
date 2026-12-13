# Don't Blame the Auditor (Spafford)

Eugene Spafford's IEEE Security & Privacy essay (Nov–Dec 2026) argues the 2026 vulnerability flood — 570 Microsoft fixes in one July release, 51,000+ CVEs by mid-August — is an *audit*, not a crisis: AI discovery tools are reading forty years of deferred maintenance, which he calls "willful technical debt." The remedy is engineering discipline and AI-assisted rewriting, not patching; and the liability disclaimers that made deferral affordable are eroding.

---

## The argument in one line

Cheap discovery did not create the defects; it revealed them. "A census does not create a population." The scandal is not the audit — it's the books.

## Key quotes

> The current vulnerability flood is an audit, not a crisis: AI tools are reading flawed code the industry shipped and deferred fixing for decades. That is willful technical debt.

This reframing does real work. The prevailing narrative treats the flood as an AI problem — agents arrived, the flood followed. Spafford keeps the sequence but flips the causality: AI models wrote almost none of the flawed code; they found flaws already present, some since 1998.

> Their wager was that discovery would remain expensive, that the collector would never arrive, and that the cost of default would fall on customers rather than on the balance sheet that reflected the loan.

The best single sentence in the essay. It distinguishes *willful* debt from Cunningham's 1992 original, which presumed intent to repay, and from ignorant debt. The wager's terms, not its outcome, are what makes it culpable.

> "In any respectable branch of engineering, failure to observe such elementary precautions would have long been against the law" — C. A. R. Hoare, 1980.

Hoare's customers *refused* the offer to switch off bounds checking in 1960s ALGOL. Forty-six years later the C and C++ committees still treated undefined behavior as a performance affordance, and C11's bounds-checked interfaces died in a conditional annex. Spafford is careful to spread blame: academia published in venues industry didn't read and taught unsafe languages as default because employers hired for it.

> A commitment without a metric is a press release.

On CISA's Secure by Design pledge: 378 signatories by August 2026, only 55 publicly documented progress, no baseline, self-grading. This is Spafford at his most curt, and correct.

> The strategic distinction matters. A vendor using AI to find-and-patch is mucking out a stable while the horses generate more. A vendor using AI to rewrite the code is reducing the herd.

The most generative idea for the agentic-coding reader: the same tools that itemize the backlog can retire it — C-to-Rust translation, machine-generated test suites for legacy code — provided the rewrite carries a specification the original never had, "otherwise the exercise has translated the surprise into a newer language."

## Key themes

#concept #pattern #person

- **Willful vs. ignorant debt.** The debt was incurred with the statistics in hand: Microsoft's 2019 figure (70% of its CVEs are memory-safety issues), CISA's 2023 notice, decades of published preventive methods. Post-2024, continuing is no longer a bet made in ignorance — it's policy.
- **The constraint moved downstream.** Not discovery, not shipping fixes: *absorption*. Verizon 2026 finds exploited vulnerabilities the #1 entry vector for the first time in nineteen years; only 26% of known-exploited flaws get fully remediated; patch tempo tripled and the Air Force's Comply-to-Connect gates locked out tens of thousands of devices. Triage catastrophe before compromise catastrophe.
- **OT is where the debt is unpayable.** Continuous physical processes can't absorb a 570-fix month; validation lags Patch Tuesday by quarters; NERC CIP-007-6 requires evaluating patches within 35 days but nothing requires installing them. Frozen code's one virtue: a finite defect population.
- **The co-signers.** Buyers with leverage financed the debt — procurement scores features, never patch history; compliance regimes score process coverage, not defect recurrence. Ross Anderson's lemons market, restated.
- **The disclaimer erodes.** Europe's 2024 product liability directive and the Cyber Resilience Act (reporting from Sept 2026, main obligations Dec 2027) write software into liability regimes; the rebuttable-defectiveness presumption tying CRA requirements into liability is the sleeper clause.

## Opinionated take

This is the rare essay that gets the causality of the AI-security moment right, and it does so by refusing every available easy target. It is not anti-AI (Spafford explicitly prescribes AI-assisted rewriting); it is not pro-industry; it is not a call for more security tooling. It is an accounting argument: the patch flood is a burn-down chart of a balance sheet nobody balanced, and the interest has been paid in triage labor, outage time, and — for Lincoln College and rural water utilities — in solvency and continuity.

Where it's strongest: the dating discipline. Every claim of negligence is anchored to a dated public marker (2019 statistics, 2023 notice, 2024 milestones), which preempts the "nobody knew" defense with receipts. Where it's weakest: the market section. Spafford acknowledges lemons dynamics and switching costs but underplays how little an individual buyer can do — "buy like an actuary" assumes rating data that he himself shows is confidential or gameable (Campbell's Law applies to his own proposed metric). And the liability-erosion prediction is doing hopeful work; Mortenson v. Timberline suggests courts enforce exactly these disclaimers, and the EU directive excludes pure economic loss — the loss enterprises actually incur. The fourth pressure is real but arrives slower than the essay's momentum implies.

The essay also quietly indicts the current agentic-coding enthusiasm: "new debt issuance at machine speed, on the same terms as the old" is what happens when AI is pointed at features instead of foundations. Read alongside anything about software factories, this is the countervailing ledger.

## Related pages

- [[Agents and Acquiring Debt]] — bl00cyb's technical-debt reframing for the agent era introduces *comprehension debt* from LGTM-ing agent work; Spafford supplies the pre-agent history that debt has been accumulating since the 1990s, and names the older, larger kind: debt incurred knowingly and never serviced. Spafford strengthens the debt framing while complicating its agent-era novelty.
- [[The Future of AI Coding is Boring]] — the pessimist essay on codebase erosion under LGTM review worries about AI *creating* unmaintainable code; Spafford shows the same LGTM incentive structure already produced, and financed, four decades of willful debt — the erosion argument has a much longer pedigree than either admits.
- [[AI Slop Starts with the Codebase Itself]] — argues agent productivity depends on a codebase the models already know; Spafford's defect-accumulation view is the security shadow of that same claim: legacy code that nobody reads is where the backlog lives, and agents just turned the lights on.
- [[Security and Sandboxing]] — the wiki's containment topic covers threats to agents; Spafford covers the inverse and older problem, threats in the software agents audit — the flood his essay describes is the supply-side context every vulnerability-hunting agent operates in.

---
*Sources: [[raw/spafford-dontblametheauditor-preprint-pdf]], [[summary/spafford-dontblametheauditor-preprint-pdf]]*
*Last updated: 2026-12-14*
