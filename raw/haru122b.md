---
url: https://www.higurashi.ai/haru122b/
date_fetched: 2026-12-04
---

# Haru-122B-A10B-Preview

Scaling Speech AI toward Human-like Interaction

Today, higurashi is releasing **Haru-122B-A10B-Preview**, a 122B-parameter full-duplex speech-to-speech foundation model.

Haru-122B-A10B-Preview is a large-scale conversational speech foundation model with rich emotional expressiveness and natural communication capabilities. Starting today, we are releasing the open weights on Hugging Face, and anyone can experience real-time voice conversations with Haru through the web demo on our dedicated website.

## What's New?

- **Talk to Haru:**We are launching a web demo on our dedicated website, allowing anyone to experience natural, emotionally expressive, real-time voice conversations with Haru directly from their browser.
- **Largest Open-Weight Model:**With 122B parameters, Haru is one of the world's largest open-weight full-duplex models, released under the Apache 2.0 license, which permits commercial use. Researchers and developers can run, study, and improve the model in their own environments.
- **Expressive & Human-like:**By collecting and training on large-scale real-world human-to-human conversation data rather than synthetic speech, Haru achieves natural backchanneling, laughter, and rich emotional expression.
- **9 Languages:**Haru supports nine languages, enabling natural multilingual voice conversations that capture the conversational rhythm, intonation, and emotional expression of each language.

By scaling up the number of parameters approximately 30-fold from Haru-4B, we have also significantly improved the model's intelligence.

The Preview Model we are releasing today is an early-stage model prior to stabilization through fine-tuning. While response quality and stability currently vary, we are releasing the model at this stage to share the potential of large-scale full-duplex speech foundation models with the research and development community.

## 1. Listen to Haru

Laughter, surprise, empathy, natural backchanneling, and overlapping speech. Haru is a full-duplex speech-to-speech model that can speak while listening to its conversation partner and capture their reactions even while speaking.

In addition to this architecture, we place great importance on learning from real human-to-human conversations. We believe that emotional nuances and natural speech timing, which are difficult to reproduce when relying primarily on synthetic speech, are what make communication truly human-like.

Particularly in consumer and entertainment applications, conversation is not merely a means of accomplishing a task. The conversation itself is the value of the product.

Experience the expressiveness of Haru-122B-A10B-Preview through the demos below.

### Japanese

### English

### Korean

### Chinese

### Spanish

## 2. Talk to Haru

Experience Haru's human-like communication for yourself.

Alongside this release, we are launching a web demo on our dedicated website where you can have real-time voice conversations with Haru.

From casual small talk and conversations about your hobbies to roleplaying, feel free to talk to Haru about anything.

For developers interested in using our API, we have also set up a waitlist on the website. We will gradually provide free API access to those who register and notify them by email.

## 3. Open Weights, Open Research

We believe that open research and development by researchers and developers around the world is essential to the continued advancement of full-duplex foundation models.

For this reason, we are releasing Haru-122B-A10B-Preview as an open-weight model under the Apache 2.0 license. Researchers and developers can run the model in their own environments, use it for research and further improvements, and build their own applications.

Despite its large size of 122B parameters, we have also confirmed that the model can run in an environment equipped with an NVIDIA GeForce RTX 4090 (24GB VRAM) and 64GB of CPU RAM, using techniques such as 2-bit quantization and offloading to CPU and RAM.

## 4. The GPT-3 Moment for Full-Duplex Foundation Models

We believe that we are now approaching the "GPT-3 moment" for full-duplex speech AI.

In 2019, it was remarkable that GPT-2 (1.5B) could naturally continue a piece of text. Even so, some may have still regarded it as an interesting toy.

Researchers who believed in the potential of scaling reported scaling laws in 2020, followed by the introduction of GPT-3 (175B) in the same year. In 2022, ChatGPT made that intelligence accessible to anyone through conversation.

Similarly, we believe that scaling full-duplex foundation models will turn them into models that society truly needs. Following dGSLM (2022, 23M), Moshi (2024, approximately 7B) demonstrated their potential, and large-scale conversational speech models such as GPT-Live are beginning to pave the way for real-world applications. We have also scaled our own Haru model from 4B to 122B. The model's intelligence has improved significantly, reaching a stage where we can begin to concretely consider how it can be used in the real world.

At the same time, the intelligence of current models remains limited, and many challenges remain, including improving controllability, integrating external tools, and developing better development environments. Since GPT-3, improvements in intelligence through further scaling and advances in surrounding technologies have given rise to numerous LLM use cases that were previously unimaginable.

We are releasing Haru-122B as an open-weight model. Together with developers and researchers around the world, we will unlock the potential of full-duplex models.

## 5. What's Next

Haru-122B-A10B-Preview is one milestone toward our vision of human-like AI. **We plan to release Haru-122B V1, with improved conversational quality and stability through further fine-tuning, alongside a commercial API around mid-December.**

Beyond this release, we will continue pursuing the following research and development initiatives:

- **Further Scaling:**Improving intelligence and communication capabilities by further scaling model size and real-world data.
- **Fine-tuning:**Continuously improving instruction following, character consistency, and conversational stability.
- **Beyond Speech:**Expanding into real-time visual understanding and generation (video input/output).
- **Tool Calling and Backend Model Inference:**Enabling more advanced reasoning, the use of external tools, and task execution while maintaining natural conversation.

## Join Us

At higurashi, we are looking for people to join us in researching and developing next-generation foundation models that enable human-like communication.

We are hiring researchers and engineers across a wide range of areas, including speech, language, and video dataset construction, large-scale distributed training, and inference infrastructure.

## Acknowledgements

This research and development was conducted with support from GENIAC, an initiative promoted by Japan's Ministry of Economy, Trade and Industry (METI) and the New Energy and Industrial Technology Development Organization (NEDO).

We extend our deepest gratitude to everyone who has supported this research and development, as well as to the open speech AI research community.
