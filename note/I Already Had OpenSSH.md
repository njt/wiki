# I Already Had OpenSSH

A server administrator's essay on using OpenSSH 10.6 for ten jobs people usually reach for other tools to do — port forwarding a management UI, carrying Unix sockets, ProxyJump, connection reuse, ZFS streaming, restricted backup keys, SFTP-only accounts, short-lived CA-signed certificates, file signing with `ssh-keygen -Y`, and even a point-to-point TUN VPN — framed by a defence of the OpenBSD team's fix-problems-you-can't-exploit-yet security culture, illustrated by regreSSHion being harmless on OpenBSD thanks to code hygiene from 2001.

---

## What it argues

The unifying principle is **exposure reduction by using what's already installed**. Every recipe is really a least-privilege move wearing a how-to costume: don't publish a port for ten minutes when a local forward lasts exactly as long as the connection; don't give a backup key a shell when `restrict,from=,command=` turns it into a single fixed program; don't add a key to `authorized_keys` when a CA-signed certificate with `-V -5m:+1h` expires itself; don't install anything when `zfs send | ssh` is a pipeline you already had.

The security-culture half is the more interesting argument. The author pushes back on "paranoid" as a slur: OpenBSD fixes what it considers wrong without waiting for a working exploit, because these days bugs are exploited before defenders hear of them — a "minus-one-day" world. The regreSSHion story is the perfect exhibit: Qualys traced OpenBSD's invulnerability to 2001 work making a logging path signal-handler-safe. Nobody in 2001 predicted the 2024 report; they just refused to let code do things it shouldn't.

## Key quotes

> "There are bugs that are already being exploited when the rest of us first hear about them. I've heard that called a 'minus-one-day' exploit, which is not an official category, but describes the feeling rather well."

The coinage earns its keep: it reframes patch urgency as an epistemic problem — the advisory is not the start of the threat, it's the notification.

> "Nobody in 2001 knew which regression someone would report in 2024. They did know what that piece of code ought to be allowed to do."

This is the essay's thesis in one line: principled constraints age well because they don't depend on predicting attack vectors. It's the same logic behind capability-scoped keys in the second half — `restrict,command=` doesn't know what the backup job will need, it just refuses everything else.

> "Expiry stops new logins with that certificate, but doesn't disconnect a session already in progress, which is an important distinction if the hour is supposed to mean exactly an hour."

Typical of the piece's honesty: it keeps flagging what its own recipes *don't* do (SFTP config isn't chroot, `sshd -T` won't tell you if a key will be accepted, `ssh -w` stalls under TCP head-of-line blocking).

> "It might be worth reading the manual for the program I've already got open."

A quietly anti-consumption ending. In a tooling culture that installs a new SaaS for every workflow, the rarest skill is reading the manual for software you already run.

## Themes

#tool #pattern #concept #security

## Opinionated take

This is the good kind of tool essay: every example is one the author clearly runs, and each one encodes a judgement call, not just a flag. The best passages are the negative-space warnings — don't use `-F` to make a `zfs receive` succeed, don't rename an experimental PQ key type in the pubkey line, keep a live admin session open before reloading sshd. That's the texture of someone who has broken things.

Two tensions worth flagging. First, the post-quantum discussion is deliberately conservative — the author says the December 2026 NSA advisory "doesn't announce a practical break of Ed25519" — which sits interestingly against [[What to Make of the NSA Advisory (Valsorda)]], where Valsorda reads the same advisory as implying 256-bit ECC is likely broken by exclusion. Both can be right (an inference vs. an official claim), but readers should hold them together: this essay's "I'd use a hybrid anyway" hedging looks less like caution and more like the correct conclusion under Valsorda's reading.

Second, the anti-CVE-counting argument is correct but slightly self-serving for an OpenBSD advocate: "two holes in the default install" is a carefully scoped metric, and the author knows it. To his credit he brings the ACM CCS compartment-interface study himself rather than leaving the counterargument unfired.

## Relations

- Strengthens [[Self-Hosted HTTP Tunnels with SSH and nginx]]: Bernat builds a whole ngrok replacement from SSH forwarding; this essay supplies the underlying philosophy — the forward lasts exactly as long as the connection, so ephemeral needs need no permanent exposure.
- Extends [[Ditch the Token Headache — SSH Just Works]]: Kuehn argues SSH keys beat PATs for Git; this essay goes further into the key *lifecycle* — restricted commands, CA-signed certificates with expiry, hybrid PQ key types — showing keys as policy objects, not just credentials.
- Complicates [[What to Make of the NSA Advisory (Valsorda)]]: the author's careful "no demonstrated break of Ed25519" framing is a more conservative reading of the same December 2026 advisory Valsorda decodes as a likely ECC-break announcement; the disagreement is about inference standards, not facts.
- Complements [[Approaching Security as Risks Accelerate (Larson)]]: both argue defender posture must assume exploitation precedes disclosure; this essay's "minus-one-day" coinage and fix-without-proof culture are the same thesis in practitioner form.

---
*Sources: [[raw/i-already-had-openssh]], [[summary/i-already-had-openssh]]*
*Last updated: 2026-12-24*
