---
url: https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices
title: "Towards safer frontier AI development: our first technical best practices"
author: AI Security Institute (AISI)
date_fetched: 2026-12-13
date_published: 2026-12
topics:
  - guardrails-and-feedback-loops
  - security-and-sandboxing
---

The UK AI Security Institute publishes the first drafts of three technical best practices for frontier AI development: monitoring of high-risk internal deployments, transparency on AI R&D automation, and risk documentation for high-stakes activities. They are framed as "documents for discussion," developed in consultation with frontier labs (Anthropic, Google DeepMind, Meta, OpenAI, METR and Guidelight are thanked for input on earlier drafts) and designed to support commitments like the White House Accord on Super Intelligence.

The method is notable: rather than prescribing mechanisms, each practice asks developers to make **falsifiable safety claims**, justify them with evidence, submit to independent verification, and disclose as openly as sensitivity allows. Verifiable claims set what must be shown; concrete technical approaches describe what can be shown today. AISI lists six design aims (proportionate, feasible, necessary, compatible, protective of sensitive information, effective) and says it prioritises effectiveness when they conflict.

The three areas were chosen where established practice is least developed. Monitoring matters most during training and internal use, and AISI flags that techniques like reading a model's reasoning may become less reliable as systems improve — so the practice requires demonstrating that harmful activity would be detected and stopped *even if the system tried to avoid detection*. The transparency practice covers standardised measures of capability-improvement speed, how much of AI R&D is automated, and acceleration-response plans. The risk documentation practice extends the safety-framework habit (pre-deployment assessment) backwards to high-stakes decisions like large training runs: documented risks and safeguards before starting, independent review, a named senior person accountable for accepting the risk, and live updating as evidence changes.

AISI is explicit that following the practices would not on its own manage frontier AI risk nor certify a developer as safe; the goal is to "agree what good practice looks like" and then see it used.
