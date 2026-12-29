# FreeInkType — Scalable Fonts for ESP32 E-Readers

FreeInkType (font.ink) is a scalable outline font engine for ESP32 e-readers: one outline file per family replaces per-size bitmap fonts, drawn on a microcontroller with no FreeType and no external RAM. The page is a benchmark-dense engineering report — 72.7% SD-card savings, 392 KB of CJK in flash, page-turn timings within 0.2% of prepared bitmaps — and a small masterclass in measuring your own work.

---

## What it is

Bitmap fonts store one image per glyph per size; outlines store each letter once and rasterise at any size. On a 320 MHz ESP32-C3 with no external RAM, the reader looks up widths, wraps lines, then draws glyphs in horizontal bands a few rows at a time. Edge pixels get a 4-level coverage value, four pixels per byte — sixteen shades cost almost nothing extra (75.75 → 76.57 ms for a full multilingual page).

## The numbers

- 72.7% less SD-card space than six bitmap sizes; 67 families on one card.
- FreeInk Han: 10,891 CJK keys in 392 KB (0.39 MB vs 40.97 MB of bitmaps at 15 sizes for Noto Sans SC; 1.75 MB for a single size).
- Chapter-open on ESP32-S3: 10.2 s with .inkfont vs 42.8 s for full TTF and 13.7 s for a subsetted TTF (Japanese novel).
- Page turns vs prepared bitmaps: within 0.2% — except dense kanji, 25.1% faster with outlines.
- Packing trick: with the B/W mask already locating ink, five marks × 3 grey levels fit in a byte → 9,989 bytes to shade a page vs a 48,000-byte plane.

## The compiler as gatekeeper

FreeInk Han shares glyph components (6,895 shared components, 1,073 curves, 3,667 short programs). Sharing regional forms can erase real distinctions — at 17 px, one top-row pixel separates the Japanese form of a character from its Simplified Chinese form. The compiler detects collisions ("must be closer to its own source than to any other, measured by pixel coverage") and restores separate contours for 712 bytes.

> "We tested the result in 488,715 renders. All 15,765 regional drawings had distinct pixel patterns at every size from 17 to 47 px."

That is the tone of the whole document: every claim is followed by the test that bounds it. 1,306,920 checks that flash file and built-in bank agree; 32,541 masks checksummed across shuffled block reads; an honest admission that "neither figure measures how often people misread a character."

## Key themes

#tool #pattern #concept

## Take

This is what engineering rigour looks like when the constraint is real. Most performance writing asserts; this page tabulates, bounds, and tells you what it did *not* measure (human misreading of near-collided glyphs; full-line shaping — joining, mark positioning, bidi — still unsolved). The bitmap-versus-outline result is the interesting nuance: outlines don't beat prepared bitmaps on page turns (within 0.2%), they beat them on *storage and open time*. The dense-kanji outlier (−25%) is where lookup locality, not rasterisation, wins. And the honest caveat that compressed regional forms coincide at small sizes — needing "human review in isolation and in context" — is the kind of admission most font projects never make.

## Relations

- [[CrossPoint — Free Software for E-Readers]] — strengthens the e-reader-as-craft cluster from the font layer: CrossPoint covers reading software and EPUB typography; FreeInkType shows what the glyph pipeline underneath it costs on a 160 kB-RAM-class chip.
- [[VT330 Font (DEC ROM as TrueType)]] — the opposite trade: Bánffy converts a bitmap ROM *into* outlines for modern screens; FreeInkType converts outlines *back down* to bitmap-scale constraints — the same outline/bitmap tension, pointed both directions.
- [[Antique Fonts (Century Library)]] — a historical typeface digitisation effort with no runtime constraint; FreeInkType is the other end of typography engineering, where the constraint is bytes and milliseconds rather than source material.
- [[There Is No Such Thing As Plain Text]] — complicates it at the glyph level: "the same character" is not one thing across Chinese/Japanese/Traditional forms, and 887 code points need three distinct drawings — plain text is regionally typed all the way down to single pixels.

---
*Sources: [[raw/font-ink]], [[summary/font-ink]]*
*Last updated: 2026-12-29*
