---
url: https://www.bententechnologies.com/blog-api-keys-one-hour-tokens.html
date_fetched: 2026-12-29
---

Benten is a hosted push-approval service. Your back end makes one call, the user sees what they're being asked to approve in the Benten App on their phone, taps Allow or Deny, and your call gets the answer back. Because the whole point is to stop actions the user didn't mean, the credential that lets you send those requests matters a lot. This post explains how we handle it, and what we gave up.

## Two credentials, two jobs

A developer account gets an API key. Keys start with `bnt_sk_`, so they're easy to spot in a code review or a secret scanner. The key does one thing: you trade it for a token at our token endpoint. Every approval request then carries the token, not the key: in an `Authorization: Bearer` header on REST calls, or in a `JWT` field in the JSON message on a WebSocket.

So the long-lived secret goes over the wire about once an hour, not with every request. The thing that goes out with every request expires.

## Where the key may live

Our rule is short: **keys stay on your server.** User secrets in development, then environment variables or a key vault in production. Never in a mobile app, never in JavaScript that runs in a browser.

That rule follows from how the service works. The request says "ask this phone to approve this action". If anyone who unpacks your app can read the key, anyone can send approval prompts in your name. Your server is the only place that knows the user, the action and the context well enough to decide that an approval is needed.

On our side we store keys as hashes, not as the keys themselves. A copy of our key table on its own doesn't give anyone working keys.

## Why tokens last an hour

The token endpoint takes an optional `Timeout` from 60 to 3600 seconds and defaults to 3600. We picked one hour as the default to balance two costs:

- A shorter token means a leaked token is useful for less time, and a revoked key stops working sooner.
- A longer token means fewer token calls and fewer chances for a renewal to fail just as a user is trying to log in.

Neither of our clients makes you deal with this. Benten.SDK is built around one `BentenClient` per application: it fetches the token from your key and renews it on its own. The Python client caches the token and renews it five minutes before it expires, so a request that starts just before expiry doesn't fail halfway through.

## The trade-off: revocation isn't instant

This is the part we want to be upfront about. When you revoke a key, it can't be exchanged for new tokens. But tokens already issued keep working until they expire. With the default lifetime, a revoked key stops working within an hour, not the moment you click Revoke.

We could have checked every request against a revocation list. That would make revocation immediate, and it would put an extra lookup on the path of every approval. We chose short-lived tokens instead. If an hour is too long for you and you call the token endpoint yourself, ask for shorter tokens with `Timeout`: at 300 seconds, for example, a revoked key stops within five minutes, and you make twelve times as many token calls. Our two clients use the one-hour default and don't have a setting for this yet.

## Errors you can act on

Credential problems come back as named codes, not a generic 401, so your logs say what went wrong:

- `BSC4075`: API key required
- `BSC4076`: API key invalid or revoked
- `BSC4019`: invalid token

On REST, each code comes with a matching HTTP status. Our advice: alert on `BSC4076` (someone revoked a key, or a deployment has a stale one), and in every case fail closed. **An approval request that errored is not an approval.**

## What we'd still like to improve

A few honest limits of the platform as a whole, since you'd hit them before you hit anything above:

- Your users install the free Benten App and register their phone once.
- There's no sandbox yet. Until your site's domain is verified, you're in test mode and can reach only your own phone number.
- New developers confirm their phone number with a code we text them before the account is active.
- Benten is free during early access.

## Questions for you

- Is one hour the right default token lifetime for an approval API, or would you rather default to something shorter?
- Would you trade an extra lookup per request for instant revocation?
- Would you use overlapping keys (two active at once) to rotate without downtime?

The developer guide has the token endpoint, headers and every error code. The .NET SDK and Python client are MIT-licensed: benten-sdk and benten-python-sample on GitHub.

**— The Benten team**
