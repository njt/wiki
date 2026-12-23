---
url: https://genode.org/
title: "Genode — the Genode OS Framework"
author: Genode Labs (Norman Feske, Christian Helmuth, et al.)
date_fetched: 2026-12-24
date_published: continuously updated (latest news Nov 2026)
topics:
  - security-and-sandboxing
  - software-engineering-craft
---

Genode's homepage states its thesis plainly: the complexity of code and policy is the most fundamental security problem shared by modern general-purpose operating systems. Complexity can't be avoided given functional demands and dynamic workloads — but it can be *organized*. Genode is an open-source toolkit for building highly secure, component-based operating systems that scales from embedded devices to general-purpose computing, built on capability-based security, a microkernel, the principle of least authority, sandboxing, and virtualization.

The site is structured around three books: *Genode Applications* (beginner path, the Goa SDK, VFS, NIC router, package management), *Genode Foundations* (the full architecture and API specification), and *Genode Platforms* (low-level hardware topics for driver developers).

The release cadence shows a mature, active project: Genode 26.11 (Nov 2026) enables developing Genode software directly on Genode without virtualization; Sculpt OS 26.10 uses the project's own microkernel by default, "drops XML", hosts VMs in VirtualBox 7, and turns the USB host-controller driver into a pluggable component; 26.08 added transparent runtime reconfiguration of virtual file systems. Sculpt OS 26.04 promised "unprecedented transparency and interactive control over all components underpinning the operating system."
