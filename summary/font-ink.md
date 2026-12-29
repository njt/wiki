---
url: https://font.ink/
title: "One outline, many sizes — FreeInkType"
author: FreeInk (font.ink)
date_fetched: 2026-12-29
topics:
  - developer-tools
  - software-engineering-craft
---

FreeInkType is a scalable font engine for ESP32 e-readers that stores one outline per family instead of per-size bitmap fonts, drawing letters at the requested size on hardware with no external RAM and no FreeType. The writeup is a dense, benchmark-heavy case study in extreme-resource font engineering.

Key numbers: one outline file per family used 72.7% less SD card space than six bitmap sizes; 67 families fit on one card; a multilingual page renders in ~76 ms with no measurable cost going from 4 to 16 antialiasing shades; chapter opening on an ESP32-S3 beats desktop TTF fonts even when the TTFs are subsetted (10.1 s vs 13.7 s for a Japanese novel).

FreeInk Han compresses 10,891 CJK characters into 392 KB by sharing glyph components across regional variants (Simplified/Traditional Chinese, Japanese), with a compiler that detects when sharing makes two regional forms pixel-identical and restores separate contours — sometimes the lost distinction is a single light-gray pixel in the top row. Verification is unusually rigorous for a hobby project: 488,715 renders confirming all 15,765 regional drawings stay distinct, and 1,306,920 checks confirming the flash file and built-in bank produce identical masks.

The shading format is an information-theory trick: since a black-and-white mask already localises the ink, five packed marks with three grey levels each fit in one byte, shading a sample page in 9,989 bytes versus a 48,000-byte full grayscale plane.

The engine also runs in the browser via WebAssembly for the interactive specimen page, and the authors honestly flag what remains unmeasured: "Neither figure measures how often people misread a character," and full-line rendering still needs joining, mark positioning and bidi beyond the per-glyph work described.
