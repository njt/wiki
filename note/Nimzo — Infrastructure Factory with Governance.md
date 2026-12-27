# Nimzo — Infrastructure Factory with Governance

Nimzo is an IaC governance product that replaces the human who reads every infrastructure pull request with a deterministic policy engine: rules written in English or imported from Rego, automatic fixes that name the rule they violate, and waiver routing for real exceptions — with a model involved only at drafting steps.

---

The core claim is a division of labour: "A deterministic policy engine decides, not a model. The same change gets the same answer, whoever or whatever wrote it." The model helps at exactly three points — turning a request into code, drafting a rule from prose or repo history, and drafting a fix when a change fails — and everything after that is checked "like any other change." The target buyer is the platform team drowning in infra PRs now that both developers and agents file them: "Nimzo replaces the person reading every change, not your tools."

> "A change that breaks a rule gets a committable fix that names the rule. Nimzo checks its own fix before offering it."

The self-check is the quietly important sentence. Most review automation stops at the verdict; Nimzo closes the loop by verifying its own remediation against the same rule set before a human ever sees it, so the fix is not a suggestion but a pre-validated commit.

> "You do not have to trust the agent. You trust the verdict, and you can trace it to the rule."

This is the sharpest framing in the piece, and it generalises beyond infrastructure: trust migrates from the producer to the gate. It matters less who wrote the Terraform — Copilot, Claude Code, Cursor, or a person — because the verdict is rule-derived and auditable. That is a different stance from prompt-injection defence or sandboxing, which try to constrain the writer; Nimzo constrains the merge.

> "Governance that blocks everything gets switched off; waivers keep it on."

The waiver design is a small piece of organisational wisdom: the manager reviews the exception, not the change, every waiver is recorded with approver and reason, and a wrong rule is fixed once and applies everywhere. It acknowledges that hard gates die when they are too blunt.

The honest limits are stated in the FAQ itself: it is not for teams not yet on IaC, not for security teams wanting a scanner, and "if your setup already clears most changes without a person reading them, you may not need Nimzo." Also unstated but obvious: "rules your repos already follow" mined by a model are only as good as the repo, and rule-drafting is where the nondeterminism leaks in — approved examples mitigate, but a drafted rule encoding an accident of the codebase becomes permanent policy.

## Themes

#tool #concept #pattern

## Analysis

This is a product page, so treat the claims as marketing — but the architecture it markets is a real position in the argument about what review becomes when agents write the code. It sits squarely on the "deterministic spine, agentic leaves" side: let the model write, let a rule engine decide. Compared to scanner-and-Azure-Policy stacks it moves the gate earlier (pre-merge, not pre-apply) and adds repair, which is the genuinely novel part — most policy tooling says no, few say "here is the fix, already checked."

The weakest joint is rule provenance. Rules "learned from your repos" launder current practice into enforced policy, which freezes whatever the codebase happened to do; the pass/fail example approval is a thin human check on that. And "same change, same verdict" is only as reassuring as the rule set — determinism is a property of the engine, not of the rules' quality.

## Relations

- Strengthens [[Open Policy Agent]]'s ecosystem story: Nimzo imports Rego rather than replacing it, positioning OPA as the substrate and adding the missing after-the-check layer (auto-fix, waiver routing) that raw policy engines lack.
- Directly extends [[The End of Code Review]]'s thesis that human review of agent code is becoming indefensible: here is a commercial product that removes the human from infra PR review entirely, replacing it with rule-traceable verdicts — and notes the human relocates to approving rules and waivers.
- Nuances [[Architectural Guardrails for AI-Generated Code]]: that essay worries about drift in agent-written application code; Nimzo applies the same guardrail idea to infrastructure, where rules are more checkable, and shows what a guardrail looks like when it is enforced deterministically with named, committable remediation.
- Complements [[A Convention Is Not a Constraint]]: both argue prose alone cannot govern — Simple Thread backs a convention with a database constraint, Nimzo backs English rules with a deterministic engine; "your standards in plain English" only work because something non-model enforces them.

---
*Sources: [[raw/nimzo-com]], [[summary/nimzo-com]]*
*Last updated: 2026-12-27*
