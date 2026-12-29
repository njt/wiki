# Hunting for the Worm

Sebastian Garcia's account of recovering the original Morris Worm source code 38 years after the incident — and using it to overturn the field's founding legend. The decompilation everyone studied was censored and broken; the real code, pulled from trial evidence tapes via a campaign of "weird emails," shows the first in-the-wild buffer overflow, hidden XOR-obfuscated payload binaries, a possible second coder, and — via simulation — that the famous 1-in-7 reinfection "mistake" was not what killed the 1988 Internet. A dying worm kept attacking for ~23 minutes before quitting, and the infection rate beat the death rate by design.

---

## The hunt

The setup is almost absurd: the most-analysed malware in history, and nobody ever had its source. The code went to Cornell for Robert Morris's trial, was declared too dangerous, and was lost. Every copy on the Internet descends from one censored, deliberately incomplete decompilation on the CERIAS FTP site — emptied `crypt()`, missing network code, discarded password hashes. "It is a useful guide to some of the worm behavior, but it isn't the worm."

Garcia emailed 30+ people from the original analysis. The replies are a eulogy for ephemeral media:

> *"the tape had become unreadable."* — Gene Spafford, on the archive tape his team made in the late 1990s, retired unreadable fifteen years ago.

> *"I have three outputs of gcore on a vax."* — Phil Lapsley, offering actual memory dumps of running worms, then deflating: the gcores don't include the text segment.

> *"Sebas, I'm 87 years old, extremely retired, I have no idea if that exists, and even if I know, I don't have the energy to search for it."* — David Gries, Cornell report co-author.

That last quote is the emotional core of the piece. History isn't just stored; it is embodied in people with finite energy and lifespan. The breakthrough came from trials leave records: an unnamed agency holding ~2,000 cubic inches of boxes, two magnetic tapes, and a copy someone had made. A tarball arrived; inside were 300 files including six dated backups of the worm's own development, October 15 to November 2, 1988 — the worm being built, step by step, never seen before.

## What the source revealed

Five findings, three of which reorganise history:

1. **`fhack.c` (Oct 7, 1988) is the first buffer overflow exploited in the wild**: 536 bytes into a 512-byte `fingerd` buffer, 400-byte NOP sled, 28 bytes of VAX shellcode, a rebuilt call frame. The founding artefact of an entire exploitation genre, with comments intact.
2. **The worm hid inside its own memory image**: the two unexplained binary blocks in the Berkeley gcores turned out to be `sun3.o` and `vax.o`, XOR-obfuscated payload binaries. The XOR key was the first 10 bytes of the compiled XOR function itself. Six new binaries recovered after 38 years.
3. **The second-coder question**: stylometry across 1,318 control statements says one author — except `don.o`, a `crypt()` 10% faster than the standard one, appearing encrypted-then-compiled with a spacing style (`if (x)`) the worm never used. Inconclusive, and honestly labelled so.
4. **The bug that actually killed the Internet.** Everyone "knows" the 1-in-7 skip-the-check ratio caused the collapse. Garcia built a 60,000-host simulation of the 1988 Internet, implemented every worm feature, calibrated it to the real event, and set the ratio to zero. **The Internet still dies.** A worm marked to die keeps exploiting and password-cracking for ~23 minutes before quitting; incoming copies outpace dying ones. The worm lost a race it was designed to lose.
5. The encryption was broken in November 1988 by Dean Krafft via known-plaintext: C files start with `#include`, so eight ciphertext bytes pinned the `crypt` machine's wiring. Morris later said the password was "in the dictionary." It was `simple`.

## Opinionated take

This is one of the best pieces of security-history writing in years, and its lesson generalises well beyond malware archaeology. The striking thing is that the field ran for 38 years on a confident, specific, *checkable* claim — the 1-in-7 ratio — that was simply wrong, because the primary artefact was inaccessible and everyone cited everyone else. That should feel uncomfortably familiar to anyone watching LLM-generated summaries of technical work circulate: the decompilation was the field's first hallucination, plausible, partially true, and authoritative by repetition. Garcia's correction method — go to the primary source, run the experiment, publish the artefact — is exactly the verification discipline the wiki's [[Guardrails and Feedback Loops]] material preaches for agents.

The simulation finding deserves more attention than the treasure hunt. "I like to think that it is not that Robert broke the Internet, but the Internet failed him" is a generous framing, but the technical point is sharper: the worm's failure was a **rate mismatch under load** — arrivals beat deaths because a quitting process does expensive work first. That's not a bug class confined to 1988; it's overload collapse, the same shape as retry storms and congestion failure. A modern distributed-systems engineer reads the 23-minute grace period and recognises a system that does work on its teardown path.

Finally, the meta-lesson: "So write the weird email." Archives decay, tapes become unreadable, witnesses age. Preservation is a race against death rates too — and Garcia won his by simply asking 30 strangers an uncomfortable question.

## Related pages

This source gives [[Security and Sandboxing]] its origin story: the first worm, first wild buffer overflow, first NOP sled, first CERT — grounding a topic otherwise dominated by agent-era threats. It complicates [[Cybersecurity Is Proof of Work Now]]: Morris's failure wasn't a lack of cleverness but un-modelled dynamics, a reminder that compute-heavy search doesn't fix design errors in rate-dependent systems. It rhymes with [[Don't Blame the Auditor (Spafford)]] — Spafford appears here as a correspondent whose tape archive decayed, and his audit-not-crisis framing of vulnerability debt finds its case-zero in `fhack.c`. And it sits naturally with the wiki's history-flavoured pages on how fields get their own stories wrong, strengthening the archival-preservation thread in [[Ideas and Culture]].

---
*Sources: [[raw/hunting-for-the-worm]], [[summary/hunting-for-the-worm]]*
*Last updated: 2026-12-29*
