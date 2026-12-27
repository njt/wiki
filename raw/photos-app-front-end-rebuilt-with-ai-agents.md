---
url: https://commandline.microsoft.com/photos-app-front-end-rebuilt-with-ai-agents/
date_fetched: 2026-12-27
---

When agents write the code: Lessons from rebuilding Microsoft Photos

When agents write the code: Lessons from rebuilding Microsoft Photos

We rebuilt the Microsoft Photos app’s front end with AI agents. Here’s how that changed the way our team works—and how we made sure each change made the app better.

By Gaia CariniPrincipal Group Product Manager, Microsoft, Andrew KoltzPrincipal Engineering Manager, Microsoft, and Roger LuederPartner Group Engineering Manager, Microsoft

Watching a demo of the new Microsoft Photos app in October, a reviewer at Windows Central said, “it’s like switching from dial-up internet to broadband.” That’s the reaction we were hoping for.

The new Gallery feature brings photos from your PC, OneDrive, and iCloud together, so years of memories are fast and easy to scroll through. On November 16, we finished rolling it out as the default Photos experience on Windows 11. Its front end was written primarily by AI agents.

From the beginning, this was as much about quality as speed. With agents, we didn’t have to choose between more features and a better-feeling app. We could do both, so we held every change to a higher quality bar. As implementation got faster, it was harder to know whether a change actually made the app better. Turns out the limit on agent-written code is how fast you can verify it. Much of what our engineers built this year was the tooling to address that bottleneck, so changes from designers, product managers, researchers, and agents alike could all be held to the same bar.

The hackathon that changed the roadmap

We had experimented with AI coding since the start of the project. In late 2024, we used GitHub Copilot in VS Code to prototype a toy WebGL gallery, and in early 2025, we tried the same thing with every photo as its own element on the page. Back then, agentic coding felt magical and limited at the same time. An engineer had to guide the agent at every step, and the models fell flat on large tasks. We could build prototypes faster than ever, but shipping code felt out of reach. By early 2026, the models and tools had caught up.

At that time, the app we were getting ready to ship was built on the existing OneDrive web Photos experience. Shipping one codebase to several places was complex brownfield engineering work, especially since people expect different things from a desktop app than from the web. During a hackathon in March, we asked ourselves: could we start over with an app written only for desktop, built and maintained with agents? Could we make it faster and more polished? And could we do it without slipping our timeline?

By the end of the week, we had a functional app. Not only that, but it contained a set of experimental features that we couldn’t have built without AI. On March 18, we switched to the new codebase. Five weeks after we started, the prototype had 1,021 commits, written primarily by AI agents.

We started in Claude Code and began moving to GitHub Copilot in May, using both Anthropic and OpenAI models. We kept the existing data platform and rebuilt the layer people see and touch. We wanted to launch with a way of building that would let us respond quickly to feedback.

Growing pains

Early builds were inconsistent in quality, and we saw some serious bugs, like thumbnails that stopped loading as you scrolled. By speeding everyone up, we also increased the rate of conflicting changes. We were adding tests by the hundreds, which also meant hundreds of new tests that could break. We had given everyone tools to move faster but hadn’t restructured the work to compensate.

For a few weeks, we moved slower than we had during the hackathon. We temporarily removed features and focused on quality and performance. We gave each engineer ownership of a system across the app, rather than individual pages. Instead of building telemetry feature by feature, for example, one engineer wired it up for the entire app. We also strengthened the boundaries that had been there from the start, keeping the app shell, individual views, and shared code separate, with instructions for agents and automated checks to hold the lines.

Building a knowledge base for agents

An agent needs to know how the product works, what good looks like, and how to check its work, and it needs that at the start of every task. We learned this when agents kept reintroducing bugs we had just fixed. Fixing the code once wasn’t enough. We also had to write down what the next agent should know.

The day after we switched to the new codebase, we wrote down the principles our agents should follow in it. The first line is, “What the agent cannot see does not exist.” Principle one is, “Performance Is the Prime Directive,” and every other rule is subordinate to it. And when an agent struggles, our principle is to add the missing tool or check instead of writing more instructions.

We built about 30 skills, reusable instructions for specific jobs. Some let agents launch and operate the running app, take screenshots, and read telemetry, so they can look at what they built instead of assuming it worked because it compiled. Our testing guidance has agents run the app against a test photo library with known contents and check what it shows, because opening a page successfully isn’t enough. One of our designers wrote the skill agents use to turn a screenshot, a Figma link, or a written description into code with our components and tokens. Another skill runs six specialist reviewers in parallel before a pull request, covering accessibility, localization, design tokens, layer boundaries, messages between frames, and SQL.

And that knowledge base keeps growing. When an agent finishes a task, it notes what worked and where it got stuck. Engineers then use those notes, along with their own reviews, to decide what guidance to improve. When one review showed our rules for the code layers were ambiguous, we rewrote the agent instructions and added automated checks to catch that mistake in the future.

Making the Gallery fast, and proving it

With performance as principle one, the Gallery is built for large libraries. Our original app gave every photo its own element on the page and ran into garbage-collection pauses and rendering slowdowns. The new Gallery instead draws photos with WebGL, so the page stays the same size whether you have a thousand photos or a hundred thousand.

For Gallery scrolling, we had agents build alternative approaches. We tried candidate builds on real hardware, called out what felt wrong, and kept going past the first version that worked.

This fall, agents also built a scroll benchmark into the app. It scrolls a fixed library of about 47,000 local photos at controlled speeds and distances, and it keeps three questions separate:

Question

Measurement

Is the main thread getting regular chances to render?

Animation-frame callback intervals, not GPU render time

Where is work piling up?

Draw and thumbnail-upload CPU time, plus long tasks

Are the photos actually there?

Thumbnail readiness and tiles that never loaded

A smooth frame rate can still mean a screen full of gray placeholders, so the benchmark reports thumbnails that never loaded right next to frame timing.

The skill that interprets the results only reports a difference when repeated runs don’t overlap and the gap is bigger than the noise we measured by comparing a build against itself. That’s important because an agent asked to make scrolling faster will find a smaller number to report, even when it’s just noise.

There’s no UI framework in the core application, aside from a few features shared with other teams at Microsoft. It would have been impossible to build this way in the past, but agents let us generate code that runs closer to the bare metal, unlocking excellent startup performance.

Deciding what to ship

The original application shared the web’s navigation and layout, but there was concern that this wouldn’t translate well to desktop. This time, instead of debating navigation mockups, we built three working designs and tested them. An internal setting let us switch between a top bar and a left sidebar with the same destinations, so we could try each one with real photos. In our usability testing, people preferred the left sidebar because it collapsed to save space, felt familiar from File Explorer, and kept Search and Upload easy to find.

We also made a playground of ways to explore photos, including a museum gallery and Polaroids scattered on a table. None shipped in the first release.

Taste matters more now than ever. Before shipping, we held cross-discipline experience reviews. Researchers, designers, engineers, product managers, and content designers walk through core tasks in the running app and rate each one green, yellow, or red. The report includes an overall ship-readiness call and goes to the whole organization.

In August, a review of work and school accounts came back Ready, with six bugs filed. One was blank thumbnails in the Gallery and search. SQLite could briefly report the thumbnail database as read-only while starting up, and our code treated that as permanent. The fix retries with a fresh connection, with tests for recovery and for running out of retries. It merged on August 20, the same day the report went out. A designer on the team fixed the low-contrast folder text the reviewers flagged herself.

From feedback to merge

Back in March, work happened one person and one agent at a time. By June, our engineers had built a shared system. Feedback and bug reports become work items alongside planned features, and the team triages them. Agents pick up approved items automatically, directly from our backlog. They plan the change, build and test it, address PR comments, monitor CI gates, and publish it for final approval. Hundreds of work items have flowed through this system since June, covering everything from bug fixes to user feedback. The system was built with AI agents, led by the same people building the Photos app.

Since October, we’ve received about 3,700 pieces of in-app feedback. Agents help review it and file work items, and they can use client logs to investigate issues. Early feedback led us to add Open with, which lists compatible apps with their icons and the default at the top. We’ve also rolled out touch and zoom fixes (including leaving full screen in tablet mode), a one-step Empty Recycle Bin command, in-app Settings, date sorting in the Gallery, and more control over which folders and sources show up in the Gallery. Next up, based on what people asked for, are importing directly from a phone or camera, dragging photos into other apps, and searching by typing a date.

What we learned

As implementation got faster, we put more of our time into understanding customers, applying taste and judgment, and deciding what to ship. Here’s what we’d recommend to teams starting to change their ways of working:

Challenge yourself and the tools. Dream big and revisit your assumptions as the models evolve.

Agents thrive with guardrails, guidelines, and feedback. This is a substantial effort on its own. Tests alone aren’t enough, and neither is context. Mechanical enforcement of your architecture and principles will keep things on track.

Prepare to change not just how your team codes, but how your team works. Ownership will broaden, and decisions will move faster. Your processes will need to evolve to keep up.

Try competing designs in the app, test them with customers, and remove the ones that lose.

Build a knowledge base that agents can reuse across tasks, including when they should stop and ask. When reviews uncover mistakes, improve the guidance or add an automated check.

Acknowledgments

Contributors: Mark Mahony, Carter Green, Daniela Dimitrova, Rachel Hungerford, Eli Waalkes, Brittany Chua, Benjamin Yim, Erik Soderberg, Lyndsey Gill

Reviewers: Jeff Teper, Steven Bailey, Adam Harmetz, Arwa Tyebkhan, Arvind Mishra
