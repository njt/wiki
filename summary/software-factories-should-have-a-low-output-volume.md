---
url: https://www.seangoedecke.com/software-factories-should-have-a-low-output-volume/
title: "Software factories should have a low output volume"
author: Sean Goedecke
date_fetched: 2026-12-13
date_published: 2026-12
topics:
  - software-engineering-craft
  - agent-coding-workflow
---

Sean Goedecke takes aim at the implicit assumption behind most "software factory" discussion — that an agentic system automating the full engineering loop should ship a torrent of code, and that the interesting problems are tooling for 100x/1000x PR volume and review-at-scale. He asks a simpler question: once the migrations and megaprojects are done, where would thirty million lines of useful code per day come from?

His evidence is career-shaped: the highest-impact features he has shipped took a couple thousand lines each, and most bugfixes were a line here or there. Good products win on a small, curated, polished feature set, and the bottleneck was never generation capacity — it was taste, design, and judgement about what users care about. Extra volume of code was never the constraint.

So his ideal factory inverts the usual picture: generate a ton of code *internally*, iterate, and emit one small, actually-good PR a day. He carves out an exception for megaproject rewrites and some greenfield work, but argues most big-tech work is stewardship of successful projects, where having the *right* software is fantastically valuable and having *more* software is occasionally useful at best. Spending millions of dollars of tokens targeting volume would be, he says, a catastrophic mistake.
