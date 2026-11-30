# Show Me — a Skill for Compact Visuals

Dex Horthy's `show-me` skill (HumanLayer, August 2026) is a one-skill answer to a problem the whole field complains about: coding agents answer simple questions with walls of jargon-dense prose. The skill steers the agent to communicate in compact visual forms instead — component trees, call stacks, mermaid diagrams, annotated file trees, pseudocode, type signatures, diff-syntax overlays, and HTML explainers. Its most important use isn't cosmetic: it targets program design, where you argue about the *shape* of code with the agent before it writes any.

---

## What it does

`npx skills add humanlayer/skills --skill show-me`, then invoke `/show-me` or just say "this is too much content. show me." The skill catalog is a set of concrete shapes:

- **Component trees** — frontend structure with state hooks and module boundaries kept, everything else elided.
- **Call stacks** — Dillon Mulroy's flat indentation of an orchestration flow (`handleCreateSession → validateRequest → SessionStore.insert → …`), so cheap that tanish built a tool to compute them straight from the AST.
- **Diagrams** — mermaid when the chat supports it; state and sequence diagrams preferred.
- **File layouts** — a shallow tree, one line of responsibility per entry.
- **Pseudocode** — for algorithmic work, including failure paths.
- **Types and signatures** — "the shape of the code before any of it exists," too internal for an architecture doc but exactly what agents get wrong.
- **Diff syntax** — the cleverest entry: `+`/`-` markers applied inside trees, call stacks, and file layouts, so a review can show what *changed* in a structure rather than re-dumping it.
- **HTML mockups and explainers** — HTML has replaced Figma for HumanLayer's prototyping; the agent can inline HTML directly in assistant responses.

## The complaint it answers

Horthy opens with the consensus that agents "got more intelligent on paper" while the reading experience got worse — Yishan, Mario Zechner (creator of pi), and Connor from Replicas all venting about prose walls, and Dillon Mulroy's `/bro` skill whose entire content is: *"Restate your last message. Stop using jargon and speak coherently. State it more simply and concisely, like one human talking to another."* His diagnosis is blunter: the voice and "soul" people liked about Claude has been "flushed out in the RL dungeon."

## The theory: intuition over attention

The design borrows Coda Hale's talk on intuition vs. attention in infrastructure systems: analyzing text is hard and exhausting; your visual cortex was trained over millions of years to process rich visual information effortlessly. "Just as an axe must fit the human hand to be useful, software must fit the human mind to be useful." A skill that changes the *output format* is a remarkably cheap intervention for that — no new tooling, just a prompt-level nudge toward a different representation.

## Key quotes

> "the thing people used to love about claude - its voice, it's personality, its 'soul' has been flushed out in the RL dungeon"

The RL-training critique in one line. It frames the skill as a compensatory layer: if post-training optimizes away readability, a user-side skill can push it back.

> "You should be discussing the shape of the code (the types, the signatures, the call stacks) before agents get to work on writing it."

This is the real thesis. The visual formats aren't about prettier chat; they're the medium for the design conversation Horthy elsewhere insists must happen before generation ([[Harness Engineering is not Enough]]).

> "analyzing information is hard and exhausting / your visual cortex was trained over millions of years to process rich visual information effortlessly / optimize tools accordingly"

Coda Hale's argument applied to agent output. Human attention is the scarce resource in an agentic workflow, and every wall of prose taxes it.

## Analysis

The smart thing about `show-me` is that it treats agent verbosity as a *representation* problem, not a tone problem. `/bro` asks the model to talk like a human; `show-me` asks it to stop talking and draw. The diff-syntax overlays are the standout: a `+` line inside a call tree communicates a structural change faster than any prose changelog, and it composes with review — you can run `/show-me` over a large PR to decide where to dig in.

It's also honest about limits: mermaid diagrams are admitted to be "sometimes still slop," and the visual formats cover structure (what exists, how it connects) far better than logic or behavior. The interaction model, like others in the visual-feedback genre, covers the visible surface.

The deeper claim is continuity with Horthy's program-design argument. If the shape of the code is agreed on in types, signatures, and call stacks *before* generation, the skill is not a nicety — it's a cheap specification stage. That makes it a sibling of spec-driven tools, just with types-as-spec instead of documents-as-spec.

## Related pages

- [[Harness Engineering is not Enough]] — Horthy's own talk arguing the four-stage upfront planning workflow; `show-me` is the concrete communication layer for its program-design stage, and the skill article names it directly ("the phase many folks skip").
- [[Anatomy — a Skill for Claude Code]] — the opposite visual bet: instead of compact static shapes, build a full interactive mechanism; both are skills that change *what the agent renders*, and the contrast shows the design space spans terseness and immersion.
- [[Diagram Design]] and [[Common Diagram Mistakes]] — the craft guidelines for the "diagrams" entry of the catalog; `show-me`'s admission that mermaid is "sometimes still slop" is exactly the failure mode those pages catalogue.
- [[Matt Pocock Skills — Skills for Real Engineers]] — Pocock's `/teach` skill generates HTML explainers, which Horthy explicitly hat-tips; independent evidence that HTML-as-explanation is becoming a standard skill output format.

---
*Sources: [[raw/show-me-skill]], [[summary/show-me-skill]]*
*Last updated: 2026-12-01*
