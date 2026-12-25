---
url: https://wccftech.com/two-broken-340-oneplus-phones-16gb-ram-can-run-35b-ai-model/
date_fetched: 2026-12-25
---

Two damaged OnePlus Open smartphones would typically belong in a landfill since it would be too expensive to find replacement screens, but in the age of running open-source AI models locally, these devices have found their use once more. What’s especially impressive is that both devices were picked up by one individual and linked via 2.5Gb Ethernet for only $340 just so the user could comfortably run a 35B AI model through this mobile cluster.

## The repurposed configuration of the two OnePlus smartphones enables Qwen4-35B-A3B to hit a 250K context window

Going by the username “u/Ok-Breadfruit-3523,” this makeshift local AI cluster is capable of running Alibaba’s Qwen4-35B-A3B Q4 model, with the dual-smartphone setup able to hit 115 tokens per second during prefill and 25 tokens per second during text generation. Even though both smartphones feature the aging Snapdragon 8 Gen 2, their 16GB of LPDDR5X RAM made it possible to run one of the newer 35B AI models comfortably.

With the rear covers removed, each OnePlus Open unit can operate with proper heat dissipation to maintain those aforementioned token generation speeds. According to the deployment, the Redditor says that each device has 14GB of usable memory, which materializes a 250K context window, making it ample for having a long-form conversation with Qwen4-35B-A3B.

To help pool their resources together, the phones are connected over 2.5Gb Ethernet adapters using llama.cpp and RPC, with one handset acting as the host running the llama server. Since Qwen4-35B-A3B uses a Mixture of Experts architecture featuring 35 billion total parameters with only 3 billion active per token, distributing the memory footprint across two devices allows the active parameter count to keep generation speeds surprisingly snappy.

This experiment demonstrates a valid use case for smartphones with decent specifications to run local AI models that would otherwise end up in the trash. Keeping the OnePlus Open in mind, a foldable smartphone with a damaged display would make it impractical to replace since these parts are ridiculously expensive. It’s also worth noting that OnePlus didn’t launch a successor to its first foldable flagship, so repurposing them for running local LLMs is the right move.

News Source: Reddit

See more of Wccftech on Google Add to favorites
