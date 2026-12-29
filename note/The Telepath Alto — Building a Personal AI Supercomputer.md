# The Telepath Alto — Building a Personal AI Supercomputer

A Telepath founder builds a $15K portable rack of two DGX Sparks and argues it's the Xerox Alto of the AI era: an impractical time machine for living in the future where personal, local, agent-native computers are commonplace.

---

## What it argues

The essay borrows Alan Kay's "people who are really serious about software should make their own hardware" and PARC's 1973 Alto to frame a thesis: LLMs, agent harnesses, generative UI, and agentic memory are the raw materials of a *new kind of computer* — one personal in a way PCs never actually were, because it learns and adapts. Pre-built applications fade into on-demand software; maybe we finally outgrow the desktop metaphor. But the machine that hosts this has to be yours, not a cloud tenancy.

The hardware answer is a stack, not a single box, and the analogy he draws is architectural:

> If the LLM is akin to the central processor, then the agent harness is the OS kernel and Television is the GUI.

The build itself: two DGX Sparks with 128 GB unified memory each, **pooled over a QSFP interconnect so the model sees one 256 GB machine** — this memory-pooling is the specific reason he picks Spark over the cheaper alternatives. A Dell mini PC runs the agent harness separately, and the reasoning is instructive for anyone scaling personal agents:

> You want every megabyte of unified memory in those Sparks to be reliably available for inference, and you want your agent to have access to its own dedicated memory and compute so that if it decides to spin up subagents or browser instances, nothing has to be compromised.

That's a capacity-planning rule for the agent era: inference memory and agent-compute memory are different budgets, and mixing them on one box makes both flaky.

## Key quotes

> A computer running a cloud model is like a computer with a CPU that Intel can reprogram or nerf at any time. To paraphrase my friend and Mozilla CTO Raffi Krikorian, you're renting your computer instead of owning it.

This is the ideological core, and it's sharper than the usual sovereignty argument because it names *mutability*: the risk isn't privacy, it's that your substrate can change under you. He concedes he's not anti-cloud (his team uses hosted models daily) — the line is "if your next computer requires a cloud in order to boot, we're cooked."

> As long as you're paying per token you're basically using an analog film camera. You find yourself counting every snap, thinking twice before clicking the shutter... Running models locally is like switching to a digital camera: all that hesitance melts away.

The economics-as-psychology point is the most interesting and least-argued claim in the piece. It matches what marginal-cost local model reports keep finding: cheapness changes *how you work*, not just what you pay.

> It's a time machine: a computer that is extreme today but will be commonplace in a few years.

The Alto framing is doing real work here — it pre-empts the "why not just wait/rent" objection. An Alto was never the rational purchase; it was the way to *find out what the future feels like* before it shipped.

## The alternatives ladder

The comparative section is genuinely useful field data. AMD Strix Halo: half the price, broadly comparable, but no interconnect-and-pool-memory trick — which is precisely the feature his build depends on. Mac Studio: up to 512 GB unified memory and Thunderbolt interconnect, competitive on price, but slower prefill and Apple's OS gets in the way of the experiment. And at the bottom, a Raspberry Pi 5 plus a hosted open model — a reminder that the ladder has a rung for almost every budget.

## Critical take

This is a manifesto wearing a build log, and that's fine — but notice what's missing. There's no benchmark table, no tokens/sec versus a cloud API, no total cost of ownership over a year. The livability report (near-silent vs. his old dual-4090 jet engine) is the most honest performance claim in the piece. The strongest implicit argument is the weekly free speedup: inference optimizations keep making the same hardware faster, so the rig appreciates in software terms while depreciating financially.

The self-interest is visible and worth discounting: Television is his startup's product and Hermes is his harness, so the "new kind of computer" conveniently needs exactly his stack. That doesn't invalidate the thesis, but the Alto analogy flatters his company — PARC didn't also sell the GUI.

What the piece quietly contributes to this wiki's local-inference cluster is the *memory-pooling* insight: the interesting hardware axis for local frontier models isn't VRAM per box, it's whether boxes can present as one memory domain. And the separate-compute-for-the-agent rule is a pattern any homelab builder should steal regardless of whose silicon they buy.

---

*Sources: [[raw/building-a-xerox-alto-for-html]], [[summary/building-a-xerox-alto-for-html]]*
*Last updated: 2026-12-29*

#concept #tool #pattern
