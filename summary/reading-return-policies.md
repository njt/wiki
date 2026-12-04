---
url: https://pricemend.com/notes/reading-return-policies
title: "What We Learned Reading 579 Retail Return Policies Across 20 Countries"
author: Pricemend
date_fetched: 2026-12-04
date_published: unknown
topics:
  - databases-and-data
  - mcp-and-tool-protocols
---

A write-up of Pricemend's primary-source dataset: 579 of 877 catalogued retailers across 20 countries, with every recorded field kept as a verbatim sentence, source URL, and read date.

The core argument is that single-number policy summaries ("Target offers 90 days") break in production, for four recurring reasons: category-specific clocks instead of catch-all windows, "no time limit" being distinct from "no window stated", returns clocks differing from price-drop clocks, and ~three-quarters of large retail domains blocking automated fetches with WAF/403 anti-bot defenses — which is why stale numbers keep circulating in scrapers and LLM summaries.

Holiday "extensions" are a headline trap: of 43 major US retailers read for the 2026 season, 24 extend into January 2027, but 22 of those still charge restocking or postage fees in the extended window, 12 stop covering purchases made after a cutoff on or before Christmas Eve, and even one retailer (Best Buy) publishes conflicting deadlines across its own pages.

Outside the US, statutory consumer law overrides store policy: distance-selling rules in nine European countries give at least 14 days from *delivery* (France and Italy extend to 12 months if the seller omitted notice), UAE law mandates price-difference refunds within 7 days of a discount, while the US, Canada, Australia, Singapore and New Zealand have no statutory cooling-off floor.

The data model is deliberately sparse: unpublished fields stay `null` rather than imputed, and every record carries a provenance `confidence` (`confirmed`, `declared`, `archived`, `no_window_published`, `statutory`, `sourced`, `unchecked`) plus read date. Pricemend exposes 23 example stores and all 20 country laws via a free JSON API and a read-only MCP server.
