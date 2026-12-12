# Common Software Factory Mistakes

A meta-analysis of 16 real software-factory post-mortems (Atlassian, Human Layer, ClimateAligned, MadeWithLove, Logicstar, Calliope AI, Tejas Kumar, and others), distilled into three dead ends — ticket-to-PR with no human input, persistent agent personas, and skipping code review — plus one cross-cutting tactical mistake: starving agents of tools and context. It closes with a positive sketch of what a factory should look like instead.

---

## Key Quotes

> "Agents made wrong assumptions and boldly carried on. The resulting PRs made developers shake their heads."

The ticket-to-PR dream fails not on capability but on judgment: "The ticket was marked 'Done' and all tests passed, but the result wasn't what the product manager wanted." Green tests are not product correctness — the same confusion [[Software Factories, Light and Dark]] names as comprehension debt accruing while dashboards stay green.

> "Agents tended to waste too much time and too many tokens talking to each other, arguing, or trying to come up with decisions."

And: "Some long-lived agents started having opinions that really got in the way, avoided blame, or hogged resources." The persona experiment fails precisely because it anthropomorphises — agents inherit politics, blame-avoidance, and stale memory. The fix everyone converged on is unglamorous: stateless pipelines, a fresh agent per step with a specific prompt and access level. This complicates any romance about long-lived agent teammates in [[From One Claude Code Session to a Team of Agents (Corwin)]] — Corwin's Pod works because a single human is the shared context, not because personas scale.

> "Eventually you have to suck it up and go dig into the codebase you stopped reading three months ago, trying to figure out what's broken. And in the meantime: Your site was down, your users were pissed."

Human Layer's quote is the review-skip dead end in one sentence, and the corollary is brutal: "By the ~third time in november, we decided it would be easier to rewrite from scratch." The author's honest counterpoint is worth keeping: "staying in touch with the codebase doesn't necessarily have to mean 'review every line of code'" — risk-based auto-merge for trivial changes, plus post-hoc cleanup hunting, may be enough. This directly nuances [[The End of Code Review]]-style abolitionism: review survives, but it becomes risk-tiered rather than universal.

> "My agents had been building a system of case law, with mechanically-enforced 'fences' (denials) for nearly every ruling. […] Before too long, no work was legal, and my factory just stopped working."

Owen Parker's guardrail spiral is the sharpest image in the corpus: every agent failure spawns a new mechanical fence, until the fences themselves jam the factory. Guards accumulate into bureaucracy — a failure mode [[Slop into Gold (Lauren Tan)]]'s "turn every agent correction into a lint rule" invites if the rules are never pruned.

## Key Themes

#concept — three factory dead ends (ticket→PR, personas, review-skip) as an empirically grounded taxonomy
#pattern — stateless per-step pipelines beating persistent personas
#concept — context starvation as the cross-cutting tactical mistake, and its consequence: persistent sandbox snapshots (E2B, Vercel) instead of stateless CI runners

## Analysis

The value of this piece is that it is second-order evidence: 16 independent teams hit the same walls, independently, which is about as close to experimental replication as this field gets. The three dead ends aren't exotic — they are the three most seductive pitches in the space (full autonomy, agent coworkers, no review), and each fails for a structural reason, not a model-capability reason that the next release fixes.

The context-starvation section is the sleeper insight. Everyone's agents got better when given cross-repo access, ticket context, and production logs — but that demand is what *forces* the sandbox/snapshot infrastructure, which means the tactical mistake and the infrastructure choice are really one decision. The author's own observation that bug-fixing agents improved sharply with read-only production-log access is a concrete, cheap-first experiment anyone can run.

The closing sketch is reasonable but underspecified where it matters: "a risk-based classifier could auto-merge the PRs that don't need attention" hand-waves the hardest problem (classifying risk wrong is precisely how the Human Layer disaster happened), and "only a human could judge which tickets are 'simple'" quietly concedes that the factory's most important component has no automation story yet. The piece is stronger on what fails than on what survives — but that's exactly what a post-mortem synthesis should be.

## Related Pages

This source strengthens [[Stop Building Software Factories (Justin McCarthy)]], which argues from first principles that factory-ising discovery is wrong — here the same conclusion arrives empirically, as the first dead end across sixteen teams. It nuances [[Software Factories, Light and Dark]]'s review-gate economics by adding a risk-tiered escape hatch and a concrete warning (Parker's case-law spiral) about how guardrails accumulate into their own failure. It complicates [[From One Claude Code Session to a Team of Agents (Corwin)]]: the persona/team metaphor is one of the dead ends, and what works instead is stateless step-pipelines. And it reinforces [[AI Is Here — Why Aren't We Shipping Faster (Bird)]]'s systemic-conversion diagnosis — Atlassian's finding that "we were still discovering the domain while the agent built it, not before" is the conversion bottleneck showing up again at org scale.

---
*Sources: [[raw/common-software-factory-mistakes]], [[summary/common-software-factory-mistakes]]*
*Last updated: 2026-12-13*
