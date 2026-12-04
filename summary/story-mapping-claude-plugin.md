---
url: https://jpattonassociates.com/story-mapping-claude-plugin/
title: "Story Mapping: A Claude Plugin"
author: Jeff Patton
date_fetched: 2026-12-04
date_published: unknown (late 2026)
topics:
  - claude-code
  - specifications-as-the-product
---

Jeff Patton — the author of *User Story Mapping* — has released a Claude plugin for story mapping, and this post is the field notes from shipping it. He opens with the self-deprecating admission that he broke his own rules: he didn't survey the existing story-mapping skills (he appends a review table of a dozen of them anyway), he didn't story-map his own plugin before building it, and he didn't build an MVP — the plugin ships with **16 skills**, which he concedes is "not quite a MINIMUM viable product."

The heart of the piece is Patton's worry about what AI-generated story maps do to his life's work. His most-quoted line is "Shared documents aren't shared understanding": when Claude digests a big requirements document and produces a map, nobody is clear who now understands what. He watched a friend's Claude distill a messy PRD into a shockingly good map — but only counted it as valuable because the human then used the map to build shared understanding *with the client*. So his plugin is deliberately annoying: it forces you through framing, user understanding, and agreement before it builds the map, questions your assumptions, tracks how many assumptions it has made for you versus you made yourself, and repeatedly asks "How confident are you that this will work?" You can tell it to move on — "sometimes begrudgingly."

He also describes what the plugin does well: an evidence board (HTML, Claude's whiteboard, nominally Miro/FigJam), personas, a design comic, a narrated "bad book chapter" scenario, and a PDF take-home summarising the session. It starts from material you feed it, and manages a question queue so you don't lose track of what you haven't answered. And he practices what he preaches on release-to-learn: the plugin asks to share usage back and offers to talk. The appendix reviews eleven competing story-mapping skills and Jira/Miro apps, with candid takes ("Homework, basically").
