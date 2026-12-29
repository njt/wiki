---
url: https://uniquehazards.com/2026/12/27/building-a-xerox-alto-for.html
title: "Building a Xerox Alto for HTML — or, How I Lost My Mind And Built a Personal AI Supercomputer"
author: Nat Torkington (writing as "uniquehazards"; Telepath co-founder)
date_fetched: 2026-12-29
date_published: 2026-12-27
topics:
  - local-and-open-source-inference
  - personal-agents
---

A founder's build log and manifesto, rolled into one. The author invokes Alan Kay's "people who are really serious about software should make their own hardware" and the 1973 Xerox Alto — a $14,000 hand-built time machine that let PARC live in a future before Moore's Law delivered it — to argue we are at an equivalent moment: LLMs and agents are the raw material of a new kind of personal computer, but today's consumer hardware can't run frontier models locally.

His answer is the "Telepath Alto": a portable 8U mini-rack housing two NVIDIA DGX Sparks (256 GB of pooled unified memory) running open frontier-class models (DeepSeek, GLM, Qwen, Kimi), a Dell mini PC running the Hermes agent harness and his startup's generative-UI product Television, a 10G switch, KVM, a stats touchscreen, and a CB-radio-style push-to-talk microphone. Total bill of materials: $15,323 — coincidentally about what the Alto cost in 1973 dollars.

The argument against cloud-hosted models is ownership, not capability: "a computer with a CPU that Intel can reprogram or nerf at any time" — you're renting your computer instead of owning it. He also makes a psychological point: per-token pricing makes you an analog film photographer, counting every shot; local inference is the digital camera, and the hesitance melts away.

Practical details are unusually concrete: a full parts list, a livability report (the Sparks are near-silent compared to his previous dual-4090 jet engine, so the machine can stay on all the time), a software stack (Ubuntu + Hermes + Plastic Labs memory + Television; vLLM or TensorFold recipes from Mia's AI Lab; inference speeds rising weekly with no hardware change), and a ladder of cheaper alternatives — one Spark ($5–7K), AMD Strix Halo (half the price, no memory pooling), Mac Studio with up to 512 GB unified memory (compelling, but prefill is slower and macOS constrains the experiment), or a Raspberry Pi 5 paired with a hosted open model for the minimal entry point.

The framing anecdote: he disassembled the whole rig to fly it to MozFest in Barcelona (DGX Sparks required export paperwork), then demoed frontier models running locally — at one point unplugging the Ethernet to prove it.
