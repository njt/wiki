---
url: https://font.ink/
date_fetched: 2026-12-29
---

## One outline, many sizes

Across 67 font families, one outline file per family used 72.7% less SD card space than six sizes of bitmap type.

FreeInkType is a scalable font engine for ESP32 e-readers. It stores each letter as an outline and draws it at the requested size. A bitmap font stores a separate image of each letter for every size.

The reader first looks up widths so it can wrap the words into lines. Then it draws the letters the page needs, a few rows at a time. That lets an ESP32-C3 display antialiased text without FreeType or external RAM.

FreeInk Han saves space by sharing parts of characters. The compiler checks whether sharing made two different forms look identical. Sometimes the difference is one pixel.

The built-in font pairs Sans with four Latin Serif styles. In *café*, the accent and the letter can be stored separately. The reader draws them together at the size you choose. Both families share the same spacing and use Sans for other scripts.

We drew every character in the built-in regular face at each size from 8 to 47 px. Of 29,035 code points, 28,515 produced visible characters. We excluded 485 internal forms used to shape text and 35 entries with no visible ink. The 7.32 MB FreeInk Serif file in the browser is a separate collection.

### From outlines to pixels

Resize “Library” and switch between Serif and Sans. Select “Inspect pixels” to see how the reader shades the edges of a letter.

At the edge of a stroke, the renderer measures how much of each pixel lies inside the letter. It records that coverage in four shades. A single byte holds four pixels.

### 67 font families on an SD card

We measured a separate catalog of 67 families on an SD card. Both versions contained the same families.

## Drawing in sixteen shades

The reader drew a multilingual page in 76.57 ms at sixteen shades, up from 75.75 ms at four. On both the reading page and the character grid, the difference was less than 1 ms.

We used one 320 MHz ESP32-S31 e-reader with 16 MB PSRAM. We timed a 7.41 MB FreeInk Serif file and stopped the timer before the screen refreshed. For the 42,065 characters in that test, the current 7.32 MB file produced the same 29 px masks at both shade settings.

| Sample | 4 shades | 16 shades | 
|---|---|---|
| Reading page | 75.75 ms | 76.57 ms | 
| Atlas page | 113.27 ms | 113.10 ms | 
| Latin · 504 | 87.09 ms | 88.13 ms | 
| 36 sets · 504 | 102.82 ms | 105.88 ms | 
| Indic · 140 | 32.33 ms | 33.24 ms | 
| Han · 504 | 223.13 ms | 230.80 ms | 
| Hangul · 504 | 182.27 ms | 189.89 ms | 

The last five rows time glyph lookup and drawing at 29 px. The numbers beside the names count individual glyphs. These batches skip page layout and word shaping.

## A check against bitmaps

After switching to FreeInkType and preparing the next page in advance, the reader took 6.8–15.5% less time to turn pages in three books. How much came from the font?

We repeated the test with the same preparation enabled for bitmaps. Median page times were within 0.2% on those books. In a separate stress test, dense kanji took 25.1% less time with FreeInkType.

| Book | vs. standard reader | vs. prepared bitmaps | 
|---|---|---|
| Latin | −6.8% | −0.1% | 
| Hindi | −14.3% | +0.2% | 
| Japanese novel | −15.5% | 0.0% | 
| Dense kanji | −24.4% | −25.1% | 

### Trading memory for time

The standard reader uses bitmaps. The other two builds prepare the next page while you read. A glyph cache typically uses up to 28 KB. A compressed page takes another 8 to 24 KB. The reader can discard either when memory runs low.

### Opening a chapter on the ESP32-S3

We measured the time to open a chapter on one ESP32-S3 e-reader with 8 MB PSRAM. The desktop fonts (TTF) included OpenType files for Japanese. The full version drew each letter to measure it. The widths version read measurements directly. The subset version also trimmed the Japanese font to the same characters as the .inkfont file.

| Book | TTF full | TTF widths | TTF subset | FreeInk .inkfont | 
|---|---|---|---|---|
| Latin | 11.7 s | 11.2 s | — | 10.2 s | 
| Hindi | 11.0 s | 10.7 s | — | 10.3 s | 
| Japanese novel | 29.5 s | 16.3 s | 13.7 s | 10.1 s | 
| Dense kanji | 42.8 s | 18.0 s | 14.4 s | 10.2 s | 

With .inkfont, the Latin chapter took 10.2 seconds and the Hindi chapter took 10.3. The Japanese novel’s chapter took 13.7 seconds with the desktop subset and 10.1 seconds with .inkfont.

## Shading a page in 9,989 bytes

Only 26,942 of the 384,000 pixels on our sample page carried ink. Recording shades for those pixels takes about a fifth of the space of a full grayscale plane.

The black-and-white image already tells us where the ink is. Each mark can be black or one of two grays. Five marks have 243 possible combinations, so they fit in one byte.

**9,989**bytes Packed shades with transfer strip

| Storage | This page | At 217,000 marks | 
|---|---|---|
| Packed shades | 5,389 | 43,400 | 
| Transfer strip | 4,600 | 4,600 | 
| Packed total | 9,989 | 48,000 | 
| Full plane | 48,000 | 48,000 | 

### 60 page turns with built-in Han

FreeInk Han shortened all 60 page turns against a library of shared strokes. Both builds drew the same shuffled characters on the ESP32-C3 at 12 pt (25 px) with antialiasing. We turned off next-page preparation to test the drawing work directly.

| Language | Black & white drawing | Gray drawing | Total time | 
|---|---|---|---|
| Simplified Chinese | −7.4% | −5.9% | −5.6% | 
| Japanese | −6.9% | −5.3% | −5.2% | 
| Traditional Chinese | −6.6% | −5.6% | −5.2% | 

The first pass draws the base image. The gray pass shades the edges. Total time includes the display update and cleanup, which can overlap drawing. These shuffled pages stress the renderer more than ordinary prose.

## How 28,515 characters fit

The reader’s size menu currently offers 15 presets from 8 to 22 pt. FreeInkType draws each size from the same outlines. Adding a new size requires no extra font data.

The bitmap estimate counts one regular drawing per character, four pixels per byte, plus a header, metrics and an index for each size. Compression could reduce it. FreeInk’s 1,115,756 bytes include additional styles and regional forms.

### Comparing Noto Sans SC

| Format | Font data | 
|---|---|
| Bitmaps, all 15 sizes | 40.97 MB | 
| Bitmaps, 12 pt only | 1.75 MB | 
| TrueType subset | 3.55 MB | 
| WOFF2 subset | 1.57 MB | 
| FreeInk Han | 0.39 MB | 

## How large are the original fonts?

| Font | Mappings | Size | 
|---|---|---|
| SF Compact Rounded | 1,359 | 1.08 MB | 
| Noto Sans Regular | 3,094 | 0.63 MB | 
| Noto Sans JP | 16,732 | 9.59 MB | 
| Noto Sans SC | 30,890 | 17.77 MB | 

### Inside the built-in font

Chinese, Japanese and Korean account for 483,097 bytes. Other scripts, styles and font tables use 629,974 bytes. The rasterizer shares 2,685 bytes of tables. Adding the reader’s own 28,204 bytes brings the total to 1,143,960 bytes.

### When one pixel matters

At 17 px, a single pixel sets the Japanese form of apart from the Simplified Chinese form. That pixel sits in the top row. It’s light gray in Japanese and white in Simplified Chinese.

Sharing outlines erased that difference. It also merged the two forms of  at 17 px and  at 18 px. The compiler kept separate contours for all six drawings at a cost of **712 bytes**.

We tested the result in 488,715 renders. All 15,765 regional drawings had distinct pixel patterns at every size from 17 to 47 px.

### FreeInk Han · 10,891 characters in 392 KB

We tested two encodings on 10,847 characters with 15,696 regional drawings. FreeInk Han used 596,024 fewer bytes of flash (60.6% less) than the shared stroke library.

### Chinese, Japanese and Korean in flash

The regional bank covers 10,336 Han characters. This set includes the Han in GB2312 (Simplified Chinese), JIS X 0208 (Japanese) and Big5 level 1 (Traditional Chinese), plus additional Han characters. The other 555 keys include hiragana, katakana, Bopomofo and punctuation.

A reader can switch between Simplified Chinese, Traditional Chinese and Japanese forms while keeping the text of the book intact. 887 characters have three distinct forms.

The built-in font also covers all 11,172 modern Hangul syllables, numbered lists and written Cantonese, including 嘅, 佢, 咗 and 喺.

| Font bank | Coverage | Bytes | 
|---|---|---|
| Han and kana | 10,891 keys | 391,945 | 
| Korean Hangul | 11,172 syllables | 72,853 | 
| Signs and Cantonese | 157 drawings | 18,299 | 
| All three banks | 483,097 | |

## How the component fit works

The FreeInkHan.inkfont download includes a header and index, bringing it to 394,830 bytes. The larger FreeInk Serif collection covers all 20,992 characters in the basic Han block.

The compiler makes two passes. First it groups repeated shapes. FreeInk Han uses 6,895 shared components, 1,073 curves and 3,667 short programs that describe how to draw recurring parts.

The second pass refines placements in steps of 4/1000 of an em. It balances file size against how far a stroke edge moves and whether strokes still meet.

The compiler compares each compressed drawing with the original drawings that fit the same pixel box. Across 17, 23, 29 and 47 px combined, it must be closer to its own source than to any other, measured by differences in pixel coverage. A second check looks at each reading size separately. If two regional forms lose their last visible difference, the compiler restores their contours and checks again.

The reader measures the line first, then draws curves in horizontal bands. The built-in decoder uses 1,164 bytes of static scratch space. The rasterizer uses 1,850 bytes for twelve rows or 414 bytes for one row, separate from the output pixels.

Keeping the same 15,765 regional drawings as raw 2-bit rectangles at just 29 px would take 3,451,029 bytes. The host packed four pixels per byte and rounded each rectangle up to a whole byte, without bitmap compression or indexes.

### A drawing on demand

The ESP32-C3 can read the full 7.32 MB Serif file without external RAM. It keeps five indexes in flash (466,107 bytes before alignment) and reads outlines from the SD card as needed. Eight contours share a starting offset. The reader adds up to seven lengths to find the one it needs, then reads at most 512 bytes for that contour.

The version 4 Han file uses a 120,490-byte component index to locate blocks in a 274,190-byte payload. A reader fetches at most 1,006 bytes per block. The file and built-in bank produced identical masks and metrics in 1,306,920 checks across all keys, three regions and every size from 8 to 47 px.

### Opening the file twice

In a separate SD test of 10,847 characters on the ESP32-C3, the reader copied a 119,648-byte index into an existing flash cache. Reading and validating the index took 783.8 ms. The next time we opened the file it took 21.4 ms, with zero index bytes copied from the card.

Each run visited all 672 nonempty blocks in shuffled order and produced the same checksum across 32,541 masks at 25 px. The test used 6,076 bytes of static workspace. These timings cover opening the index. Page turns and chapter layout have their own measurements above.

## Source and fitted outlines at 29 px

These two lines compare the original Noto Sans SC outlines with FreeInk Han on the same 29 px grid. The detail enlarges the first character of line two.

### How the fit changes the ink

Across all 15,765 drawings at the four fitting sizes, absolute changes in pixel coverage totaled 11.91% of the source ink.

Each 2-bit pixel carries 0 to 3 units of ink. At 17, 23, 29 and 47 px, we added the absolute difference at every pixel and divided by the total source ink. That gives 7,102,350 units of change over 59,638,837 source units. Net ink measures additions minus removals.

| Size | Absolute change | Net ink change | 
|---|---|---|
| 17 px | 11.37% | −0.286% | 
| 23 px | 11.68% | −0.357% | 
| 29 px | 11.87% | −0.393% | 
| 47 px | 12.05% | −0.348% | 
| 4 fitting sizes | 11.91% | −0.354% | 
| 36 other sizes | 11.95% | −0.382% | 
| 25 px alone | 11.78% | −0.065% | 

Moving a black pixel onto white paper removes three units and adds three. That makes six units of absolute change and zero net change. Neither figure measures how often people misread a character.

Distinct code points produced distinct masks at every tested size from 14 to 47 px. Some coincide at 8, 9, 10, 12 and 13 px. The glyphs still need human review in isolation and in context.

## A library in ten languages

Compare the shapes of the Greek, Cyrillic and Latin letters, then look at how Chinese and Japanese write “library” in three characters.

The same engine that runs on the reader draws these words in your browser through WebAssembly. The browser wraps lines and supplies system text for some controls and missing characters.

The specimen shows individual shapes. Reading a full line can also require joining letters, positioning marks and arranging text in the right direction.
