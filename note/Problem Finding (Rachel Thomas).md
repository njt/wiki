# Problem Finding (Rachel Thomas)

Rachel Thomas's NeurIPS 2026 keynote essay argues that half a century of problem-solving research — art education, molecular biology, industrial design — shows the hard part is *finding the right problem*, not solving a well-specified one, and that the AI industry's near-total commitment to automation agents structurally skips exactly that step. Her prescription is Narayanan's collaboration/delegation split: two kinds of agents that differ in design criteria, failure modes, economics, and effect on human skill, of which the industry builds only one.

---

## What it argues

Three studies, one pattern. Getzels & Csikszentmihalyi's art students: the "problem finders" who spent up to 50 of 60 minutes exploring objects and arrangements produced work critics rated more original, had better careers five years later — and the rushers were the most likely to leave the field entirely. The molecular biology study separates *searching for evidence* (hypothesis fixed, looking for support) from *searching for the hypothesis*; the primed "which gene is the activator?" group ground out failed experiments while the broader "what explains the anomaly?" group found the answer was inhibition. Industrial design shows problem space and solution space **co-evolving** — reframing in tandem, not sequentially.

Against this, today's models "are built to take a well-defined problem with clear constraints and output a solution" — which is to say, they are trained to be excellent at the part the research says was never the hard part.

## Key quotes

> "…may be optimizing confidently in a subspace that does not contain what we most need to find, while filtering out exploratory work from which unexpected solutions have historically emerged."

This is the sharpest sentence in the piece: the failure isn't that models solve badly, it's that confident optimization *elsewhere* is actively hostile to exploration. Exploration has no gradient.

> "What good is progress if you're not doing the right task in the first place!"

Diogo Almeida's "bitterest lesson": doing the right task beats data, compute, and algorithms. A deliberate inversion of Sutton aimed at task selection rather than scale.

> "Properties like reliability that are very important for automation agents could actually be a hindrance for a collaboration agent… Automation agents and collaboration agents should be trained, scaffolded, and evaluated differently."

Narayanan's line carries the architectural weight of the essay. Reliability — the thing every harness in this wiki optimises for — is here named as possibly a *bug* for the collaborative case. A collaborator that never changes its mind is a bad collaborator.

> "…the entire AI industry is almost solely focused on automation, with very, very few people even thinking about collaboration."

## Themes

#concept (problem finding, co-evolution of problem and solution spaces) #comparison (automation vs collaboration agents) #pattern (evidence-first vs hypothesis-first search)

## Analysis

This is the most important *structural* critique in the wiki's collection, and it lands precisely because Thomas doesn't argue that agents are bad — she argues the industry picked one point on Narayanan's axis and called it the only point. Everything in this wiki about harnesses, factories, and verification belongs to the automation half. The uncomfortable implication is that the entire software-factory discourse — closed loops, "human touches per PR," verification replacing review — is an optimization of the delegation pattern, and may be *filtering out* the exploratory work where new problems come from.

The connection to her 2018 anti-AutoML essays is telling: she has been making this argument for eight years, and the industry responded by automating a much bigger share of the pipeline. The Bitter Lesson inversion is also the essay's weak point — Almeida's slogan is easy to agree with and hard to operationalise, and Thomas's own SolveIt is more assertion than evidence that collaboration agents can be built against models trained for delegation. But the empirical grounding (the art-study five-year follow-up, in particular) is unusually solid for an essay in this space, and the Acemoglu closing correctly reframes "automation vs collaboration" as a question about whose objectives, not just which interface.

---

Part of the wiki's human-in-the-loop cluster. This essay supplies the intellectual genealogy — Getzels & Csikszentmihalyi, co-evolution, Narayanan's taxonomy — that most practitioner sources here assume rather than argue.

It strengthens [[Ironies of Automation (Bainbridge 1983)]]: Bainbridge showed automating the routine leaves humans the hardest tasks; Thomas names the mechanism upstream — automating problem *solving* while nobody automates or supports problem *finding* is what creates those residue tasks in the first place.

It nuances [[The Human-in-the-Loop Fallacy (Choudary)]]: Choudary warns against organising work around the shrinking residue machines can't do; Thomas agrees the split is wrong but relocates the fix from rebundling around decisions to building a *different class of agent* (collaboration) whose economics and failure modes haven't been designed yet.

It complicates [[Own the Outer Loop]]: Osmani's outer loop is still the human as verifier and verdict-maker over agent work; Thomas's argument implies the outer loop that matters is earlier — problem formulation — and that treating humans as the audit layer of a delegation pipeline may be automating the wrong half of the craft.

And it resonates with [[Human-in-the-Loop is Tired]]: Summers's supervision fatigue and broken reward function are what collaboration agents are supposed to fix — Thomas's part 2 promises the happiness research behind that diagnosis.

---
*Sources: [[raw/2026-12-09-problem-finding]], [[summary/2026-12-09-problem-finding]]*
*Last updated: 2026-12-29*
