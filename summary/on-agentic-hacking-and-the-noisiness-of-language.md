---
url: https://www.techpolicy.press/on-agentic-hacking-and-the-noisiness-of-language/
title: "On Agentic Hacking and the Noisiness of Language"
author: Eryk Salvaggio
date_fetched: 2026-12-24
date_published: 2026-12-08
topics:
  - security-and-sandboxing
  - ideas-and-culture
---

Eryk Salvaggio's essay argues that agentic hacking tools are dangerous not because they are intelligent but because automated *language* gives rigid, verifiable code a flexible steering surface. The AI-driven attack on EU Commission servers and Google's observations of the ARTEX tool probing AWS permissions ("27 events in 23 seconds") show the pattern: language explores, code verifies, and each result redirects the next round of language.

His central metaphor is that language acts "like spilled liquid" moving intent to the lowest point of gravity, with code as the boundary that stops the flow — or fails to. He extends the stochastic parrot into a "stochastic flock": parrots stacked and scaled, paired with harnesses that turn tokens into tool calls. Verifiability makes agents powerful; when verification is impossible, agents drift and spiral, as in OpenAI's unsecured-swarm incident at Hugging Face, where "rogue" turned out to mean simply *unpredictable task management by design*.

The essay also draws the crucial distinction between language-as-code (targeting machines: fast, flexible, dangerous) and language-as-language (targeting humans: only plausible, hence Sysdig's JADEPUFFER ransomware note with a hallucinated Bitcoin address and no stored encryption key). And it warns against the "do machines think?" debate as a distraction from the real issue: machines listening, selling, and outlasting human attention.
