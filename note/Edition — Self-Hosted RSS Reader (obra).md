# Edition — Self-Hosted RSS Reader (obra)

The product page for Jesse Vincent's Edition: a self-hosted RSS reader that clusters overlapping feeds into dated, cited front-page briefings, runs as one Go binary over one SQLite file, works offline-first on phones, and keeps AI strictly optional behind an API key.

---

Edition is a statement about what personal software should feel like. The reading loop: a front page of cited multi-source briefings (same-story coverage clustered), inline expansion of full articles, topic streams defined in plain English. The tuning loop is the most opinionated part — "More/Less" folds noisy items into a muted one-line strip *without marking them read*, so history stays honest and nothing disappears. Ranked order by default, one keystroke to pure chronological, Google-Reader-grade keyboard navigation with no accordion jumps.

The architecture is deliberately anti-platform: one static Go binary with an embedded React app, SQLite in WAL mode + FTS5 + an in-process vector index, and "back up decades of reading history by copying `edition.db`." A Web Worker syncs front page, streams, full-text articles, and the Saved queue into IndexedDB for genuine plane-mode reading with automatic reconciliation. Auth is WebAuthn passkeys over Tailscale HTTPS or localhost, plus RFC 8628 device codes for CLIs; migration honors incumbents (FreshRSS SQLite import with read state, OPML 2.0). AI — briefings, topic discovery, Previous Coverage — is a bolt-on requiring a separate "LunaRoute" key; the core reader needs zero API keys.

---

> "Mark a post, story cluster, or whole topic More or Less. Stories you tune down fold to a quiet one-line muted strip without marking themselves read."

The small print carries the philosophy: quieting is a presentation change, never a data change. Most "declutter" features conflate hiding with deleting; Edition refuses that conflation, which is what makes the timeline trustworthy.

> "Classic Google Reader keyboard speed. Summaries open inline as one continuous river with no accordion jumps."

Invoking Google Reader is a deliberate act of lineage-claiming — the reader-as-tool era, before feeds became an algorithmic feed. The design targets skim speed as a first-class feature.

> "One container. One SQLite file. Yours to run. … Back up decades of reading history by copying `edition.db`."

The single-file guarantee is the whole self-hosting pitch compressed into a sentence. Decades of reading history as one copyable artifact is a quiet rebuttal to every SaaS reading app whose export is an afterthought.

> "Works with or without AI … Add a LunaRoute key whenever you want Front Page editions, multi-source briefings, topic discovery, and Previous Coverage."

AI as an optional amplifier of a tool that is already complete without it — the inverse of the usual AI-native pitch where the model is the product and the fallback is broken.

## Themes

- #concept **Attention firewall** — tuning that dims but never hides; ranked-by-default with honest chronological as an escape hatch.
- #tool **Boring-stack self-hosting** — Go binary + SQLite + OPML + passkeys; no database server, no third-party account, Tailscale-friendly.
- #pattern **Offline-first as a feature** — Web Worker → IndexedDB sync of everything, including hydrated full text, with reconciliation on reconnect.
- #concept **AI as bolt-on, not core** — clustering and briefings gated behind an optional key.

## Opinionated take

The page reads as a manifesto by architecture rather than argument. Every choice — one file, no push notifications, muted-not-read, optional AI — pushes against the engagement economy of modern readers. The risk is the usual self-hosting one: the "LunaRoute" dependency means the interesting AI clustering lives behind someone's key, and the single-maintainer bus factor is real. But as a template for personal agents that serve one person quietly, it's one of the cleanest examples around.

## Relations

This deepens [[Edition (obra)]], the earlier ingest of the same source, with the details that page summarized more thinly: the muted-strip semantics, `r`-key chronology, device-code CLI auth, and FreshRSS import path. It strengthens [[The GUS Stack — Go, Unix, SQLite]] as further evidence that single-binary-plus-SQLite is a viable *product* architecture, not just a demo pattern. It nuances [[AI 'Prepping' for the Medium Term]] — Vincent has actually built the RSS-owning, self-hosted attention infrastructure that essay recommends. And it complicates [[Guardian Angels]]: a personal agent that tunes your information diet without ever deleting anything is a gentler model of the "digital twin" than Gwern's continual-learning clone.

---
*Sources: [[raw/edition-obra-github]], [[summary/edition-obra-github]]*
*Last updated: 2026-12-06*
