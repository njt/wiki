---
url: https://github.com/metalsharp/mast
title: "Mast — run Windows programs on Apple silicon Macs"
author: MetalSharp
date_fetched: 2026-12-27
date_published: 2026-12-24
topics:
  - developer-tools
  - agent-coding-workflow
---

Mast is a clean-room Windows runtime for Apple silicon Macs: it loads Windows programs as they are, translates their x86-64 code to arm64 block by block with its own translator, and answers their Windows API calls with arm64 code written from Microsoft's public documentation. It ships as `mast.framework` with a Mac app around it; a second build runs under Rosetta 2. No Wine or Proton code anywhere — enforced by explicit clean-room rules.

The scale is unusual for an early project: 10,873 Windows functions across ~150 DLLs (6,831 implemented, 1,939 partial, 2,089 stubs), a ~215k-line runtime in a custom language called Rattle, a 16k-line translator, and a formal proof of register arithmetic in Lean — with the rest validated by two million randomised runs against an x86 model.

Two things make it stand out for this wiki. First, the core was written largely by language models, under a discipline built for that: CLEANROOM.md binds "everyone who writes core code, people and language models alike", every function gets a provenance row naming the page it was written from, and attestations are checked in. Second, the repo is engineered around coding agents: `tools/dev` is a single command for status/check/build/test with `--json` output, machine-checked signature tables, and a mapping from every changed file to the test suites that must run.
