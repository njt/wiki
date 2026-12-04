---
url: https://pricemend.com/notes/reading-return-policies
date_fetched: 2026-12-04
---

# What We Learned Reading 579 Retail Return Policies Across 20 Countries

Why single-number policy summaries break in production, what retailers actually publish in their fine print, and how statutory consumer law overrides store rules outside the US.

Built from primary-source readings of 579 retailers (out of 877 catalogued across 20 countries), where every recorded field keeps its verbatim sentence, source URL, and read date.

## 1. "Extended" holiday windows hide fees and early purchase cutoffs

We read 43 major US retailers directly off their own holiday return pages for the 2026 season. 24 publish an extension into January 2027, which looks generous in headline tables until you read the fee and purchase-date footnotes:

- **22 of those 24 extensions still charge restocking or return postage fees**inside the extended window.
- **12 of the 22 shops that state an eligibility cutoff**stop covering holiday purchases on or before Christmas Eve, reverting later orders to the shorter standard window.
- **Even one retailer can publish conflicting pages:**Best Buy's holiday FAQ gives a general 15 January 2027 deadline, while Best Buy's main returns table gives Plus and Total members 31 January 2027 for purchases from 30 October to 3 December and 60 days starting 4 December.

## 2. Returning a single integer per store is frequently wrong

Most comparison posts and LLM search summaries flatten each merchant to one number (for example, "Target offers 90 days"). On actual policy pages, four distinct failure modes show up repeatedly:

- **Category tables instead of a catch-all number:**Office Depot, Apple, and Target publish separate clocks by product category, payment method, or open-box electronics rather than one universal window.
- **No time limit vs. no window stated:**Stores like Nordstrom explicitly state there is no time limit on their returns page, whereas other retailers omit any time window altogether so fallback logic must distinguish "explicitly unlimited" from "unspecified".
- **Two different clocks (returns vs. price drops):**Out of 32 US retailers checked for price-drop refunds, 21 refund the difference, 2 carve out Black Friday / Cyber Monday by name, and two (Macy's and Best Buy) publish seasonal adjustment deadlines longer than their year-round windows.
- **WAF / 403 anti-bot blocks:**Roughly three-quarters of large retail domains block automated HTTP fetches, which is why unmaintained scrapers and web-search bots keep repeating stale numbers.

## 3. Outside the US, consumer law overrides store policy

Across 20 countries, national statutes frequently beat whatever a store writes on its returns page:

- **Clock anchored to delivery, not purchase:**Distance-selling rules in the UK, Germany, France, Spain, Italy, the Netherlands, Sweden, Poland, and Ireland give at least 14 days from- *delivery*on online orders (with France and Italy extending up to 12 months if the seller omitted notice).
- **Price adjustments written into law:**Under the UAE's Consumer Protection Law Executive Regulations (Cabinet Decision 66 of 2023), a seller that discounts an item within 7 days of purchase without informing the buyer owes the difference, claimable within 30 days.
- **Zero statutory cooling-off floor:**The US, Canada, Australia, Singapore, and New Zealand grant no general change-of-mind return window by statute (leaving store policy in charge, though faulty-goods guarantees still apply indefinitely in markets like Australia).

See 23 side-by-side policy examples with live quotes, dates, and all 20 statutory rules.

## 4. How we structured it in code

Pricemend runs on FastAPI, SQLite/Postgres, and server-rendered HTML pages. Every field that a
  retailer did not explicitly publish stays `null` rather than getting imputed, and every
  record carries a provenance `confidence` (`confirmed`, `declared`,
  `archived`, `no_window_published`, `statutory`, `sourced`,
  `unchecked`) plus its read date.

23 open example stores and all 20 country laws run directly with no key:

`curl "https://pricemend.com/v1/deadline?store=best_buy&purchased=2026-11-20"``curl "https://pricemend.com/v1/countries"`There is also an interactive test runner on the home page, a searchable directory at pricemend.com/retailers, and a read-only MCP server at pricemend.com/mcp.
