---
url: https://huggingface.co/ibm-granite/granite-docling-v2-2b
title: "Granite Docling V2 2B"
author: IBM Granite (Docling team; Nassar et al.)
date_fetched: 2026-12-03
date_published: 2026-11 (technical report eprint 2611.37727)
topics:
  - ai-research-and-models
  - local-and-open-source-inference
---

IBM's Docling team released Granite Docling V2 2B, an Apache-2.0 vision-language model that converts a page image into **DocLang**, an XML-like markup that records every element's type, bounding box and reading order along with its content — headings, paragraphs, tables with merged cells, LaTeX formulas, code, captions, and text inside pictures. One generation exports losslessly to Markdown, HTML or JSON via `docling-core`. It succeeds SmolDocling and Granite-Docling 258M.

The headline numbers: 95.8% pooled content 1−NED over 20,502 pages from ten benchmarks — ahead of every compared system including models more than twice its size, with edit distance falling from 23.3% (the 258M predecessor) to 4.2%. Throughput is ~10 pages/second on one H100 with vLLM and multi-token-prediction (MTP) speculative decoding (~7 without). Big gains over the predecessor beyond English (CJK, Hindi, Russian, Arabic) and on handwriting.

DocLang's design is the interesting part: every tag and coordinate is a single token, so a page's full structure costs far fewer tokens than HTML, and the format is strict enough to validate mechanically. Task prompts (`<doclang> [<table>]`, `[<ocr>, <layout>]`, `[<detailed>]`) let you decode only what you need. The model does not follow free-form instructions — it is a document converter, not a chat model.

The model card is also a serving manual: Transformers, vLLM (with the MTP drafter config), and MLX on Apple silicon with no conversion, including an 8-bit quantisation (~4 GB) and 1.9× faster greedy decoding via speculative decoding. Scaling results include a 500M sibling at 18.5 pages/s.
