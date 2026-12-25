---
url: https://humorless.github.io/posts-output/tdd-policy-mechanism
title: "TDD Won't Separate Policy from Mechanism"
author: humorless (unnamed on site; a Clojure developer)
date_fetched: 2026-12-25
date_published: 2026 (undated)
topics:
  - agent-coding-workflow
  - claude-code
---

A Clojure developer's essay on a coupling that TDD catches and tests reward: the mixing of *policy* (subjective decisions — which model, how many retries, what tax rate) into *mechanism* (the objective part everyone would write the same way). Side-effect/pure-function separation comes free with TDD because unseparated effects make tests hard to write; policy/mechanism separation does not, because mixed policy makes tests *easier* to write (fewer parameters). So nothing in the test loop reminds you.

The author's fixes are all process-shaped. First a Claude Code skill, `/clj-refactor`, which critiques code and — he found — surfaces the same policy-mixing objections his mentor Arne Brasseur used to make during review. But a skill you must remember to run "needs too much human intervention." The deeper move: Superpowers is a *process* whose steps call each other (brainstorm → plan → execute with TDD and review loaded in turn), and since LLM output is conditioned on the context already produced, that chain works "a lot like chain of thought, scaled up to the whole development process." So he built **skill-patch** — a tool that patches skills at load time without forking — and used it to inject policy/mechanism checks into every Superpowers step: find changeable decisions at design time, require mechanism to take policy as parameters when planning, deliberately avoid production values (e.g. test retries with 2 and 5, not 3) when testing, re-check at review. A tiny controlled experiment (3 runs per group, hard-code a limit, see if tests catch it): without the patches the tests missed it every time; with them, they caught it every time.

The piece plugs skill-patch (Claude Code and the Clojure agent kmet) and its `policy-mechanism` example patch.
