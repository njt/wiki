---
url: https://luxir.org/
title: "Luxir — Full-spectrum search"
author: Luxir project
date_fetched: 2026-12-24
date_published: unknown (product page, accessed 2026-12-24)
topics:
  - databases-and-data
  - developer-tools
---

Luxir is an open-source search engine pitched as "the fastest" full-spectrum search: full-text, vector, and faceted search with analytics from one engine. The landing page leads with a cost argument — in the cloud you pay for inefficiency forever, so every core, byte and cycle must count.

The performance story rests on native implementation: a work-stealing scheduler spreads indexing, merging and query execution across all cores with async network IO; no garbage collector or heap ceiling, with immutable memory-mapped segments read straight from the page cache; and SIMD paths for postings decoding, scoring and vector distance, plus block-max pruning for top-k queries. Notably, Luxir is designed to *scale up first* — one big instance over several small ones, avoiding cross-node coordination overhead.

The developer experience is deliberately minimal: three commands from nothing to working search (start server, index one-JSON-doc-per-line, search), with field types inferred from naming conventions (`title_t`, `author_name`, `year_i`). Search, facets and analytics run in one pass over one index view — a single round trip returns top documents, sidebar facet counts, and header metrics. Counts are exact, never estimated; leave out `get_number` and block-max pruning kicks in, ask for it and totals are counted exhaustively.

"Full spectrum" means everything composes: a filter inside a vector search, a facet over a fused lexical+vector ranking, a geo radius under a boolean clause. Infinite NDJSON streaming with no scroll state, and JSON and gRPC as first-class peers (neither a layer over the other).
