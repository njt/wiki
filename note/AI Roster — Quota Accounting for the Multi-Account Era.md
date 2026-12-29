# AI Roster — Quota Accounting for the Multi-Account Era

AI Roster is a macOS menu bar utility that answers a question the AI subscription economy created but never answered well: across several Claude, ChatGPT, and LunaRoute accounts, which one has room left and when does it reset? One popover shows per-account usage bars, reset countdowns, and plan badges, with the account nearest its limit promoted to the top so you notice it before you burn it.

---

The product insight is that heavy AI users now juggle a portfolio of subscriptions the way they once juggled cloud accounts, and the providers give no unified dashboard. AI Roster is the missing control surface: usage bars, seven-day peaks, overflow, queue and lane usage, tokens by model, plan badges (Ultra, Pro Lite, Teams) parsed from provider responses rather than hand-entered, and notifications at 70% and 90% while there is still time to switch accounts.

Two engineering details are worth noticing. The refresh loop is politeness engineering against the providers' own rate limits — a five-minute timer respecting a four-minute per-account gap and backing off on HTTP 429 — because the tool's data source is the same quota machinery it reports on. And the trust posture is total localism: credentials in the login Keychain, no logging, telemetry, analytics, or third-party dependencies. For a tool that must hold session credentials for your paid AI accounts, that is not a nice-to-have, it is the product.

## Key quotes

> "The account closest to a limit rises to the top, so you notice it first."

The sorting rule is the whole design thesis: quota anxiety is a triage problem, and the interface should rank by risk, not by provider.

> "Credentials stay in your login Keychain. No logging, telemetry, analytics, or third-party dependencies."

A one-line privacy spec that doubles as the answer to "why would I trust this with my session cookies?"

> "A five-minute timer respects a four-minute per-account gap and backs off on HTTP 429."

The tool lives inside the rate limits of the systems it monitors — scraping-adjacent behaviour domesticated into a scheduler.

## Themes

#tool #pattern

## Analysis

The interesting thing about AI Roster is not the app but what its existence proves: subscription quotas have become a real operational dimension of daily AI work, complete with multi-account arbitrage (switch accounts at 70%), overflow accounting, and per-model token accounting. This is metering infrastructure built from below, by a user, because the vendors' dashboards don't span providers. It belongs to the same family as the cost-management playbooks in [[Managing AI Coding Costs at Scale]] and the metered-run accounting in [[What a User Story Actually Costs in a Dark Code Factory]] — but at personal scale, where the unit is "which of my accounts can absorb this next task."

It also nuances the flat-fee-subscription story: quotas with reset windows make AI capacity feel like a pre-paid resource pool rather than a service, and tools like this are the emergence of portfolio management for that pool. Compare [[The Solution Might Be Cancelling My AI Subscription (Willison)]], which asks whether subscriptions are worth it at all — AI Roster is the tool of someone who decided to hold several and rotate.

Critical take: the source is a product page, thin on architecture and silent on how provider usage is actually obtained (a fragility the 429 back-off quietly acknowledges — any provider UI change breaks it). But as a datum about practitioner life in 2026, it's honest: we now need a menu bar app to manage our AI accounts the way sysadmins once needed one for servers.

## Related

This source strengthens [[Managing AI Coding Costs at Scale]] with the individual-practitioner end of the quota-management spectrum Databricks describes at organisational scale. It nuances [[What a User Story Actually Costs in a Dark Code Factory]]'s finding that flat-fee subscriptions hide true cost — AI Roster exists precisely because the quota is the real currency. And it complicates [[The solution might be cancelling my AI subscription (Willison)]]'s cull-the-subscriptions stance with the counter-strategy: don't cancel, rotate.

---
*Sources: [[raw/ai-roster]], [[summary/ai-roster]]*
*Last updated: 2026-12-29*
