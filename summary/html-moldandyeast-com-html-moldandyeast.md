---
url: https://html.moldandyeast.com/
title: "Photo to Space"
author: html.moldandyeast.com (Mold & Yeast)
date_fetched: 2026-12-01
date_published: ~2026-11 (post-visionOS 26 / SHARP references, Dec 2025)
topics:
  - local-and-open-source-inference
  - developer-tools
---

A single 15.2 MB self-contained HTML page that turns any photograph into a scene you can move around in — Apple's "spatial scenes" built out of one file with no dependencies, no downloads, and nothing leaving the device. The page is also a workbench: every pipeline stage (depth estimation, depth clean-up, cliff cutting, hidden-layer inpainting, rendering) is exposed with live sliders and intermediate views.

The depth network is Depth Anything V2 Small (a 25M-weight ViT), with its forward pass hand-written in ~200 lines of JavaScript and one hand-written WebAssembly GEMM kernel. The shipped weights are 99 MB; GPTQ-style error-compensated rounding with per-row step sizes plus entropy coding brings them to ~4 bits/weight, 12 MB, with 2.2% mean depth error and 0.991 correlation against the full-precision network.

The rendering insight is mathematical: camera rays are straight lines in (image position, inverse depth) coordinates, so a ray-march through the photo's own pixels is exact for a pinhole camera — no mesh is ever built. Because one photo is "one sheet of colour," a second hidden layer is inpainted behind every silhouette edge (grown from the far side, onion-peel), with depth cliffs cut cleanly. A Gaussian-splat view and .ply export share the same data. The page situates itself honestly between DepthFlow's simple parallax route and Apple's SHARP/Depth Pro stack, names what it does not do (no generative fill, no metric scale, breaks on hair/glass), and includes a full design brief, verification plan (stereo-pair PSNR benchmarks), and source code for the image pipeline, shader, and network.
