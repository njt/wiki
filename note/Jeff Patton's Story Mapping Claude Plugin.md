# Jeff Patton's Story Mapping Claude Plugin

Jeff Patton — the *User Story Mapping* author — ships a 16-skill Claude plugin for story mapping, then uses the release post to worry, in public, that AI-generated story maps manufacture the *artifact* of his method while skipping the thing it exists to produce: shared understanding between humans. His fix is an adversarially inquisitive plugin that interrogates you, tracks its own assumptions, and grades your confidence — annoying by design.

---

## What the source argues

Patton wrote the post as a release-to-learn confession. He broke every rule he preaches: he didn't study the competing skills first, didn't story-map his own tool before building it, and shipped far beyond MVP ("16 skills. Not quite a MINIMUM viable product, is it"). But the substantive argument is about what happens when Claude reads a "BFD" (Big Document) and emits a story map:

> "If Claude reads a BFD (short for Big Document) and builds a map, who's got shared understanding with who? Did you understand the document? Do you have shared understanding with the author? Does the map really reflect it? Do you and Claude have shared understanding? Not sure."

This is the book quote that made his career — "Shared documents aren't shared understanding" — aimed at his own new product. His friend Paul's Claude-built map was only valuable because *Paul then used it with his client*; the map is a prop for a conversation, not the deliverable. Patton's fear is that people will "forget how important that is."

His design response is to make the agent deliberately obstructive:

> "It'll force you through the whole process… It's freakin' annoying. But, if it gets too annoying, just tell it to keep its assumptions and move on. It will. Sometimes begrudgingly."

And on the plugin interrogating his own ideas:

> "I thought it was a great idea. And, effing Claude succeeded in making me question lots of assumptions I'd been making… it made my idea much better than I thought it could be."

The plugin keeps a tally of assumptions it made for you versus assumptions you made, and "if it's a lot, it'll just barely stop short of telling you that you may be making a big mistake." It repeatedly asks "How confident are you that this will work?" — which "bugs" him too.

## Key themes

#concept #tool #pattern — shared understanding as the product of a planning artifact, not the artifact itself; the agent as interrogator rather than generator; process enforcement encoded in skills.

## My take

This is one of the most self-aware plugin-release posts you'll read, and the candour is doing real work. A vendor selling AI story mapping would say "AI does your story maps!" Patton, the method's own author, says: AI can produce the map in seconds, and that is precisely the danger — a rendered artifact *feels* like shared understanding the way a filled-in template feels like a decision. His 16-skill countermeasure is the opposite of the usual agent-as-efficiency pitch: the agent's value is that it's an inexhaustible, slightly infuriating questioner with a perfect memory of your unexamined assumptions.

That said, the post quietly undercuts itself. He admits he didn't follow his own process, shipped a non-MVP, and suspects he duplicated Dean Peters' existing product-management skills "not quite as thoroughly." The 16-skill sprawl is itself a BFD in plugin form — the exact pathology his method warns against, committed by its author in real time. The honest reading is that the post is Patton using his own release to learn, live. Which is exactly what he claims.

There's also an unstated gap between "the agent asks good questions" and "shared understanding exists." Claude can track assumption counts and ask for confidence, but the understanding still has to happen between the humans at the end of the session — the plugin can only refuse to let you skip that step.

## Relations

Patton's plugin is the product-discovery cousin of [[Grill-with-docs (Pocock Skills)]]: Pocock's grilling skill stress-tests a *plan* before code exists, Patton's plugin stress-tests a *product idea* before a backlog exists — both encode "the agent interviews you until shared understanding, and writes the durable artifact as it goes," and both face the same failure mode of weaker agents skipping the confirmation gate. It strengthens [[Matt Pocock — Grill Me, Then Go AFK]]'s thesis from the discovery side: the interrogation-before-execution inversion isn't an engineering-workflow trick, it's now the shape of product thinking too. And it nuances [[Organizing Claude Code for Product Work]] with the veteran's warning: a Claude plugin can carry process, but it can't manufacture the human-to-human understanding the process exists to produce — and even the method's author ships a non-MVP blob of 16 skills when the tooling makes sprawl free.

---
*Sources: [[raw/story-mapping-claude-plugin]], [[summary/story-mapping-claude-plugin]]*
*Last updated: 2026-12-04*
