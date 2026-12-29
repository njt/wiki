---
url: https://github.com/cmpnd-ai/dspy-side-questions
title: "SideQuestions: A DSPy Optimizer for System One Programs"
author: Cmpnd (compound engineering)
date_fetched: 2026-12-29
date_published: 2026-12 (v0.2 era)
topics:
  - coding-agents-and-frameworks
  - guardrails-and-feedback-loops
---

`dspy-side-questions` is a DSPy optimizer (`SideQuestions`, a `Teleprompter`) aimed at "system one" decision models like TypeSafe's Jev — fast, cheap, structured models that read an input once and answer many yes/no questions in parallel but cannot reason step-by-step. Its premise: a single-question decision program underperforms because the model spots clues but never connects them to the verdict, so the optimizer manufactures extra questions whose answers a small regression can use.

How a compile works: the student program runs on training examples and the user's metric scores each output; a reflection LLM (or a custom proposer) reads the mistakes and proposes yes/no side questions — prompted as a "twenty questions where you must write all questions up front" game; GEPA evolves candidate question lists; each candidate gets a per-field L1-regularized combiner fitted on metric targets; finally, on a held-out check set, each output field independently picks one of three options — keep the student's answer, re-anchor its decision parameters (threshold/cuts), or adopt the side-question combiner.

Reported results: up to +49 accuracy points on deception/classification benchmarks (hotel reviews 57→80%, Ghostbuster essays 51→100%, Beemo 50→78%), at ~2× cost and 1.0–1.2× latency, because Jev answers any number of questions against one shared state read in a single request — extra questions don't scale cost linearly.

The repo is a small (~2,900 lines including tests) focused Python package: `optimizer.py` (the compile loop and three-way per-field selection), `adapter.py` (GEPA adapter over a shared question list), `fitting.py` (cross-fitted combiner fitting and penalty selection), `combiner.py` (logistic/Lasso regressions over answer probabilities), `backend.py` (answer caching per example+question-list), `program.py` (`SideQuestionsPredict`, a drop-in `dspy.Predict`), plus a 733-line test suite and a rich `experiments/` directory with benchmark results.
