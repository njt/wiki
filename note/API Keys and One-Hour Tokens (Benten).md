# API Keys and One-Hour Tokens (Benten)

The Benten team's engineering post on credential design for their push-approval service: a long-lived server-side API key exchanged for one-hour bearer tokens, with the revocation-latency trade-off stated honestly and a "fail closed" rule for approval requests. A small, clean worked example of the token-versus-key split that underpins every agent-facing API.

---

Benten's core product purpose — a stranger's phone must be able to stop an action — makes credential hygiene existential: if anyone who unpacks your app can read the key, anyone can send approval prompts in your name. The post walks the standard mitigations (keys only on servers, hashed at rest, recognizable prefixes for secret scanners) and then defends the one genuinely debatable choice: one-hour token lifetimes instead of per-request revocation checks.

---

## Key quotes

> "The long-lived secret goes over the wire about once an hour, not with every request. The thing that goes out with every request expires."

The two-credential pattern stated in one sentence. Worth noticing how much security architecture follows from this single separation: the key is a *minting* credential, the token is a *using* credential, and each gets a threat model proportional to its exposure.

> "We could have checked every request against a revocation list. That would make revocation immediate, and it would put an extra lookup on the path of every approval. We chose short-lived tokens instead."

An honest statement of the actual trade: revocation latency versus hot-path cost. Most vendor posts would bury the fact that "Revoke" doesn't take effect for up to an hour; Benten makes it the headline and offers `Timeout` (down to 60 seconds) as an escape hatch.

> "An approval request that errored is not an approval."

The fail-closed principle, phrased as a sentence you could put on a wall. For a service whose entire value is blocking unintended actions, an error must never degrade into silence-that-looks-like-consent.

> "BSC4076: API key invalid or revoked... our advice: alert on BSC4076."

Named error codes instead of a generic 401 turn credential incidents into greppable events. Alerting on the *revoked-key* code specifically is clever: it fires on either an attacker's stolen key or your own stale deployment, both worth a page.

## Themes

#concept #tool #pattern

- **Minting vs using credentials** — the key/token split as the default shape of any API that agents or services call programmatically.
- **Revocation latency as a priced trade** — TTL windows are purchased with extra token calls; there is no free instant revocation.
- **Fail-closed authorization** — errors must resolve to "denied," never to "proceed."
- **Named error codes as observability** — credential failures as alertable, distinguishable events.

## Analysis

This is a vendor post that earns its keep by admitting the flaw. The revocation-gap admission is the whole piece: everything before it is competent standard practice (server-side keys, hashed storage, prefix conventions, client-side auto-renewal), and everything after is error taxonomy. What lifts it is the explicit economics — twelve times as many token calls to cut revocation latency from an hour to five minutes — which turns an abstract security debate into a concrete exchange rate.

The debatable part is the framing of the default. One hour is defensible for *their* approval volume, but the post's own closing question ("would you rather default to something shorter?") concedes it's a guess. For high-frequency agent tool-calling, an hour-long token window on an *authorization to ask a human* is a long time; for low-frequency human-in-the-loop approvals it's fine. The right reading is that token lifetime should scale with the blast radius of the action being approved, not be a platform constant — which Benten half-acknowledges by exposing `Timeout` at all.

The fail-closed rule deserves more emphasis than the team gives it. In a human-approval loop, the failure mode that matters isn't key theft (which hashing and TTLs mostly contain) but a broken integration being misread as consent — a deployment with a stale key silently falling back to "approve." Named codes plus the fail-closed principle is the actual security core here; the tokens are the plumbing.

## Related pages

This source strengthens [[Machine-to-Machine Authentication]]: Benten's key-for-token exchange is the client-credentials pattern (long-lived secret traded for short-lived access token) implemented with a custom endpoint instead of full OAuth, and the post supplies the revocation-latency reasoning that tutorial usually skips.

It nuances [[Your Access Token Was Stolen — Three Layers of Defence in Your Own OpenID Provider]] from the issuer's side: that page defends the token consumer's layers, while Benten shows the issuer choosing TTL over revocation-list checks and pricing the trade-off in extra calls.

It complements [[Tessera]]: both are human-approval-for-sensitive-action systems, but Tessera puts the approval gate at the terminal with mTLS while Benten pushes it to a phone — the same fail-closed philosophy (an errored approval is not an approval) realized in two different topologies.

---

*Sources: [[raw/blog-api-keys-one-hour-tokens-html]], [[summary/blog-api-keys-one-hour-tokens-html]]*
*Last updated: 2026-12-29*
