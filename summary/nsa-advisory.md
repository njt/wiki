---
url: https://words.filippo.io/nsa-advisory/
title: "What to Make of the NSA Advisory"
author: Filippo Valsorda
date_fetched: 2026-12-03
date_published: 2026-12-02
topics:
  - security-and-sandboxing
---

Filippo Valsorda decodes the NSA's "immediate transition to post-quantum cryptography" advisory, reading between the lines of three government statements (NSA press release, joint ONCD/NSA/CISA statement, and the advisory itself) for an audience of cryptography engineers.

His reading of the signals: 256-bit elliptic curves (P-256, X25519/Ed25519) are likely broken or significantly weakened by a classical attack disclosed by "frontier SI companies" — the advisory's inventory list calls out DSA, non-P-384/P-521 curves, EdDSA, deprecated DH groups, and pairing-based crypto while pointedly *not* calling out RSA, which by exclusion names P-256-class ECC as the casualty. The quantum threat remains the background drumbeat (harvest-now-decrypt-later), but the urgent news is classical.

The stopgap guidance: ML-KEM and ML-DSA are fine and should be the destination "much quicker than we had planned"; until PKIs can move to ML-DSA, RSA-3072 or P-384 are the approved interim anchors (even RSA-2048 under duress). Notably the NSA now blesses the X25519MLKEM768 hybrid against its own previous anti-hybrid stance — which Valsorda reads as commendable pragmatism and a quiet retraction of past FUD. He closes with his own action list: get TLS onto X25519MLKEM768, move private PKI to ML-DSA or RSA-3072/P-384, rotate WebPKI certificates, and update OpenSSH to 10.6 with ssh-mldsa44-ed25519 keys.
