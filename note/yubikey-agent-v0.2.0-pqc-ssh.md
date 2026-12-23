# yubikey-agent v0.2.0 with Post-Quantum SSH Keys (Valsorda)

Filippo Valsorda ships yubikey-agent v0.2.0, the practical answer to "how do I keep using my YubiKey for SSH now that 256-bit elliptic curves are suspect": per-server key selection across hybrid post-quantum key types, hybrid keys where the weak half lives in hardware, a C2SP spec for sealing secrets on PIV tokens, and — most interesting to this wiki — a fake-YubiKey test harness he says only became realistic with coding agents.

---

## What it argues

The end of one-size-fits-all. The old agent generated a single P-256 key and was done. Now there is no obvious SSH key type: the only PQ type in released OpenSSH is `ssh-mldsa44-ed25519` (10.6, Oct 2026) but Ed25519 hardware support is poor; `ssh-mldsa87-p384` is on master but not in slow distros. So the agent generates a small set and you pick the best supported per server — with the crucial warning that authentication is as weak as its weakest option: never put all your keys on one server, or the Ed25519 entry in `authorized_keys` defeats the ML-DSA-87 one.

## Key quotes

> "If we put the weaker half of a hybrid in hardware, and store the stronger post-quantum half as a regular secret, an attacker will need to *both* compromise our computer *and* crack the weak algorithm."

A clean statement of the hybrid threat model — and hardware's real value is not key storage but *assent*: "one touch, one login," so a compromised laptop still can't silently farm logins. Hybrids are also forced on him: OpenSSH has no pure ML-DSA type, so the elegant option doesn't exist yet.

> "The original yubikey-agent simply had no automated tests. … Before coding agents, such an effort would have been unrealistic. It was still the second-hardest part of this release … but that just meant half a day of work."

The wiki-relevant line. A fake YubiKey at the APDU layer, emulating firmware versions "down to the bugs," plus an opt-in side-by-side mode where real and fake hardware must answer identically — fidelity checks that evolve with the test suite. This is exactly the hardware-in-the-loop testing problem, and the claim is that agents made writing a faithful hardware simulator cheap enough to actually do.

> "Authentication has the annoying property of being as weak as its weakest option."

The operational rule the whole piece rests on: multi-key setups must be partitioned per server, not stacked, or the strongest key is theatre.

## Why it matters

This is the operational fallout of the P-256 crisis arriving as a downloadable tool three weeks later. The NSA-advisory reading — that "move to PQC" really meant "256-bit curves are broken" — is here turned into concrete ssh key types, firmware-version matrices, and a migration path for legacy servers. Valsorda's frankness is characteristic: he dislikes hybrid keys on principle but ships them anyway because the ecosystem offers nothing pure, drafts specs (piv-data, piv-hybrid) rather than waiting, and works around Yubico firmware bugs in public.

The testing section generalises beyond crypto. The pattern — build a byte-level fake of your hardware, fuzz-compare it against the real device, keep the comparison running — is a template for any agent-assisted project that drives physical devices, and it converts an "unrealistic" testing effort into half a day.

## Related pages

- [[What to Make of the NSA Advisory (Valsorda)]] — this release is the practical execution of that advisory's implicit verdict: P-384 stopgaps and ML-DSA destinations, now as SSH keys on hardware.
- [[You Don't Have To Replace Your P-256 Certificates This Weekend (Ayer)]] — Ayer's grace-period argument for TLS certificates; Valsorda's per-server key selection is the SSH-side counterpart, staggering adoption by what each server supports.
- [[Mistakes Claude Makes with Hardware in the Loop]] — the fake-hardware APDU simulator is the disciplined answer to exactly the failures that piece catalogues.
- [[How SQLite Tests Software]] — another instance of testing infrastructure as the real product, here with a hardware twin instead of a test VFS.

---
*Sources: [[raw/yubikey-agent-pqc]], [[summary/yubikey-agent-pqc]]*
*Last updated: 2026-12-24*
