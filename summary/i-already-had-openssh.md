---
url: https://it-notes.dragas.net/2026/12/14/i-already-had-openssh/
title: "I already had OpenSSH"
author: dragas (it-notes.dragas.net)
date_fetched: 2026-12-24
date_published: 2026-12-14
topics:
  - developer-tools
  - security-and-sandboxing
---

A practitioner essay arguing that OpenSSH is wildly under-used: most people reach for extra tools — extra exposed ports, extra services, extra daemons — for jobs the SSH client they already have open can do. The framing device is a management web panel deliberately listening only on `127.0.0.1` on a server, reachable without making it public because SSH can carry the browser's connection.

The first half is a defence of the OpenBSD team's security process: they fix things they consider wrong even without a demonstrated exploit, which matters in an era of "minus-one-day" bugs. The centrepiece anecdote is regreSSHion (Qualys, July 2024): OpenSSH 9.8's release notes noted OpenBSD itself was not vulnerable, traced back to 2001 signal-handler logging hygiene — code written for principle, proven useful 23 years later. The author also cautions against naive CVE-counting: OpenBSD's "two remote holes in the default install" counts only the default install, and an ACM CCS study of 25 privilege-separated programs (81 issues at compartment interfaces) shows scrutiny exists, just measured differently.

The second half is ten concrete recipes on OpenSSH 10.6(p2), each reducing what you expose or what a key can do: local port forward for the panel; forwarding a Unix socket instead of opening a TCP port; `ProxyJump` to a jail without copying keys or forwarding the agent; `ControlMaster`/`ControlPersist` connection reuse plus `ssh -O conninfo` (credit to Matthias Schmidt) to inspect what was actually negotiated (`mlkem768x25519-sha256` KEX, `ssh-ed25519` host key); `zfs send | ssh zfs receive` with `pipefail` and a refusal to use `-F` to paper over conflicts; a backup key restricted via `authorized_keys` `restrict,from=,command=` so the server runs a fixed helper regardless of what the client asks (`SSH_ORIGINAL_COMMAND`); `ForceCommand internal-sftp` with `DisableForwarding` and `PermitTTY no` (with honest caveats that this is not chroot confinement); short-lived SSH user-CA certificates signed with `-V -5m:+1h` for maintenance windows — noting expiry stops new logins but doesn't kill live sessions; `ssh-keygen -Y sign/verify` of a `SHA256SUMS` manifest with no SSH server involved at all; and `ssh -G` / `sshd -T -C` to dump effective configuration before connecting.

He also discusses the new hybrid post-quantum signature keys (`-t mldsa44-ed25519`, combining Ed25519 with ML-DSA-44 per NIST): OpenSSH 10.6 standardised this form, earlier `@openssh.com` experimental keys must be regenerated, and he is careful to say the December 2026 NSA advisory asks for earlier migration but does not demonstrate a break of Ed25519. KEX (`mlkem768x25519-sha256`) and signing keys are separate concerns. A coda covers `ssh -w` point-to-point TUN tunnels as a temporary two-host VPN with a locked-down `Match User vpn` block (`PermitTunnel point-to-point`, `MaxSessions 0`, all forwarding off — hence not `DisableForwarding yes`, which would refuse the tunnel too), with the honest admission that TCP-under-TCP head-of-line blocking makes it a poor permanent substitute for WireGuard.

The closing thesis: you'll still mostly live in a shell, but before publishing a port for ten minutes, installing something just to move a stream, or giving a scheduled job an over-privileged key — read the manual for the program you already have open.
