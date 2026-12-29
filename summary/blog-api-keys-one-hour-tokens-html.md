---
url: https://www.bententechnologies.com/blog-api-keys-one-hour-tokens.html
title: "API Keys and One-Hour Tokens: How Benten Handles Credentials"
author: The Benten team
date_fetched: 2026-12-29
date_published: 2026
topics:
  - mcp-and-tool-protocols
  - security-and-sandboxing
---

Benten is a hosted push-approval service: a back end makes one call, the user taps Allow or Deny on their phone, and the call returns the answer. This post explains the credential design that keeps those approval requests trustworthy — and, unusually for a vendor post, what the design gives up.

The architecture is a classic two-credential split. A long-lived API key (prefixed `bnt_sk_` so secret scanners catch it) lives only on the server and is exchanged at a token endpoint; the resulting short-lived bearer token — default lifetime one hour, configurable 60–3600 seconds via `Timeout` — rides on every request. Keys are stored server-side as hashes only. The SDKs (MIT-licensed .NET and Python) fetch and auto-renew tokens, with the Python client renewing five minutes before expiry.

The honest trade-off is stated plainly: revocation is not instant. A revoked key can't mint new tokens, but already-issued tokens keep working until they expire — up to an hour at the default. The team chose short-lived tokens over a per-request revocation-list lookup, which would put an extra lookup on the hot path of every approval. Callers who want faster revocation can request shorter tokens themselves.

Credential errors come back as named codes (`BSC4075` key required, `BSC4076` key invalid/revoked, `BSC4019` invalid token) rather than a generic 401, with the advice to alert on `BSC4076` and to fail closed: "An approval request that errored is not an approval." The post closes with open design questions — is one hour the right default? Would you pay an extra lookup per request for instant revocation? Would overlapping keys enable zero-downtime rotation?
