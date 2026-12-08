# VT330 Font — DEC Terminal ROM Glyphs as TrueType

Ricardo Bánffy's `vt330-font` is a two-file project — `vt330-80.ttf` and `vt330-132.ttf` — that rebuilds the character-generator ROM fonts of the DEC VT330 video terminal as installable TrueType fonts. It matters as a small, clean specimen of digital archaeology done properly: the ROM itself (not a Unicode approximation) is the source of truth, and the private-use area is used to keep legacy addressing intact.

---

## Architecture

There is no runtime architecture — the repo is a single-commit artifact drop (2026-12-07): two TTFs, README with screenshots, Apache 2.0 LICENSE, and a `.gitignore`. But the font internals show the design:

- **Two fonts for two terminal modes.** The VT330 could switch to a 132-column mode, which used a narrower character cell. Hence `vt330-80.ttf` with pixel outlines of the 10×20 cell glyphs and `vt330-132.ttf` with the 6×20 cell glyphs — a faithful two-font mirror of a hardware duality.
- **Glyph-per-ROM-slot naming.** Glyphs are named `rom00` through `romNN`, one per ROM address. The build clearly iterated the 256-slot ROM and emitted one glyph per slot, then mapped the ones that correspond to real characters.
- **Dual mapping.** Standard characters are mapped at their Unicode codepoints (ASCII, Latin-1, DEC Special Graphics, and the "DELETE picture" glyph), while U+E000–U+E0FF preserves *every* original ROM slot at its original address.
- **Implied build pipeline.** No generator is committed, but the Python-style `.gitignore` (`__pycache__/`, `*.py[codz]`) and the FontTools-shaped metadata ("Version 1.001", pixel-outline naming) imply a Python/FontTools script that was run locally and not published.

## Key techniques

- **Private-use-area fossil preservation.** The clever move: mapping ROM slots 00–FF onto U+E000–U+E0FF means old terminal programs and dumps that index the ROM by number render bit-exactly. This is the same trick the [Deciphering Basmala](Deciphering Basmala) analysis touches — legacy encodings surviving inside modern font engines — but here the legacy map is deliberately *not* canonicalised away.
- **Pixel outlines, not hinted vectors.** The glyphs are literally the ROM's pixel grid as outlines (the font self-describes as "Pixel outlines of the 10x20 DEC ROM glyphs"). No curve fitting, no modernisation — the charm is the blockiness.
- **DEC Special Graphics coverage.** Rendering the line-drawing set means real applications can still draw box borders in a modern terminal with the right font selected.

## Design decisions

The trade-off is archaeological fidelity over typographic quality: a font that is deliberately jagged, incomplete by Unicode standards, and useless for body text. What was optimised is provenance — every glyph traces to a ROM address, the private-use mapping is complete rather than selective, and the 132-column variant exists even though 80-column is the only mode most users would want. The unpublished build script is the one arguable weakness: like [Antique Fonts (Century Library)] — a commercial archive of restored typefaces — the artifact is shipped while the process that produced it stays private, though here it's Apache-2.0-licensed freeware, not a paywall.

## Comparison notes

- [Antique Fonts (Century Library)] — Century Library restores 19th-century specimen type as commercial OTF files; vt330-font does the same archaeology (rebuilding obsolete letterforms as modern font files) but for computing hardware rather than print, and gives the source away. Both treat imperfection as authenticity; the difference is licensing and intent.
- [Deciphering Basmala] — both are about fonts carrying legacy encoding history; Dominus's piece shows a Unicode codepoint hack working *around* font engines, while vt330-font uses the private-use area to work *with* them.
- [Arabic Typography] — where that essay shows modern browsers failing legacy justified-Arabic shaping, vt330-font is the opposite problem: an entire dead terminal character set intentionally fossilised inside a modern font container.

---
*Sources: [[raw/vt330-font]], [[summary/vt330-font]]*
*Last updated: 2026-12-08*

#tool #project #typography #retro-computing
