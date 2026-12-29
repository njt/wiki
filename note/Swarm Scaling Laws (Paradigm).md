# Swarm Scaling Laws (Paradigm)

Paradigm spends $75k on automated-research experiments (up to 128 agents, mostly Opus 5.5 on the Anthropic Take-Home Challenge) to ask whether swarms actually work — and finds that a new configuration, the **relay** (short-lived agents who inherit only the best solution, not the context), beats solos, fleets and ordinary swarms, and that for hard enough targets swarms scale *superlinearly*: cheaper as well as faster than one long-running agent.

---

## What the paper argues

Four ways to scale agents:

- **Solo** — one agent, long run. Eventually locks into local optima.
- **Fleet** — many independent agents, best-of-K. No idea sharing.
- **Swarm** — many communicating agents.
- **Relay** (their addition) — agents run until stuck, then wipe context and workspace, handing off *only* the best solution. Successors get the artifact, not the beliefs or the tuning scripts.

The core mechanism is **lock-in**: across 1,027 solo transcripts, agents produced 0 major architectural breakthroughs after the first $20, despite $6,490 of spend past that point. Not a context-window problem — a behaviour problem. Once an agent starts polishing rather than searching, it almost never leaves that mode. Each architecture has a ceiling, so progress eventually demands backtracking: accept a worse score now to escape a polished dead end.

Relays fix this by amputation, not persuasion — and even they suffer "plasticity decay": odds of discovering a given unfound idea fall 17% → 5.6% → <1% → 0% across relay legs. So swarms of relays eventually win, edging ahead around $350 of spend (p = 0.31–0.46, admittedly weak).

## Key quotes

> "Single-agent sessions produced 0 major architectural breakthroughs after the first $20 (despite $6,490 of spend past that point)."

The single most quotable number in the piece. It reframes the speed-vs-cost tradeoff in prior work (Ord, Anthropic, METR, Epoch): earlier studies finding swarms merely trade cost for speed may have been measuring solos that got *prematurely stuck in an avoidable way*.

> "Skills don't work, harnesses do."

They built a skill encoding known autoresearch heuristics — it had no measurable effect. Under nanoclimb, with none of those instructions in the prompt, the exact same behaviours emerged, because wiping the tuning scripts made them the rational thing to do. This is the paper's sharpest practical lesson and an argument against the whole genre of behavioural prompting.

> "When we gave a fresh agent the old workspace with the tuning scripts still in it, it never made a structural breakthrough (0%, versus 27.8% when it received only the clean code file)."

Tools outlive memory. The agent's own accumulated scaffolding is a trap: token-heavy, and it anchors every successor to the incumbent architecture. "Context hygiene" usually means what you *add*; here the whole payoff is what you *destroy*.

> Swarms "performed best when agents could not communicate directly with each other, other than passing along their best solution."

Counterintuitive and lightly supported (small sample, not statistically significant) — but if it holds, it says coordination bandwidth in agent swarms is mostly a vector for anchoring, not for collaboration. Human intuition from team collaboration points the wrong way.

## Key themes

#concept #pattern #harness

- **Lock-in and plasticity decay** — the failure mode isn't compute or context length; it's that optimising and exploring are modes agents don't switch out of voluntarily.
- **Relays as scheduled forgetting** — institutional amputation as a design primitive, not a bug workaround.
- **Superlinear scaling on hard targets** — swarm overhead is a fixed cost you recoup only when the alternative is a solo stuck on the wrong architecture.
- **Harness over prompt** — structure elicits behaviour that instructions can't.

## Opinionated take

This is one of the better empirical pieces on multi-agent scaling: real money spent, transcripts released, effect sizes and p-values disclosed, and a scaling law with fitted parameters rather than vibes. The honesty about weak statistics (p = 0.31–0.46 on the headline superlinear claim) is refreshing, though it does mean the most exciting claim rests on the thinnest evidence.

The deeper point the authors under-sell: the relay is essentially **structural forgetting as a first-class harness mechanism**. Everything in their results — the $20 idea frontier, the toxic tuning scripts, the plasticity decay curve — says the binding constraint on long agent runs is not capability but *commitment*. A solo agent is an investor who can never sell; a relay is forced profit-taking. That this maps so cleanly onto portfolio theory (diversification beats concentration when individual bets have unknowable ceilings) suggests the scaling law is less about LLMs than about search under uncertainty, and would probably partially reproduce with human teams.

The "skills don't work, harnesses do" finding deserves its own paper. It implies a whole class of prompt engineering is retroactively pointless: if the environment makes the right behaviour obvious, you don't need to ask for it — and if it doesn't, asking doesn't help.

## Related pages

- [[Towards a Science of Scaling Agent Systems (arXiv Paper)]] — this paper directly extends that line: it adopts Ord-style exponent frameworks and complicates them by modelling lock-in and diminishing returns, showing why single-exponent summaries understate swarms on hard targets.
- [[Scaling Long-Running Agents]] — a direct counterweight: where that thread works *with* the long-running agent's accumulating state, this paper shows the accumulation is the failure mode, and amputation beats accompaniment.
- [[Swarm Skill]] — an instance of the "skills" half of "skills don't work, harnesses do": a prompt-level swarm pattern, whereas nanoclimb gets the same behaviours from harness structure alone.
- [[Agent Memory and Context]] — strengthens the case that context wiping, not memory accumulation, is often the win: tools outlive memory and the residue anchors successors to dead architectures.

---
*Sources: [[raw/swarm-scaling-laws]], [[summary/swarm-scaling-laws]]*
*Last updated: 2026-12-29*
