# I Manage Up to Eight AI Agents (Bhasin)

Amrita Bhasin, cofounder and CEO of a four-developer startup, gives a first-person account of managing five to eight AI agents at once — and of the cognitive load, context-switching, and boundary erosion that come with being the human coordination layer for a small agent fleet.

---

## What the source says

Bhasin runs agents across sales, design, demos, decks, and her website. The wins are real and quantified: design work that cost $5,000–$10,000 per contractor engagement and took weeks of feedback rounds now happens by connecting an agent to Figma and Webflow — "what used to take one or two weeks can sometimes take minutes."

The cost is that *she* is the scheduler, the memory, and the QA layer:

> I have to remember what I asked each agent to do, where it left off, what it needs from me, and whether its output is actually good enough. That is the hard part: keeping track of everything while constantly moving between tasks that are unrelated to one another.

The failure mode she names isn't capability, it's late surfacing of confusion:

> The hardest moments are when an agent spends 30 minutes on a task late at night, then gets it wrong or ignores information I had already given it. I can be almost on the verge of tears. It is not a money thing; it is a time thing. If it had told me it was confused earlier, I could have helped it.

And the boundary problem:

> Agents can work all night. I can't. … I work about five to 10 more hours per week than I did before I started using AI agents.

## Key themes

#concept #pattern #person

- **The human as fleet coordinator.** With five to eight agents, the bottleneck is not delegation — it's holding per-agent state (task, progress, needs, quality bar) in one head while switching between unrelated contexts. This is management work, and it doesn't compress.
- **Organization overhead that doesn't scale.** Her folder-and-subfolder system fails past a threshold: too much structure and she "spends more time organizing my agents than actually getting them to do work." Coordination tooling has a cognitive cost of its own.
- **Late failure reporting as the sharpest pain.** The tears moment is an agent silently burning 30 minutes on a wrong path rather than asking earlier. The fix she wants is not a smarter model but an agent that escalates confusion sooner — a UX property, not a capability one.
- **Asymmetric availability.** Agents run 24/7; the human doesn't. The system is "incentivized so that it is never really off," and the only defense she's found is deliberately re-erecting boundaries: notifications off at dinner, a protected sleep schedule, accepting that overnight work can't receive feedback.

## Analysis

This is the ground-truth counterweight to a year of orchestration enthusiasm. The pitch for parallel agents assumes the manager is free; Bhasin's account says the manager is the scarce, exhaustible resource — and that a four-developer startup already hits the ceiling at eight agents, not because of tokens or compute but because of one human's working memory.

It also quietly indicts the state of agent UX. Her pain points — no per-agent progress visibility, no early confusion signals, no notion that the operator might be asleep — are all product gaps, not physics. An agent that asked for help at minute five instead of failing at minute thirty would have cost nothing and saved an evening.

The most quotable line is the rebuttal to the lifestyle marketing: "I've got my feet up and I'm on TikTok scrolling and my agents are working. That is not the reality." Coming from someone who clearly *is* getting value (the design savings are genuine), this lands harder than a skeptic's critique would — it's a beneficiary reporting the invoice that the marketing leaves out.

## Relations

- Strengthens [[Software Factories and the Five Horsemen (Steve Yegge)]]'s conclusion that "more agents means more humans" with a concrete n=1: at Yegge's ~50-agent scale it's a thesis; at Bhasin's five-to-eight it's already a five-to-ten-hour weekly tax on a founder.
- Complicates [[Why Agents Matter More Than Other AI]], whose structural advantages list includes "no management overhead" — Bhasin's whole essay is management overhead, measured in hours per week and dinners interrupted.
- Grounds [[Nicole Forsgren on AI and Developer Productivity]]'s claim that cognitive load is the new constraint in a non-engineering domain: the bottleneck migrated to the human even when the work is decks and websites, not code.
- Extends [[Who Does What — Team Topologies for the Agentic Platform]]'s "anticipation burden" to the solo-founder case: with no platform team to absorb it, the anticipation burden lands directly on the CEO's evening.

---
*Sources: [[raw/7dtgo]], [[summary/7dtgo]]*
*Last updated: 2026-12-27*
