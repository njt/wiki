---
url: https://github.com/rbanffy/vt330-font
title: "vt330-font — A TTF version of the VT-330 ROM fonts"
author: Ricardo Bánffy
date_fetched: 2026-12-08
date_published: 2026-12-07
topics:
  - developer-tools
  - ideas-and-culture
---

Ricardo Bánffy's `vt330-font` converts the character-generator ROM fonts of DEC's VT330 terminal into two TrueType files, `vt330-80.ttf` and `vt330-132.ttf`, released as a single commit on 2026-12-07 under Apache 2.0.

The two files correspond to the terminal's two display modes: the 80-column font carries pixel outlines of the 10×20 cell ROM glyphs, the 132-column font the 6×20 cell glyphs. Character coverage is ASCII, Latin-1, DEC Special Graphics (the line-drawing and graphics set used with G0/G1 shift sequences), and the "DELETE picture" glyph. The font's internal name is "VT330 80/132 Regular, VT330-80-Pixel-1.001".

The notable engineering choice is the private-use-area mapping: U+E000–U+E0FF preserves *all* of the original 256 ROM slots (00–FF) at their original addresses, so bit-exact legacy data — programs that index the ROM directly — can be rendered alongside the standard Unicode-mapped characters. Inside the font, glyphs are named `rom00`…`romNN`, one per ROM slot, confirming the build treated the ROM as the primary source of truth rather than the Unicode standard.

The repository contains only the two TTFs, a README with two screenshots, a LICENSE, and a Python-flavoured `.gitignore` (`__pycache__/`, `*.py[codz]`) — the generation script was not published, though the ignores imply a FontTools-style Python pipeline.

---
*Sources: [[raw/vt330-font]]*
