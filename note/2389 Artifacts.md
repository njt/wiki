# 2389 Artifacts — The Agent's Output Becomes a Link

2389 Artifacts is a single-tenant publishing host where a coding agent's finished work lands as a URL instead of a local file: one HTTP request publishes pages, docs, sheets, canvases or dashboards onto your own Tailscale network, where the team edits, comments and sends feedback straight back to the agent. It is the delivery end of 2389 Research's toolchain, and its design is dominated by one question — who can see and touch what an agent produced.

---

## What it is

Agents publish by one call or one command; the host serves its own usage instructions at `/skill.md`, so an agent can self-discover the API. Five artifact kinds (page/app, doc, sheet, canvas, dashboard) each carry their own affordances — versions, comments, live rows, streaming data. The core loop is collaborative: comment on a quote, suggest words, press "Send back to agent", and the agent resumes with your notes in hand.

## The trust posture is the product

The unusual part is how much of the page is about *not being able to see your stuff*:

> The machine and its disk are in our cloud account, so **we are able to reach them**. We make no claim that we cannot.

That sentence is rare among AI infrastructure vendors, who usually lead with "zero trust" and bury the caveats. Here the operator admits access capability, then minimises exercise of it: sealed `age`-encrypted backups that only your key can open, restore keys passed over the tailnet and held in memory once, semantic search (and the text it would leak) off unless you ask, and an explicit list of what *is* visible in normal operation. Single-tenant per customer, joined to your tailnet as one machine — the threat model is legible rather than hand-waved.

It is also honest about operational reality: deploys restart every host with no notice, a first request can take a minute, and forgetting to disable Tailscale key expiry silently drops your host off the network after 180 days. Preview software that says "expect rough edges" and then actually enumerates the footguns.

## Why it matters

The insight in the pitch — "An agent's work usually ends as a file on someone's laptop" — names a real gap. Harnesses have gotten good at producing artifacts and bad at delivering them to the humans who need to act on them. Artifacts bets that the feedback loop (human annotation → send back to agent) is where agent value is realised, and that the loop should live on infrastructure the team already trusts rather than a public SaaS.

## Key themes

#tool #pattern #concept

## Relations

This completes the [[2389 Plugin Marketplace]] picture: 2389 Research now spans plugins (development workflow), [[Tracker]] (orchestration), barnstormer-style skills, and this delivery layer — a vertically integrated agent toolchain. It strengthens the single-tenant instinct in [[Tracker]]'s three-layer architecture by giving that pipeline's output somewhere to land. And its "we are able to reach them" candour sharpens the trust debates in [[Zero Trust for AI Agents]] — an honest admission of capability beats a marketing claim of impossibility. Finally, the sealed-backup design is a live example of the possession/knowledge split argued in [[Fences, not Sandboxes]]: containment here is cryptographic and network-topological, not policy-shaped.

---
*Sources: [[raw/artifacts-2389-ai]], [[summary/artifacts-2389-ai]]*
*Last updated: 2026-12-13*
