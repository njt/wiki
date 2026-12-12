# Approaching Security as Risks Accelerate (Larson)

Will Larson's security strategy for Imprint in the agentic era: AI-accelerated attackers get cheaper and faster every year, so defenders should stop trying to fix one-offs and instead automate detection/triage, cluster findings, and assign engineers to *design whole vulnerability categories out of existence* — enabled by a context-rich, centralized agent harness.

---

Larson's diagnosis is that the attacker side of the ledger changed structurally: models are "really, really effective at software tasks," abliterated models put effective attacks in modest-budget hands, and the biggest targets are so saturated that incremental attackers shift downstream to low-value targets like yours. Meanwhile the math under the defenses is shifting too (post-quantum, the NSA advisory), which makes this a strategy problem rather than a checklist problem. His counterweight: defenders have more capital, full context of their own environment, and only one company to defend — advantages agents make easier to exploit.

The operational answer is a pipeline: comprehensive context for the security harness (Cloudflare config moved into Terraform so scanners see everything), automated detection → triage → ticketing with zero human hands, automated initial resolution drafts, automated weekly clustering of findings into categories, and experienced engineers assigned to close each category permanently. Human attention is reserved for a weekly review of the pipeline itself and for the categorical fixes — which Larson says are "sufficiently interesting that it's a place where you really do want a human involved."

The proof piece is concrete: a two-week side project introducing typed sensitive values (`string.SSN`, `string.PAN`) with type-aware loggers, migrated codebase-wide in under 200 pull requests, with 100+ merge conflicts resolved invisibly by the central harness. That is the strategy's thesis in miniature — a career-long category of bug eliminated, not patched.

---

## Key quotes

> "the rate of security findings is going to continue accelerating over the next several years, and every engineering organization has to figure out a strategy for navigating that."

The framing that makes it strategy, not tactics: volume is the given; the org's job is architecture that absorbs volume without scaling headcount.

> "it's conceptually easier and faster to design out entire categories of problems than to solve the full volume of one-offs."

Explicitly credited to John Ousterhout's "defining errors out of existence" from *A Philosophy of Software Design*. This is the load-bearing claim — and it inverts the usual security instinct to prioritize by severity of individual findings.

> "giving instructions is the slowest and least reliable way of preventing problems versus adding automated lints that are very quick and deterministic."

His argument against leaning on code review (human or automated) for security enforcement: instructions don't stick, and bolting constraints onto review couples categorical fixes with feature changes, degrading change cohesion. Solve the category in one PR set, add functionality in another.

> "If not, attackers will have more context about your software than you do via inspection, and that is where weaknesses emerge."

The sharpest line in the piece: context asymmetry is now the threat model. An attacker with a frontier model can reconstruct your unmanaged Cloudflare config better than your scanners can; the fix is making your own context complete and machine-readable.

> "I must have had 100+ merge conflicts across this project, but I didn't even think about any of them; they just automatically got fixed within the centralized harness."

The quiet tell about what this essay is really about: the security strategy only works because the agent harness is highly usable. Security is downstream of harness quality.

## Themes

- #concept — designing out categories of vulnerability (Ousterhout applied to security)
- #pattern — context completeness as a security control; "assumptions are the enemy"
- #tool — the centralized harness as load-bearing infrastructure for security ops
- #concept — code review as the wrong enforcement point for categorical constraints

## Analysis

This is the most useful kind of security writing: a strategy that admits you can't win, then allocates scarce human attention to the only place it compounds. The pipeline (detect → triage → auto-draft → cluster → design out → weekly review) is essentially an SRE operating model applied to vulnerabilities, and the "new category = just a new category to fix" stance toward post-quantum is the right posture for an era where the defense math itself moves.

The honest caveat is that everything rests on preconditions most orgs don't have: complete infrastructure-as-code coverage, a centralized harness good enough to absorb merge conflicts invisibly, and vendors with privileged early access to findings. Larson is candid that the vendor-standardization recommendation entrenches an information asymmetry he doesn't like but can't fix — "strategy's goal is to protect our company, not to preserve fair competition in the market." That pragmatism is bracing but worth interrogating: it quietly accepts that security intelligence is a cartel good. Also, "design out" works best for enumerable error classes (leaking sensitive fields, `%v` logging) and much less well for the novel attack surfaces agents themselves create — the piece is silent on prompt injection and agent-level threats, which the rest of this wiki covers heavily.

## Relation to the wiki

- Complements [[What to Make of the NSA Advisory (Valsorda)]]: Valsorda decodes the same advisory Larson cites; Larson treats post-quantum migration as an instance of the general category-designing loop rather than a bespoke panic.
- Strengthens [[Agentic AI Security Stack]] and the broader [[Security and Sandboxing]] topic from the defender-operations side: where most pages here cover containment and attack surfaces, Larson covers the organizational pipeline that turns findings into permanent fixes.
- Nuances [[The End of Code Review]] debates: Larson offers a specific, quotable reason code review fails as an enforcement mechanism (instruction-giving is unreliable; coupling degrades change cohesion) independent of reviewer fatigue.
- Connects to [[Trying the Software Factory Pattern (Larson)]] and [[Migrations — The Sole Scalable Fix to Tech Debt]]: the same author, same company, same thesis — agents make org-wide, category-level changes cheap enough to be the default unit of work, whether the category is tech debt or vulnerability classes.

---
*Sources: [[raw/security-strategy]], [[summary/security-strategy]]*
*Last updated: 2026-12-13*
