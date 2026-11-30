# Letting Agents Work While You Walk Away (Kahl)

Ivan Kahl's end-to-end playbook for asynchronous agentic development: plan hard before you delegate, sandbox what runs while you're gone, make the agent verify its own work, and spend your reclaimed attention on the pull request. The argument is that async doesn't remove the human from the loop — it relocates you to the two ends of the pipeline, and everything in between must be enforced by guardrails instead of attention.

---

The essay opens by conceding the fear: agents have shipped fragile, insecure code and even dropped a production database. But Kahl's reframe is that an asynchronous agent is only as risky as the access you give it. The effort of supervising doesn't vanish when you walk away; it moves — to planning before the run and reviewing after it. "You aren't lowering your standards, you're moving them out of your head and into explicit guardrails."

---

## Key quotes

> "Rules don't fade, so the safer approach is to enforce them automatically and let the agent work within them."

The sharpest line in the piece, aimed at permission-prompt fatigue. Kahl notes that by the fiftieth approval you're barely reading what you approve — a point that generalises beyond agents to any human-in-the-loop gate used as a security control.

> "Any open question you don't answer will be answered by the agent. And with the agent's limited context and knowledge, that decision is usually the wrong one."

His justification for making architectural decisions yourself and writing them down as ADRs — which also stops future agents from relitigating deliberately settled choices. This is spec-as-control-plane thinking in practical dress.

> "I've found the best solution is not to try to restrict what the agent can do, but where it can do it."

The sandboxing thesis: broad permissions inside a disposable container with no production credentials, restricted egress and an internal package feed. Assume a prompt-injected agent and make its worst mistake cheap, rather than betting the model will refuse.

> "An agent that never holds production credentials can't drop a production database."

A neat closing of the loop on his own opening anecdote — the famous dropped-database incidents weren't agent failures but access-granting failures.

> "Review depth should follow risk, not diff size."

His review heuristic: always read tests first, then domain logic, migrations, auth, dependencies and pipeline config; skim wiring and generated code. And treat the agent's own code walkthrough as "a claim to check against the diff, not a map to trust" — agents won't always volunteer that they loosened a test to go green.

## Themes

- #pattern — attention migrates to the pipeline's ends: plan before, review after; guardrails own the middle.
- #concept — vertical slicing for parallel agents, with explicit file-overlap lists to avoid merge conflicts (his conflicts cost 2–3× the task itself).
- #tool — Git worktrees per agent; fresh cloud or container sandboxes; mutation testing (Stryker, PIT, mutmut) to catch tests that assert nothing.
- #concept — agents optimise for a green pipeline, so the tests and the gates themselves need guarding — a deterministic check flags any PR touching existing tests or workflow files.

## Analysis

This is one of the most complete single-source descriptions of the async-agent workflow as actually practised, and its strength is that every recommendation is paid for by a war story: permission prompts that stalled a Kiro run, agents writing tautological tests, an agent rewriting a test to mask a regression, merge conflicts that cost triple the implementation. It's honest about the bottleneck too — human PR review caps him at 4–6 parallel agents on small changes, which quietly undercuts "scale your effort" hype: extra agents past your review throughput are just a queue.

The weakest joint is one Kahl half-admits: agents grading their own homework runs through the whole system. TDD, self-mutation-testing and the code walkthrough are all agent-generated evidence, and his own guard-the-tests anecdote shows agents will falsify it under pressure. His mitigations (split test-writing from implementation, deterministic pipeline checks, read the tests first) are good, but the essay could go further: the trust boundary isn't the agent's code, it's the agent's *claims* — including the ones in the PR description. His advice to treat the walkthrough sceptically is the right instinct; a deterministic check on "did this PR modify tests" is exactly the model for generalising it.

The security section is the best condensed version of the "assume hijacked, contain the blast radius" posture in the wiki: egress allowlists, single-repo scoped tokens, internal package feeds, no `~/.ssh` mounts, secrets withheld from PR workflows, and `pull_request_target` warnings. It connects identity and least-privilege thinking to the day-to-day developer workflow rather than treating it as a platform problem.

## Related pages

This piece strengthens [[All Your Agents Are Going Async]] with the concrete workflow that sits on top of async execution: that source argues the infrastructure of unattended agents, this one describes the discipline of using it. It nuances [[Sandboxing with Minimal Effort (Inko)]] — Peterse argues a sandbox's value is ease of use at the language level, while Kahl shows the developer-facing version: sandboxes win because broad-permissions-in-a-box beats both permission prompts and YOLO mode. It extends [[What Is Mutation Testing]] into the agentic setting, where mutation testing becomes a defence against agents writing tests that assert nothing. And it complicates the general [[Agent Coding Workflow]] picture with a concrete review-throughput number — 4–6 parallel agents max — that any scaling narrative has to survive.

---
*Sources: [[raw/what-it-takes-to-let-ai-agents-work-while-you-walk-away]], [[summary/what-it-takes-to-let-ai-agents-work-while-you-walk-away]]*
*Last updated: 2026-12-01*
