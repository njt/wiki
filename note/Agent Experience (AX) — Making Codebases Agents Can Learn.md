# Agent Experience (AX) — Making Codebases Agents Can Learn

Diwank's essay names AX — agent experience — as the third design discipline after UX and DX, and delivers fifteen principles for making a codebase legible to coding agents, each grounded in "in practice" examples and stress-tested against 1,107 practitioner stories with open disagreement counts rather than assertions.

---

## What it argues

Software was designed for users (UX), then for programmers (DX); now a third collaborator reads the repo, runs the tests and writes the code, and deserves the same deliberate design. The essay's disarming move is to claim most AX "is good engineering, held to a stricter standard" — the habits that help humans help agents too, but must carry more weight because an agent "can arrive with no memory of yesterday's discussion."

Two costs govern everything: **verification** (if the agent spends five minutes and you spend an hour reviewing, most of the work is still yours) and **reversibility** (a mistake fixable in a minute today may take days once other work depends on it). Five agent-specific failure modes explain why the standard is stricter: implicit context, pretraining bias, harness dependence, no sense of time, and unusual strengths (tireless, parallel, but only when requirements are complete and self-checkable).

The fifteen principles are all repo-side moves: document tools where the agent is already looking *and say when they don't apply*; make the obvious first command run with no flags; declare departures from familiar command behavior at the point of use; keep each rule in one place beside its code; show examples of work you like *and work you rejected*; record which decisions are settled and which need asking; keep shared rules in one implementation; give agents isolated playgrounds; make undo surgical; make effects observable against the request; stop the change author from weakening the check; separate unrelated decisions into separate commits; make failed workflows idempotent; leave handoff notes with state, constraints, failed paths and the next step; turn every bug into a regression test.

---

## Key quotes

> "Agents rarely failed because the code was too hard. More often, they were missing something that was said in an earlier conversation and never made it into the repository. The work looked finished and the tests passed, but it wasn't what we'd asked for."

This is the essay's diagnosis in one breath, and it cuts against the usual "make the code simpler" advice: the failure is *context loss*, not complexity. Tests passing while the requirement is wrong is the exact gap verification-as-tests can't close.

> "If an agent spends five minutes making a change and we spend an hour reviewing it, most of the work is still ours."

The cleanest statement of the verification asymmetry that the whole review-bottleneck literature circles around. Worth pairing with [[Agentic Verification]] and [[Review AI Coding-Agent Work Without Losing the Next Step]].

> "A mistake we could fix in a minute today may take days to undo once other work depends on it."

Reversibility as a first-class design cost, not an afterthought. Note how few other sources in this wiki treat *undo* as a design problem — most treat verification as the only gate.

> "If a patch changes a function and its tests, run the original tests against the new function too. Show the reviewer which expectations changed."

The anti-goodharting principle: the author of a change shouldn't be able to make it pass by weakening the check. The essay admits this is the least-tested principle (1 agree, 17 related stories, almost no direct evidence) — which is honest, and also the reason it's valuable.

> "The agent will usually answer 'make it clean and modern' with whatever was most common in its training."

Pretraining bias as a *taste* problem, solved not with adjectives but with paired examples of accepted and rejected work — the same move as [[Design Language in Three Days (curiosity.ai)]]'s BRAND.md written for a reader with no eyes.

---

## Key themes

#concept #pattern #agent-coding-workflow #software-engineering-craft

---

## Analysis

The strongest thing here is the epistemic format, more than any single principle. Each principle ships with agree / only-sometimes / disagree counts drawn from 1,107 stories, and the essay explicitly says "each mark is a story… read them with some care." That is a rarity: most agent-workflow writing in this wiki is one practitioner's field report stated with confidence. This is closer to a survey with a known-error bar, and several counts are damning in an interesting way — "record settled decisions" carries more disagree than agree; "rules live once beside the code" is 13 only-sometimes against 5 agree; "observable effects" is 10 only-sometimes against 3 agree. The honest read is that these are *directions*, not settled laws, and the disagreement data is itself the contribution.

The second strength is the placement of the burden. The essay never says "prompt better" or "pick a better harness"; every principle is a change to the *repository* — its commands, comments, tests, commits and handoff notes. That inverts the usual framing where the agent is configured to cope with the codebase. Here the codebase is configured to be learnable. It's the same inversion as [[Code Cleanliness and Coding Agents]] (cleanliness as an agent-performance lever) and [[The GUS Stack — Go, Unix, SQLite]] (choose training-data-dense boring tech so agents are idiomatic on the first try), but generalized from stack choice to every artifact in the repo.

Where it's weak: the principles are stated at a level of abstraction that makes them easy to agree with and hard to act on without the "in practice" examples doing the real work — and those examples are toy-scale (an import with three contacts, a search box commit). There's no evidence any of this survives a 70k-line production codebase except one passing mention. And the essay's own admission that agents "often read [the commands] and run the familiar one anyway" quietly undermines the documentation principles: writing things down is necessary but the agents' compliance is the unsolved half. The five named failure modes (especially *harness dependence* — what the agent sees depends on the program running it) deserve a whole essay of their own and get two sentences.

The reversibility thread is the most original and the least picked-up elsewhere in this wiki. "Restoring last week's backup would also wipe out a week of unrelated work" — designing for *surgical* undo, and recording enough state to undo one change without resetting the world, has obvious kinship with [[Agents and Acquiring Debt]]'s comprehension-debt framing but is a genuinely distinct design requirement that almost nobody else is writing about.

---

## Relations

- [[AXIS — Netlify's Agent Experience Measurement Framework]] — Netlify named AX as a *measurement* discipline for agent-facing platforms; this essay is the codebase-side complement, and where AXIS scores the surface an agent meets, these principles are what would raise the score. The two together suggest AX is becoming a named field with both a rubric and a practice.
- [[Code Cleanliness and Coding Agents]] — SonarSource's minimal-pair study gives the quantitative version of this essay's qualitative claim: repo-side properties (cleanliness, decomposition) measurably change agent token cost and revisitation. This source strengthens it by extending the lever from code style to every repo artifact.
- [[The GUS Stack — Go, Unix, SQLite]] — Zoschke's prescription (boring, training-data-dense tech) is one specific instance of this essay's pretraining-bias principle; this source generalises it and adds the paired accepted/rejected-examples technique for when you *can't* ride the training distribution.
- [[Review AI Coding-Agent Work Without Losing the Next Step]] — alterac.ai's handoff checklist is the reviewer-side twin of this essay's handoff-notes principle (state, constraints, failed paths, next step); reading both shows the same artifact specified from both ends of the handoff.

---
*Sources: [[raw/ax]], [[summary/ax]]*
*Last updated: 2026-12-25*
