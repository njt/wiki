---
url: https://panemog.pdl.wtf/
title: "Panemog — Death to Electron"
author: "Panemog authors (pdl.wtf)"
date_fetched: 2026-12-13
date_published: unknown
topics:
  - coding-agents-and-frameworks
  - developer-tools
---

Panemog's homepage is a manifesto, currently one section: "01 / Death to Electron." The pitch is that wrapping coding-agent CLIs (`claude`, `codex`) in Electron GUI apps — "some TypeScript YouTuber's 400 MB Chromium cage with a React sidebar" — is the wrong shape for the tool. Instead, Panemog runs the stock CLIs natively inside Zellij, claiming zero RAM tax and no dependency on a wrapper developer's release cadence.

The framing is deliberately aggressive ("peak cucked behavior", "crutches for people who fear the shell") and it makes a real technical argument underneath the sneer: GUI wrappers add a heavyweight layer between the user and the CLI the agent was actually built for, with memory cost and update lag as the price. Whether Panemog is more than one screed of positioning is unclear from this page alone — there's no feature list, download, or docs in the fetched body — so this source is best read as a position statement in the terminal-vs-GUI-agent-harness debate rather than documentation of a working tool.
