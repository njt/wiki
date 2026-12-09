# Confessions of a Good Samaritan Coder

dgt's confession: he is one of the people flooding open-source projects with AI-assisted issues and pull requests, and he thinks that's a good thing — provided each contribution lands "the way good QA does — from someone on your side." The essay braids a career of drive-by bug reporting with a case for agents as free QA and as the replacement for the human project ambassador.

---

The piece opens with a war story: a new hire from solo freelance work took QA's bug reports personally, and had to be taught that QA is on your side. dgt generalises this into the frame for the whole AI-contribution debate — projects shutting off submissions, slop and malice mixed in with real finds — and stakes out the contributor's side of it. He has been filing drive-by bug reports since the GitHub era made the barrier trivial ("Free QA FTW!"), to the point where he gets replies on decade-old tickets like little presents.

The craft core is about what makes an AI-assisted contribution not-slop:

> "The best thing you can hand a maintainer is a failing test that reproduces the bug. It proves the problem is real, shows exactly what your fix does, and is the clearest signal that your PR isn't slop."

This is the whole etiquette in one sentence: evidence over output. He sometimes spins up a fresh repo just to make the case in a ticket — reproduction as a deliverable.

> "Meanwhile, I forked the session and had it see if this was a bug in pg8000 itself, and if so, to file a bug report upstream. Three minutes later, it had found the exact issue and how to fix it."

The pg8000 anecdote is the new economics in miniature: a work incident becomes an upstream contribution as a side branch of the fix, in a library the author "knows very little" about beyond "a solo developer supports millions of downloads." Drive-by contribution used to require familiarity; now it requires curiosity and a fork of the session.

> "This time, my ambassador was an agent. It read the specs, walked me through unfamiliar codebases, and pointed out where I could be useful. That used to take a patient human with spare time. Now anyone can have one on call."

The "agent ambassador" is the essay's most interesting cultural claim: the onboarding role that stewards of OpenFaaS and gedit once filled has been productised. Deep familiarity with a project's stack is no longer the entry ticket to contributing.

## Key themes

- **AI contributions as free QA** — the same animosity dynamics as human QA, and the same resolution: good faith plus evidence. #concept
- **Failing test as anti-slop signal** — reproduction is the currency of trust with maintainers. #pattern
- **Agent as ambassador** — onboarding into unfamiliar codebases is now an agent's job. #concept #pattern
- **Etiquette of the good samaritan** — follow up on issues; see PRs through to merge. #pattern

## Opinionated take

This is the strongest counterpoint I've read to the maintainer-side gloom, and it works because it concedes everything the pessimists say before making its ask. It pairs almost perfectly with [[I Don't Want Your PRs Anymore]]: that essay says finished code from strangers is worthless because generation is free and review isn't — this essay agrees, and its practical advice is exactly the redirection DPC asks for (bug reports, failing tests, prototypes with investigation attached). The disagreement is only in tone: dgt believes gratitude is the median outcome ("So far, everyone has been grateful"), while DPC writes as if the trust cost alone justifies closing the gate. Both can be true at different projects.

It also complicates [[Zero-Cost Fallacy of Open Source]], which frames AI as pure accelerant on the maintainer-burnout fire; here the same flood is recast as unpaid QA capacity for precisely the solo-maintainer, millions-of-downloads projects that Ford and Gall worry about. And the "failing test as the clearest signal your PR isn't slop" is the contribution-side mirror of [[Vibeproving for Bug Finding (Sarkar)]], where 124 agent-found OCaml bugs were only valuable because each shipped with a deterministic reproducer — both land on the same standard: no bug report without a checkable repro. Finally, his TDD-with-agents stance ("super effective... for now") fits squarely in the [[Getting Claude to QA Its Own Work]] lineage of making the agent produce its own evidence.

---
*Sources: [[raw/2026-12-06-good-samaritan-coder]], [[summary/2026-12-06-good-samaritan-coder]]*
*Last updated: 2026-12-10*
