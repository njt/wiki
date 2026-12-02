# What to Make of the NSA Advisory (Valsorda)

Filippo Valsorda's rapid-response cryptanalysis of a December 2026 NSA advisory: the "move to PQC now" message is, read against the advisory's own inventory list, really a "256-bit elliptic curves are broken" announcement, with ML-KEM/ML-DSA as the destination and RSA-3072/P-384 as stopgaps.

---

## What it argues

The NSA published an advisory urging an immediate acceleration to post-quantum cryptography, but without background its implications are opaque. Valsorda quotes the three government statements and reads them like a signals analyst:

- **256-bit ECC is the casualty.** The advisory's "check for algorithms not approved" list names DSA, elliptic curves *other than* P-384/P-521, EdDSA (only Ed25519 exists in NIST specs), deprecated DH groups, and pairing-based crypto — while never mentioning RSA. By exclusion, P-256/X25519/Ed25519 are what got hit. Pairing curves with ~256-bit subgroup order corroborate the pattern.
- **The attack is classical, not quantum.** "Frontier SI companies" responsibly disclosed the discovery — a quantum result that "presented a significant threat" would require unmentioned CRQC progress. The unrelated lattice result published the day before is theoretical noise.
- **RSA and P-384 are sanctioned stopgaps**, because ML-DSA PKI rollout can't happen in weeks. Priority order: ML-DSA > RSA-3072/P-384 > RSA-2048.
- **The NSA endorsing X25519MLKEM768 hybrid** — against years of its own anti-hybrid position — is read as a simplicity expedient finally dropped, with some retrospective FUD owed.
- The public-facing "no immediate and widespread threat" release is parsed narrowly: *immediate* but not *widespread* — the attack likely needs expensive resources today and may get cheaper.

---

## Key quotes

> **They are explicitly calling out the P-256 elliptic curve (by exclusion), and Ed25519... They are not calling out RSA.**

The core of the piece: negative space as signal. An inventory list is a denial-of-service channel for policy nuance, and Valsorda reads omissions as precisely as inclusions.

> Again, this is a "get off 256-bit elliptic curves" advisory.

The one-line translation that the whole post exists to deliver — the government can't say it outright (presumably to avoid tipping adversaries), so practitioners must.

> if you can go to ML-DSA you should go to ML-DSA, but if that's not an option, go to RSA 3072 or P-384, or if that's not an option go to RSA 2048.

A strict partial order of acceptable anchors. The operational lesson is that migration path design matters as much as destination: auth is only secure once *no* vulnerable anchor remains.

> it's saying explicitly, against all its previous recommendations, that you can use the X25519MLKEM768 hybrid... it lends credence to their previous anti-hybrid position being a simplicity expedient.

Institutions revise under pressure; Valsorda refuses to let the reversal pass unremarked, but correctly declines to spend the post's urgency on the retrospective.

---

## Themes

#concept — reading policy documents as threat intelligence; harvest-now-decrypt-later
#pattern — negative-space analysis: what a mitigation list *omits* is the payload
#tool — X25519MLKEM768, ML-KEM, ML-DSA, ssh-mldsa44-ed25519 as the concrete migration targets

## Analysis

The piece is a masterclass in a skill most of the industry lacks: reading government crypto guidance the way one reads a diff. The advisory is deliberately vague — Valsorda's contribution is showing that the vagueness is itself informative, and that the inventory list is the real message. That this had to be reverse-engineered at all is a criticism of how the NSA communicates, but an understandable one given disclosure dynamics.

The strongest part is the discipline of the classical-vs-quantum separation. Much PQC discourse conflates the two threats; Valsorda insists the urgent news is a classical break of 256-bit ECC, with quantum as the slower-moving deadline that justifies not stopping at RSA/P-384. That keeps the action list honest: hybrids now for confidentiality (harvest-now-decrypt-later makes PQ key exchange the priority), ML-DSA for auth as soon as PKI tooling catches up — and the candid note that auth is all-or-nothing, since one vulnerable trust anchor poisons the chain.

Worth holding at arm's length: the entire reading rests on inference from omission. A different inventory list drafter could produce a different conclusion, and "likely broken or significantly weaker" spans a wide range of severities. But the action items are robust to that uncertainty — moving to X25519MLKEM768 is what everyone should have been doing anyway.

## Relation to the wiki

This sharpens [[Weird Machines in Transport Layer Security]] from the other direction: that paper showed TLS's crypto primitives were more composable than intended, while this advisory suggests the primitives themselves (256-bit ECC) may be weaker than assumed — both are reminders that the TLS stack's guarantees rest on assumptions, not proofs. It complicates [[The Update Framework (TUF)]], which treats signing-key compromise as the threat to design for; here the *algorithms behind the keys* are the compromised layer, and the remedy is the same machinery TUF formalises — rotation, metadata expiry, threshold transitions — pointed at a whole ecosystem instead of a repository. And it gives [[You Dont Want Long-Lived Keys]] an unplanned urgency upgrade: if 256-bit ECC key exchange is retroactively breakable, every long-lived anchor in P-256 or Ed25519 is an open liability until rotated, which makes short-lived credentials and rapid rotation the practical hedge while the cryptographers sort out the damage.

---

*Sources: [[raw/nsa-advisory]], [[summary/nsa-advisory]]*
*Last updated: 2026-12-03*
