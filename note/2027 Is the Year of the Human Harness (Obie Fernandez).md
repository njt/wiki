# 2027 Is the Year of the Human Harness (Obie Fernandez)

Obie Fernandez predicts that the agent harness — prompts, tools, permissions, memory wrapped around the model loop — will commoditise by the end of 2027, and that the winning artifact will instead be a "human harness": personalised software that keeps the accountable human engaged, informed, and actually deciding. He leans on the Freehand paper to argue the bitter lesson is coming for agent harnesses, and on the Mitchell/Ghosh/Passi oversight paper to argue that what remains scarce is not just human attention but sustained, non-rubber-stamping human accountability.

---

## The bitter lesson comes for harnesses

Fernandez's framing is crisp: a harness is frozen human knowledge — somebody decided ahead of time which tools the model gets and when it forgets. The Freehand paper (Dec 1, 2026) gives that claim numbers:

> With frontier models it beat the vendors' own harnesses (Codex, Claude Code, and Gemini CLI) in all 11 settings tested, by 5.1 points on average at 49% lower cost. With weaker models the vendors' harnesses won again.

So scaffolding is a crutch that flips into a cage as the model improves — the same inversion [[FreeHand — The Bitter Lesson Comes to Agent Harnesses]] documents in detail. Fernandez extends it to a prediction: "By the end of 2027 the agent harness is a commodity, and whoever has the best human harness will win."

## Accountability, not just attention

His corrective to the attention-scarcity line is the sharpest move in the piece. He agrees with the Latent Space argument that human attention is what remains once models absorb the harness, "but attention is only half the story." The other half is accountability:

> in order to be truly accountable you have to sit there and read every single one of them carefully. You also have to stay informed about the outcome of your decisions, and fight boredom at every step of the way.

And the failure mode is named bluntly: "A human who approves everything is worse than no gate, and we have a word for that: rubber stamping." This is exactly the degradation [[Oversight Degrades the Overseer]] warns about — Fernandez quotes its argument that agents "passively incentivize the degradation of the very human skills they rely on." [[The Human-in-the-Loop Fallacy (Choudary)]] makes the complementary point that a meaningless approval gate is theatre; Fernandez goes further by proposing to instrument the human rather than abolish the gate.

## Instrument the human

The concrete proposal is refreshingly operational. While 2026 went to traces and evals for agents, "The human in the loop gets almost none of that." His book recommends:

> treating declining time-per-approval as an operational metric worth alerting on, the same way you'd watch error rates.

That's a genuinely good idea: review fatigue ([[Review Fatigue and Pair Validation]]) is currently invisible to dashboards, and here it gets promoted to an SLO. The human harness then goes further — spending tokens on keeping *you* engaged, personalised like fetish-wear leather straps ("that's not mandatory"), whether that's an RPG, pair programming, or podcasts while gardening.

## Where it wobbles

The weakest section is the economics of the endpoint: a half-million-dollar-a-year decider "available when needed" who otherwise does carpentry. That's an on-call model for judgment, and on-call rot is a known unsolved problem — pager fatigue burned out the SRE world, and Fernandez's human harness is implicitly a paging system for decisions. He's also cheerfully self-interested (his parting hint that he'll be building this in 2027), which doesn't invalidate the thesis but means the 2027 report card should be graded by someone not selling the harness.

## Take

The strong claim — agent harnesses commoditise, human harnesses differentiate — is directionally right and unusually falsifiable, which makes it a good prediction. The deeper contribution is reframing oversight as an *engagement design problem* with metrics, rather than a workflow step or a constitutional afterthought. If Freehand is right that the model-side loop is solved, then [[Human Attention Is the Last Bottleneck (Yegge)]] gets its sequel, and Fernandez has named it.

---
*Sources: [[raw/2130727402015735848]], [[summary/2130727402015735848]]*
*Last updated: 2026-12-10*
