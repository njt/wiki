---
url: https://melboucierayane.com/courses/persistent-agents
date_fetched: 2026-12-27
---

# Persistent AI Agents: Engineering the Harness That Outlives Every Session

Free course · 8 modules · 36 lessons

Muse, Dots and Claude Duet go on working when you leave. An agent that works for weeks must survive the end of its program, a crash, a change of model and a night alone. This course explains how, one idea at a time.

It is a course of theory. There is nothing to install, and no code to read. You follow the agent of one small online shop for more than five months, and each lesson begins on a day when something goes wrong. The shop is invented. The mechanisms and the sources are real.

Start the course## Why now

In the autumn of 2026, three companies presented a personal agent within seven weeks. Each of them goes on working when its user is away.

| Agent | Presented | While you are away | 
|---|---|---|
| Muse, by Meta | 8 September | It works on after you close the app, and comes back when it needs your approval. | 
| Dots, by OpenAI | 29 September | Each one works on a computer of its own, in the cloud. | 
| Claude Duet, by Anthropic | 21 October | It writes to you first, and asks before it sends an email or makes a payment. | 

A language model can’t do this alone: between two calls, it keeps nothing. So what remembers, what wakes the model up, and what decides that it must ask first? The answer is the program around the model, called the harness. This course explains how such a program is designed.

## What this course is, and what it is not

I have been learning about persistent agents since the autumn of 2026, and I decided to share my point of view. This is my experience of the subject. It is not a set of rules, and it does not claim to be the truth: other designs can be right too.

It stays at a high level. You learn the parts of a persistent agent, and the reason for each one. A real agent needs more than that, above all to be secure and not only efficient. I will add those concepts to the course as I go.

## Agent architecture in eight steps

Each step adds one capability to the agent. The course follows the same eight steps, in the same order.

## The Persistent Harness: State That Outlives the Process

The harness is the program around the model. This module follows one agent from its first evening to its fortieth night: what its harness keeps, where, and what each run reads.

## Durable Agent State: Atomic Writes and File Locks

Everything that the agent keeps is in one file on the disk. This module protects that file from a crash in the middle of a save, and from two programs that save at the same moment.

## Cross-Session Context: One Conversation, Any Model

A model can be replaced, a session can disappear, and a history can become too long to send. This module keeps one conversation going through all of that, and gives the model each way of working only when a job needs it.

## Durable Execution: Resuming an Agent After a Crash

A program can stop at any instant. This module decides what must already be written at that moment, so that the next start can continue without repeating an action.

## Background Subagents: Work That Continues Between Turns

Long work leaves the conversation and goes to separate workers that only read. This module says how they start, what their reports are worth, and how to notice that one has died.

## Durable Approvals: Human-in-the-Loop Across Restarts

The agent proposes, and you decide. This module gives your yes one exact object, keeps every change inside the shop’s files, keeps strangers out of the agent’s memory, and keeps your passwords away from the model.

## Self-Waking Agents: Standing Goals Without Idle Tokens

An agent that works while you sleep needs a goal that code can check, a reason to wake a model, a limit, a memory that somebody tidies, and a rule for what it may do before you ask.

## Unattended Operation: Remote Approval and Production Readiness

You leave the computer, and the agent goes on. This module lets you answer from your phone, shows how to judge runs that nobody watched, asks for evidence before two weeks alone, and ends with the whole agent on one page.

## Structure of a lesson

- 01Where you are going What you will be able to explain at the end, what you need to know first, and how long it takes. 
- 02A day in the shop Something goes wrong, and you guess why before you read on. 
- 03One idea at a time The idea, an example, a drawing, then a question. There are three or four ideas in a lesson, and a new word is explained where you need it. 
- 04The same case again The day is played a second time with one change, so you can see what made the difference. 
- 05Check yourself Questions about situations that you have not seen. A wrong answer tells you why. 
- 06One sentence to remember Each lesson serves one idea, and says it again at the end in one sentence. 
- 07Going further Details and sources, folded away. You can skip them on a first reading. 

## Prerequisites

- Knowledge
- You know what a file, a folder and a program are, and you have used an AI chat. You do not need to know how to program.
- Procedures
- Some lessons show a procedure in plain words, 12 lines at most. The second lesson explains how to read one.
- Order
- Each lesson uses only the words of the lessons before it, so read them in order the first time.
- Time
- About 20 minutes for each lesson, with its questions.
- Cost
- The course is free, with no account.

## Further work

The last lesson, The Whole Architecture, puts every part on one page and says which ones to build first. The lesson before it, Production Readiness, says what you must know about an agent before you leave it alone for two weeks. Each lesson ends with its sources, and a reason to open each one.
