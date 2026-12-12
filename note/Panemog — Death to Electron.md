# Panemog — Death to Electron

Panemog is a tool (or at least a manifesto for one) that runs coding-agent CLIs like `claude` and `codex` natively in Zellij instead of inside an Electron GUI wrapper, arguing that terminal-native agent harnesses are lighter, faster, and freer of wrapper-developer bottleneck. The fetched page is a single screed section, so this note treats it as a position statement.

---

## What it argues

The page's only section, "01 / Death to Electron," positions Panemog against the wave of GUI agent apps:

> Shoving `claude` and `codex` into some TypeScript YouTuber's 400 MB Chromium cage with a React sidebar and a soyface thumbnail is peak cucked behavior.

The argument has three prongs: memory weight (a Chromium runtime just to drive a CLI), dependence on a wrapper maintainer's release schedule, and the claim that agent CLIs are already the right interface — the GUI is "a crutch for people who fear the shell."

> Panemog runs your stock CLIs natively in Zellij with zero RAM tax and zero waiting on some wrapper dev to cut a release.

## Key themes

#tool #concept — the note is about a tool whose whole pitch is a design principle: harnesses should compose around the CLI, not reimplement it.

## Take — opinionated

The underlying point is correct and the delivery is deliberately obnoxious. Every serious agent harness write-up in this wiki eventually rediscovers that `claude` and `codex` are already well-designed CLIs, and that a GUI adds a translation layer the agent never asked for. Electron wrappers really do cost hundreds of megabytes and really do lag behind the CLI they wrap. But the screed overclaims: "zero RAM tax" is only true relative to Electron, not relative to doing nothing, and Zellij itself is a heavyweight multiplexer with a WASM plugin runtime — see [[Zellij]]. The page also promises more than it delivers: one section, no features, no download. It's marketing in the shape of a manifesto, and the sneer ("soyface thumbnail") is doing the work an actual feature comparison should do. Still, as a flag planted in the terminal-vs-GUI debate, it's a usefully extreme articulation of the terminal-first position.

## Relation to the wiki

- Strengthens [[Zellij]]: Panemog is a real-world bet that Zellij — not tmux — is the right substrate for agent workspaces, which is a notable endorsement given Zellij's WASM-plugin architecture.
- Complicates [[Rootshell Terminal]] and [[ttmux]]: those are terminal-first agent setups too, but Panemog frames the choice as ideological (death to Electron) rather than ergonomic, raising the stakes of what would otherwise be a tooling preference.
- Nuances the general agent-harness question in [[Harness Engineering]]: the manifesto insists the harness should be thinner than the CLI, pushing against the industry trend of ever-elaborate wrapper layers.

---
*Sources: [[raw/panemog-pdl-wtf]], [[summary/panemog-pdl-wtf]]*
*Last updated: 2026-12-13*
