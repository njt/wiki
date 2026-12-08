---
url: https://github.com/gvisor/gvisor
title: "gVisor"
author: gVisor contributors (Google, CNCF)
date_fetched: 2026-12-08
date_published: ongoing (open-source since 2018)
topics:
  - security-and-sandboxing
  - developer-tools
---

gVisor is a userspace application kernel that implements a Linux-like system call interface in Go, providing strong isolation between untrusted applications and the host kernel. It ships as `runsc`, an OCI container runtime that plugs into Docker and Kubernetes, so containers can be sandboxed without changing existing tooling.

Its thesis: containers are not sandboxes — a shared kernel means one vulnerability is a container escape. gVisor takes a third path between seccomp-style syscall filters (which only reduce attack surface) and full VMs (which are heavy and slow to start): it re-implements the Linux kernel ABI as a normal userspace process, "implementing Linux by way of Linux." Unlike a VM it assumes no fixed set of physical resources; it leverages existing host kernel functionality.

The repo (~600K lines of Go plus assembly) is organised around the **Sentry** (`pkg/sentry`) — the kernel emulation, including `kernel` (tasks/signals/scheduling), `vfs` and `fsimpl` (filesystems), `mm`/`pgalloc` (memory), and a pluggable `platform` layer with KVM and Systrap backends. Networking is userspace via **Netstack** (`pkg/tcpip`). File I/O goes through trusted **Gofers** over the lisafs protocol; `runsc` wires it all into OCI/containerd (`shim/`, `webhook/`). Builds are Bazel-driven; a synthetic `go` branch lets other projects import subpackages like Netstack with plain `go get`.

gVisor is CNCF-hosted, widely adopted in production (see ADOPTERS.md), and documented at gvisor.dev.
