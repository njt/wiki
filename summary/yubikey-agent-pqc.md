---
url: https://words.filippo.io/yubikey-agent-pqc/
title: "yubikey-agent, Now with Post-Quantum SSH Keys"
author: Filippo Valsorda
date_fetched: 2026-12-24
date_published: 2026-12 (shortly after OpenSSH 10.6, Oct 2026)
topics:
  - developer-tools
  - security-and-sandboxing
---

Filippo Valsorda ships yubikey-agent v0.2.0: post-quantum SSH keys on YubiKeys, with no more one-size-fits-all key generation. Since the 256-bit elliptic curve situation broke, there is no single obvious SSH key type, so the agent now generates a small set of keys and lets you pick the most secure one each server supports — `ssh-mldsa44-ed25519`, `ssh-mldsa87-p384`, or plain `ecdsa-sha2-nistp384` for legacy boxes.

He explains the hybrid-key design: put the weaker curve half in the YubiKey's PIV applet and store the stronger post-quantum half as a regular secret, so an attacker needs both a compromised computer *and* a cracked curve. One touch still equals one login. Since OpenSSH supports no pure ML-DSA key type, hybrids are unavoidable for now, and he drafted a C2SP specification (piv-data, piv-hybrid) to seal per-slot secrets on PIV tokens using rarely-used PIN-protected objects.

The most interesting engineering section is testing hardware-driven software: the old agent had no automated tests, but v0.2.0 ships a fake YubiKey implemented at the APDU layer, able to emulate specific firmware versions down to their bugs, plus an opt-in side-by-side mode that checks the fake matches real hardware. He credits coding agents for making this effort realistic ("half a day of work"). Also in the release: multiple YubiKeys at once, a shared connection so ykman and age-plugin-yubikey can run concurrently, and a workaround for a nasty pre-5.4.3 firmware bug that bricks keys when large objects are added.
