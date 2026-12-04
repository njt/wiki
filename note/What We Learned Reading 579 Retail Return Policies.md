# What We Learned Reading 579 Retail Return Policies

Pricemend read 579 of 877 catalogued retailers across 20 countries directly off their own policy pages, keeping every field as a verbatim sentence, source URL, and read date. The result is an unusually honest case study in structured data extraction from a messy, adversarial web — and a small production system (FastAPI, SQLite/Postgres, a JSON API, and a read-only MCP server) built on top of it.

---

## The case against the single-number summary

Comparison posts and LLM search summaries flatten each merchant to one integer ("Target offers 90 days"). Four failure modes show up repeatedly on the actual pages:

- **Category tables, not catch-alls.** Office Depot, Apple, and Target publish separate clocks per product category, payment method, or open-box electronics. One number per store is structurally wrong, not just occasionally wrong.
- **"No time limit" ≠ "no window stated."** Nordstrom explicitly states there is no limit; others simply omit one. A schema must distinguish *explicitly unlimited* from *unspecified* — or the fallback logic silently conflates them.
- **Two different clocks per store.** Returns and price-drop refunds are separate windows: of 32 US retailers checked, 21 refund price differences, 2 carve out Black Friday/Cyber Monday, and two (Macy's, Best Buy) publish *longer* seasonal price-adjustment deadlines than their year-round windows.
- **The web fights back.** Roughly three-quarters of large retail domains block automated HTTP fetches with WAF/403 defenses — which is why unmaintained scrapers and search bots keep repeating stale numbers.

> "Even one retailer can publish conflicting pages: Best Buy's holiday FAQ gives a general 15 January 2027 deadline, while Best Buy's main returns table gives Plus and Total members 31 January 2027."

The Best Buy example is the sharpest one: contradiction isn't only between sources, it's *within* a single retailer's own pages. Any pipeline that assumes one authoritative page per store is building on sand.

## Holiday extensions are a headline trap

Of 43 major US retailers' 2026 holiday pages, 24 extend returns into January 2027 — but 22 of those still charge restocking or postage fees inside the extended window, and 12 of the 22 stating a cutoff stop covering purchases made after Christmas Eve or earlier. Generous-sounding numbers are quietly offset by fees and eligibility windows buried in footnotes.

## Statute beats store policy

Outside the US, national law overrides whatever the returns page says: nine European countries give at least 14 days from *delivery* under distance-selling rules (France and Italy extend to 12 months if the seller omitted notice), and the UAE's Consumer Protection Regulations mandate price-difference refunds for discounts within 7 days of purchase. Meanwhile the US, Canada, Australia, Singapore and New Zealand have no general statutory change-of-mind window — store policy rules, with faulty-goods guarantees as the backstop.

## The data model is the product

What makes this source interesting for this wiki is the engineering discipline on display:

- Unpublished fields stay `null` — never imputed.
- Every record carries a provenance confidence label (`confirmed`, `declared`, `archived`, `no_window_published`, `statutory`, `sourced`, `unchecked`) and a read date.
- 23 example stores and all 20 country laws run free via API, plus a read-only MCP server at pricemend.com/mcp.

The taxonomy encodes *how* a fact is known, not just *what* the fact is — the same instinct behind provenance-tracking in agent systems. It also mirrors the structured-extraction discipline of [[OpenAI Structured Outputs]] and the agentic-lookup pattern of [[Search for Agents (Cloudflare)]], but applied to a domain (retail fine print) where the ground truth is deliberately obfuscated and legally heterogeneous.

## Key themes

#concept #pattern #tool

## Opinionated take

This is quietly one of the better arguments for *small, verified datasets* over scraped corpora. The author's four failure modes are a checklist for anyone building LLM-facing lookup surfaces: most "AI answers" about retail policy are worse than nothing because they inherit stale scraped integers with no confidence label. The distinction between "explicitly unlimited" and "unspecified" is the kind of schema decision that separates a useful API from a confidently wrong one. My one skepticism: the confidence labels are self-assigned, and a `confirmed` tag is only as good as the read discipline behind it — the piece wisely doesn't claim more than the methodology supports.

## How this connects

- Complicates [[Search for Agents (Cloudflare)]] — both are about giving agents real-time web facts instead of stale training data, but Pricemend shows the harder half: the web actively blocks the fetches, and the source pages contradict themselves.
- Strengthens [[OpenAI Structured Outputs]] — a production case for schemas that force *absence* to be explicit (`null` vs "unlimited" vs "unspecified") rather than letting a model paper over it.
- Nuances [[MotherDuck Getting Started]] — both pitch databases to agents as first-class customers, but Pricemend adds the provenance-confidence dimension that pure lookup surfaces usually lack.
- Reinforces [[Computer Use is 45x More Expensive Than Structured APIs]] — with three-quarters of retail domains blocking automated fetches, structured APIs (and the manual verified reads behind them) beat browser-based scraping on both cost and correctness.

---
*Sources: [[raw/reading-return-policies]], [[summary/reading-return-policies]]*
*Last updated: 2026-12-04*
