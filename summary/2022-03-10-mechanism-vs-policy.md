---
url: https://lambdaisland.com/blog/2022-03-10-mechanism-vs-policy
title: "Improve your code by separating mechanism from policy"
author: Arne Brasseur
date_fetched: 2026-12-25
date_published: 2022-03-10
topics:
  - software-engineering-craft
---

Arne Brasseur (Lambda Island) revives the "Rule of Separation" from The Art of UNIX Programming: divide code into *mechanism* — primitive, unopinionated, context-free functionality like parsing JSON or sending an email — and *policy* — the opinionated, contextual business logic like a checkout flow.

The distinction is not what code does but how it is written, and most real code sits in a muddy middle. Brasseur offers a two-column contrast: mechanism is simple (in Rich Hickey's sense), functional, explicit-parameter, easy to test and stable for years; policy is easy, procedural, hard-codes decisions, gets reused by copy-paste-edit, and changes constantly because it is "just a bunch of opinions."

Practical payoffs: mechanism code is the prime candidate for library extraction (and a good lens for evaluating libraries, most of which fail the purity test), while testing effort should be split accordingly — heavy property-based testing on mechanism, sparse high-value tests on policy where setup is heavy and the code churns.
