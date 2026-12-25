---
url: https://blog.greenflagged.dev/posts/2026-12-22-decoupling-software-experts-from-domain-experts/
title: "Decoupling software experts from domain experts"
author: Greenflagged (blog author unnamed on page)
date_fetched: 2026-12-25
date_published: 2026-12-22
topics:
  - agent-coding-workflow
  - specifications-as-the-product
---

A short essay arguing that agents have, for the first time, decoupled the software expert from the domain expert. Historically a developer had to master both the software stack (setup, databases, frontends, DevOps, distributed systems) and the business domain (the author spent six years learning gift-card accounting rules to design a database). Now a domain expert — a bowling enthusiast, a shop owner — can work with an agent in a tight feedback loop to build a working prototype without writing code.

The catch is graduation. Complexity does not equal value: a personal bowling score tracker is trivially simple and enormously valuable to its user, but syncing scores across twenty bowling centers introduces race conditions, timezones and data volume that add complexity without adding per-user value. The author's prescription is a new division of labor: the domain expert validates that the prototype solves the problem, then the prototype becomes a *software specification* that an experienced developer plans, architects and productionizes — with change requests specified from production software and validated by the expert before modification.

Also notable: the author rejects "throw away the prototype" advice as never having been economical, and notes agentic iteration made refining the prototype the viable path. "Working software (as verified by the domain expert) is the measurement of success."
