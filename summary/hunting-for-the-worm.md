---
url: https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm
title: "Hunting for the Worm"
author: Sebastian Garcia (eldraco)
date_fetched: 2026-12-29
date_published: 2026-12-26
topics:
  - security-and-sandboxing
  - ideas-and-culture
---

Sebastian Garcia recounts a two-year hunt for the original source code of the 1988 Morris Worm — code that, despite 38 years of lore, no researcher had ever seen. The only available decompilation (on Purdue's CERIAS FTP) turns out to be censored, incomplete, and deliberately broken, so everything "known" about the worm rested on a surrogate.

Through a campaign of cold emails to the 1988 analysis community (Spafford, Eichin, Bostic, Lapsley, Gries), Garcia traced trial records to an unnamed organisation holding boxes of evidence including two magnetic tapes. A copy of those tapes yielded ~300 files and six dated tar backups of the worm's development, some encrypted with Unix `crypt` and broken in 1988 via known-plaintext attack on `#include`. The password, revealed at trial, was `simple`.

The recovered source rewrites security history: `fhack.c` is the first buffer overflow exploited in the wild (536 bytes into a 512-byte buffer, 400-byte NOP sled, `execve("/bin/sh")`); the worm's payload binaries were XOR-obfuscated and hidden inside gcore memory dumps for 38 years; style analysis suggests one author, except a suspiciously optimised `crypt()` in `don.o` that raises the second-coder question. Most importantly, a calibrated 60,000-host simulation of the 1988 Internet shows that even with the famous "1-in-7 reinfection check" fixed, the Internet still dies — the real bug was that dying worms kept attacking for ~23 minutes before quitting, so the infection arrival rate beat the death rate by design. Garcia released the code on the Internet Archive, presented at 40C3, and closes with an exhortation: write the weird email — the people who lived computing history are still here, for now.
