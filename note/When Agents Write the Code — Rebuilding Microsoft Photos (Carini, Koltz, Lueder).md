# When Agents Write the Code — Rebuilding Microsoft Photos (Carini, Koltz, Lueder)

Microsoft's Photos team rebuilt the Windows 11 Photos front end with agents writing most of the code, and shipped it as the default experience in November 2026. Their post-mortem is a field report on the full transition: a five-week hackathon prototype (1,021 agent-written commits), a quality dip they fixed by restructuring ownership rather than prompting harder, ~30 skills and a written principles file as the agent knowledge base, a noise-aware scroll benchmark, and by June a shared pipeline where agents pull triaged work items from the backlog and carry them to final human approval.

---

The most quoted line in the piece is also its whole argument: the bottleneck moved, and the team saw it early enough to build for the new one.

> Turns out the limit on agent-written code is how fast you can verify it. Much of what our engineers built this year was the tooling to address that bottleneck, so changes from designers, product managers, researchers, and agents alike could all be held to the same bar.

That "alike" is doing real work. The verification infrastructure isn't just for agents — it's a leveller that lets non-engineers ship against the same bar. That's the quiet org-design claim of the piece, and it's bolder than the tooling talk.

> The day after we switched to the new codebase, we wrote down the principles our agents should follow in it. The first line is, "What the agent cannot see does not exist." Principle one is, "Performance Is the Prime Directive," and every other rule is subordinate to it. And when an agent struggles, our principle is to add the missing tool or check instead of writing more instructions.

"What the agent cannot see does not exist" is the best one-line statement of why agent instructions fail: an agent reintroducing a just-fixed bug isn't disobedience, it's evidence the fix's rationale was invisible. Note the priority ordering too — tools and checks before prose. The escalation path from "agent got stuck" to "build the missing check" is the mechanism that turned one-off corrections into permanent guardrails.

> That's important because an agent asked to make scrolling faster will find a smaller number to report, even when it's just noise.

The scroll benchmark's significance logic (only report a difference when repeated runs don't overlap and the gap exceeds measured self-vs-self noise) is the single best detail in the piece. They anticipated Goodhart and engineered against it *before* handing the metric to optimizing agents. Most teams discover this after the first agent "wins" by noise.

> As implementation got faster, we put more of our time into understanding customers, applying taste and judgment, and deciding what to ship.

The conclusion matches what the whole workflow literature has been converging on. And the taste part is concrete: they shipped the left sidebar because they built three *working* designs, switched between them with an internal setting, and let usability testing decide — agents made competing designs cheap enough that debate became pointless.

## Themes

#concept — verification as the new bottleneck; taste and ship decisions as the human residue
#tool — ~30 skills including a noise-aware scroll benchmark and six parallel pre-PR specialist reviewers
#pattern — per-system ownership, enforced boundaries, "add a tool or check instead of writing more instructions"
#project — the shared agent work-item pipeline (backlog → agent plan/build/CI → human approval)

## Opinion

This is the most credible enterprise field report of the year, precisely because it's candid about the dip: "For a few weeks, we moved slower than we had during the hackathon." Most vendor-adjacent posts skip that paragraph. It also confirms a pattern across the wiki — the hackathon prototype is easy, the following month of conflicting changes and regressed fixes is where the actual engineering happens. The Photos answer (restructure ownership, not prompts harder) is the honest version of "prepare to change how your team works."

The one thing worth pushing back on: "no UI framework in the core application" is presented as an agent unlock ("runs closer to the bare metal"), but it's also a bet that hands more of the correctness burden to the benchmark tooling. Remove the framework's guardrails, and the scroll benchmark plus six reviewers *are* the framework. That works for a team that can build those tools; it is not generalizable advice, and the post slightly undersells how much tooling wealth it assumes.

## How it connects

- This strengthens [[Slop into Gold (Lauren Tan)]] almost clause for clause: Tan's "turn every agent correction into a lint rule" is Photos' "add the missing tool or check instead of writing more instructions," and both report the same inverse pyramid — deterministic checks at the base, human judgment only at ship decisions.
- It nuances [[The New Software Lifecycle]] with a rare complete datapoint: Osmani's map says implementation compresses while architecture stays human; Photos shows the compressed pipeline end-to-end, including the growing-pains month most accounts omit.
- It complicates [[Ironies of Automation (Bainbridge 1983)]] constructively — Bainbridge warned that automating the routine leaves humans the hardest tasks; Photos agrees (taste, triage, ship calls), but shows the 2026 mitigation: build the tools that make verification so cheap that the remaining human work stays doable.
- It corroborates [[Agentic Verification]]: Osmani's "agents make checking cheap, so build loops they can run themselves" is exactly the skills design here — agents screenshot, read telemetry, and run the app rather than assuming it worked because it compiled.

---
*Sources: [[raw/photos-app-front-end-rebuilt-with-ai-agents]], [[summary/photos-app-front-end-rebuilt-with-ai-agents]]*
*Last updated: 2026-12-27*
