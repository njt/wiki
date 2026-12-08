---
url: https://www.agwa.name/blog/post/you_dont_have_to_replace_your_p-256_certificates_this_weekend
title: "You Don't Have To Replace Your P-256 Certificates This Weekend"
author: Andrew Ayer
date_fetched: 2026-12-08
date_published: 2026-12-06
topics:
  - security-and-sandboxing
  - distributed-systems
---

Andrew Ayer (SSLMate) pushes back on the weekend panic after news that 256-bit elliptic curve cryptography — including P-256, the only 256-bit curve in publicly-trusted TLS certificates — is "most likely broken." His point is not that rekeying is wrong, but that the timing is: browsers will keep trusting P-256 certificate authorities until March 15, 2027, so replacing your own certificates this weekend buys nothing.

The argument turns on attacker economics. Breaking a CA's P-256 key lets an attacker impersonate *any* website, including ones using stronger keys; breaking one site's P-256 key only gets that site. So "everyone's security is set by the least secure certificate authority" — until the CAs are distrusted. Therefore the goal is not to rekey today, but to ensure **no P-256 certificate is still valid after March 15, 2027**: renew now onto P-384 or RSA with expiry dates before the deadline, and revoke any long-lived P-256 certs that straddle it (specifying the `keyCompromise` reason code, since Chrome only enforces those reason codes).

The comment thread sharpens the picture: a reader corrects a P-386→P-384 typo and notes P-521/RSA-3072 matter mostly where you control the trust set; Mozilla's Dennis Jackson defends Firefox's CRLite against Ayer's "revocation is not great" framing, with data (267 of 2.4M revocations missing >48h in CT logs) suggesting the picture is better than dashboards imply. Ayer closes with a "stay cool" message: P-256 attacks require far more resources than the eMudhra incident, so plan a months-long migration to P-384/RSA and post-quantum crypto rather than burning out early.
