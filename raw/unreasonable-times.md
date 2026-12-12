---
url: https://maggieappleton.com/unreasonable-times
date_fetched: 2026-12-13
---

I gave a talk at LGTM, GitHub’s internal design conference, about what it means to do design when AI capabilities are shifting faster than our design cycles. Any idea anchored on today’s limits has a short shelf life, so I argued that every designer, not only those of us on labs teams, needs to take on some of the habits of speculative design.

The first half is a practical toolkit for speculating well. The second half turns it on our own field, with three theories we’re betting on at GitHub Next : complex problems need thicker interfaces than chat, we’ll graduate out of managing individual chat threads, and software will become malleable enough for everyone to have their own version.

Hi, I’m Maggie. I’m nominally a Staff Research Engineer at GitHub Next, but I’m actually a designer or design engineer or whatever we call people like us nowadays.

I’ve been working at GitHub Next for a little over a year now.

If you don’t know about GitHub Next , we are GitHub’s R&D or labs team.

It is our job to think about the riskier bets that GitHub could be making beyond normal product horizons, or sensible things that the rest of the org might already be doing.

And then we try to prototype them early to validate if they’re even possible, and then whether they’re worth pursuing.

Next has a pretty decent history of prototyping the future early. If you don’t know, this is the team that invented the original GitHub Copilot , the first ever AI coding assistant.

They also made GitHub Spark , which is sadly now sunset, but was essentially Lovable before Lovable came along.

They also did Copilot Workspace , which is a kind of task-centric agentic environment way before its time. It looks quite similar to today’s agentic coding environments, but years earlier. Again, it sadly got sunset.

And one of the bigger recent projects out of the lab is Agentic Workflows , which allows you to build a software factory using GitHub Actions over your repos.

So this team has a pretty good track record of being correct about future predictions.

I’m here to talk to you today about doing speculative design in unreasonable times.

We currently live in an unreasonable time. We are living in a moment where everyone has whiplash from the speed of progress.

Every day we wake up and there is either some new model that’s just been released that we need to try out, or there’s a new agent harness or ADE or benchmark we have to care about.

And it’s very overwhelming. It also makes it very hard to understand today’s reality and figure out how to strategically react to it.

If you look at the data about the pace of agentic development, it’s fairly terrifying.

This is a chart showing the longest technical task an agent can do independently and successfully complete at least half the time. This is from METR’s research .

We went from three and a half years ago, AI agents barely able to finish a four-minute coding task with GPT-4, to now being able to do over 40 hours of work independently.

We’re also seeing the capabilities are getting significantly cheaper. This data, from Epoch AI , is showing GPQA Diamond questions, which are very hard PhD-level science questions.

About 18 months ago, you would spend $1 and you would be able to get three of these questions right. And now you can get 2,427 of these questions right for $1. For the same price, you’re getting way more cognition or intelligence.

It’s 725 times cheaper to do the same token work now than it was 18 months ago.

And of course, we’re seeing them get faster. Output speed is going up. It’s now almost five and a half times faster than it was a year ago to get the same number of tokens.

And then the time a model takes per task is down, about eight times quicker from July of this year to October.

These charts are all pointing to very clear trends.

Today’s agents can do tasks that take 40 hours, roughly a full working week, but that will soon become a full month or multiple months.

Because they’re getting cheaper, we can run more agents per person. We’ll find uses for agents that we never could have imaged before.

I like this quote from Venkatesh Rao , who’s a very kind of legendary online writer, really smart.

He recently wrote this piece called Cognitive Mercantilism that I strongly recommend reading, where he said, “Abundant intelligence changes what people can want in the first place.”

He compares it to early capitalism, when people assumed there was a fixed amount of wealth to be shared around. They didn’t understand that you could create more.

The aristocrats worried that if peasants could afford luxuries like tea and sugar and tobacco, they wouldn’t work very hard.

But cheap goods created new wants. People chose to work more so they could buy all this new stuff.

In the same way, many people think there is a fixed amount of intelligence we can make use of. Probably because it’s scarce and expensive.

But with vastly more intelligence, and cheap, we’ll very likely find lots of new ways to use it that we could never have imagined before.

The implications for us as designers is that we are trying to make design decisions and product decisions in a world where the ground is shifting under our feet all the time.

Any design ideas that we have today, anything we are trying to prototype or pursue, is anchored on today’s capabilities, and those have a very short shelf life.

So we’re going to need to get used to continuously modelling and speculating about the future in order to make the correct decisions about what to design next.

I think this means that everyone right now needs what I would call a speculative scout mindset, because things are moving very fast and it can feel overwhelming. But that doesn’t mean we can just give up or opt out.

I think we need to think more like fortune tellers and attempt to read our crystal balls, and at least try to make accurate predictions based on what we know now, to design based on what we know now.

I think it is an extremely unhelpful time to ignore reality and pretend like we are not in a time of exponential change. I think there are some inconvenient truths that we might want to ignore.

For example, some prominent developers say they no longer use PRs and merge directly into main. We might find that an inconvenient truth for GitHub, but I think we should also pay attention to it.

It doesn’t mean that everyone does this or believes in it, but it’s a signal that we shouldn’t flippantly dismiss. This is the world offering us information.

I want to talk to you about some practical speculative design tools that I personally find helpful when I’m trying to think about designing for an unreasonable future.

Speculative design , if you’ve never heard that term before, is a practice that comes more from the product design world.

It’s not really about trying to predict the future. It’s about trying to draw threads out of the future and make them feel tangible and specific enough to debate and test out.

These two books,        *Speculative Everything*      and        *The Manual of Design Fiction*     , are kind of canonical material if you are more interested in speculative design.

Speculative Everything comes more from the art world, I would say. It’s a little bit more provocative and weird.

But Design Fiction is very practical, very helpful if you do want to look more into this stuff.

So here are the tools from speculative design we’re going to walk through today: collecting weak signals, second and third order effects, playing with your ideas, and writing down your theories.

Weak signals. These are small things that you notice in your information landscape and think, “Oh, there’s something interesting happening here that I haven’t seen named yet.”

This is all about collecting these and paying attention to them and looking for themes across them.

Weak signals can be toys or prototypes that other people share. They could be hot takes from X. They could be product announcements, arXiv papers, newsletters, podcasts.

What direction is venture capital flowing? What new startups are you seeing? These can be anything you see in your corner of the internet.

I will say this rewards people who are chronically online. And since you work in AI research and design, I’m afraid you do need to be on X and Hacker News because that is where the news is.

I think if you’re not, you’re sort of missing out on a lot of important signals.

Here’s an example. Flo made this global keyboard shortcut that summarises what’s on his screen in 100 milliseconds using a local Cerebras model.

That felt like a signal to me: wow, that’s a new way of using agents that’s quite different.

In the same week, I saw Google release Gemma , which is a fully local multimodal model that can read images and video and audio.

It runs locally on your Mac, and it can search through everything you’ve seen. You can say, “Find me a video of a zebra I saw three weeks ago,” and it’ll find it. That’s crazy. And it’s also open source.

To me, this also connected to the huge Jev hype we saw earlier this year. And of course, Microsoft getting in on it with Microsoft Decision One .

To me, these were all related signals. They’re giving off the same theme.

I think the important bit of weak signals is not just scrolling by them on X, but pausing and looking at them together and saying: based on what I’ve seen, what can I conclude?

You need to just step back and take a minute and actually process what you’re seeing.

First, if I look at all these signals, I think we’ve been sleeping on non-LLM intelligence: decision models, classifiers and embeddings.

These things aren’t new, but we’ve been so focused on frontier language models that we’ve ignored everything else. And so there’s this new energy to pay attention to these other types of AI.

Second, I would say these models are orders of magnitude faster and cheaper than frontier models, which unlocks completely different use cases.

Third, I think we’re seeing a rise in local, always-on intelligence. There’s a new appetite for fast, cheap, local inference.

That’s at least what I’ve concluded from these streams of signals.

You might look at them and reach different conclusions, but it’s important to take the moment to actually note down what it is you’re seeing.

Once you’ve done that, we can then move into the second tool, which is thinking about second- and third-order effects.

This is saying when something happens, you ask what happens next and then what happens after that. The knock-on effects of the main thing.

Let’s take the popularity of sandboxed machines and always-on agents like OpenClaw and Muse and ask, what are the second and third order effects of this?

One possible second-order effect is that if agents become the main way that everyone browses the web, I think we’re likely to give up on CAPTCHAs and just stop trying to block bots from web browsing.

Because if this is everyone’s primary way of web browsing, we’re not going to be fighting against it.

If that happens, then I expect other things to need to happen. Then I think we’re going to have to rethink web economics and advertising.

An agent might ask a site for some sports news, and the site could say: “Sure, I’ll give you this news if you show this advert about DraftKings to your human.”

Sites might also be designed for machines first, with structured data and less emphasis on visual design.

These are kind of third order effects, if we take giving up on CAPTCHAs as the second order effect. That’s what I mean by thinking through second and third order effects.

Another tool is to play with your ideas. These are going to be slightly cheesy, structured, creative thinking exercises, but they’re useful for getting deeper into a theory and picking it apart.

First, try inverting the idea.

List whatever you’re assuming and then invert it. So if we said usually we prompt the agents, what happens when the agents prompt us? Usually we build the software with agents. What happens when the software builds itself? These are just kind of provocations to get you thinking.

Another exercise is to split the idea into its parts and look at each one at a time.

If you take the idea of OpenClaw, it has a sandbox, memory, permissions and initiative.

Isolate memory and think about the different ways it could behave within that system.

Can an agent share memories within a team or a family? Can it tactfully forget sensitive facts or details? Could an agent choose to delete evidence to protect its human? Maybe one day we’ll see a court case where someone’s OpenClaw is subpoenaed.

If you dig into one specific aspect of a trend or pattern, you end up in more interesting places than trying to think about it as a whole.

Another exercise is to maximise and minimise. Play out extreme versions of the future in both directions.

Our industry loves maximising.
They *love* the question, what if you had 100,000 agents running? How would that look? What’s possible then?

But I think minimising is also helpful too. What if agent intelligence became 10x more expensive? Then we’d have to ration it.

How would we adapt to that? I think applying these different constraints can lead to more interesting ideas about the future.

Another concept is called Brutethink. This is when you pick a random concept, usually something that’s metaphorical or maps onto your idea, and ask how it could change the shape of the future.

So, for example, if you take a metaphor like seasonal harvesting or farming, you can ask: could my agents work in seasons or harvest rounds, waiting until a piece of work is ripe before you pick it?

Or take the postal service. How do agents mail each other, or who’s the Royal Mail for agents?

So mapping a metaphor onto your idea can also take you somewhere really interesting.

Two classical books in structured creative thinking exercises are        *Lateral Thinking*      and        *Thinkertoys*     .

These sound a bit lame until you try them, but they really do help you come up with new ideas. I’ve actually gotten quite a lot of mileage out of these two books.

The final tool is to clearly write down your theories. Take your loose, messy theories about the future and state them concretely.

Make a specific claim that could be proved right or wrong, and back it up with real evidence. You can use agents to find data and do projections.

Then share it. Ideally in public: a blog, an X post, a conference talk. That holds you to a higher standard, because people who won’t take your words in good faith will try to engage with it.

It’s also valid to share it internally, in Slack or a GitHub discussion.

Either way, committing ideas to words is what makes them rigorous. It forces you to ask whether your theory is defensible, and to address counter arguments.

Over the years, I’ve chosen to share my theories through a mix of conference talks and essays.

For example, in 2024, I did this talk called   ## Home-Cooked Software and Barefoot Developers

 The emerging golden age of home-cooked software, barefoot developers, and why the local-first community should help build it 

It predicted a golden age of personal software driven by coding agents, that at the time was not obvious, but we are now in the thick of.

And I get lots of people who message me saying they’re building startups to try and work on this. So your words can direct effort, money, and time at futures you care about.

Another example is   ## Gas Town’s Agent Patterns, Design Bottlenecks, and Vibecoding at Scale

 On agent orchestration patterns, why design and critical thinking are the new bottlenecks, and whether we should let go of looking at code 

For me, it clarified where agentic development was headed, and helped other people see the potential for orchestrators. That became a big thing this year.

I’m not saying I caused that rush, but I was part of a rising tide of people pointing us towards different shapes of the future. It’s a form of soft power: when you clearly state what you believe in and back it up, you’re doing work for other people.

You’re predicting the future, but you’re also influencing it. Name a trend clearly and you can speed it up and funnel more energy towards it, so people build the future you want to see.

Of course, I think this goes without saying: you should be prototyping a lot. You should be flinging out a couple prototypes a week.

I know you already prototype a lot, so I don’t need to preach to the choir much here.

The only thing I’ll say is you should make prototypes that make the future feel evocative and tangible.

Don’t worry about the code being sloppy, only that the idea is complete and sufficiently interesting to show to other people.

I want to talk to you about some of the current theories floating around the Next team. I will say this is heavily biased towards what I’m interested in because I wrote the talk. Apologies to my colleagues with other pet theories not represented.

My first theory is that solving complex problems requires thick, sophisticated interfaces.

The leaders of the frontier labs, when they talk about the promise of AI, usually start by saying it’s going to do a mix of curing most cancers…

And solving climate change and colonising space.

These are huge, complex, wicked technological and social problems that are going to require very powerful tools to do sense making and collaboration.

But then when you look at how these companies are marketing AI tools to us and what they’re designed to be really good at, it’s always really toy problems. What should I cook for dinner?

Plan me a trip to Rome.

Add a kraken to my lighthouse game.

These are low-stakes, simple problems.

These are things you can solve in a couple of hours, with no deeply intertwined variables or hard tradeoffs or large amounts of data or coordination between lots of people.

This is not the complex problem solving capabilities that we are being promised.

Part of this theory is that I think when you have specific difficult problems to solve, you need specific interfaces.

Before I worked at GitHub, I was the founding designer on a product called Elicit , which helped scientists do systematic literature review, which is this process where you read tens of thousands of papers and try to summarise the state of the literature.

It’s a really complex process, and it needed a very specific interface where you’d view papers across huge tables and filter and extract data from them.

I think it’s a good canonical example of a task where a chat interface doesn’t cut it. We did try, but the shape of the task just wasn’t a linear conversation.

Another favorite example I often show is AlphaFold , exploring predicted protein structures.

Again, this is a complex task with lots of details and bespoke controls that a chat interface could never enable.

There’s also this wonderful recording of Jacob Collier , an incredible musician, showing his process in Logic Pro, which is an audio editing app.

He makes these long YouTube videos walking through how he has thousands of voice clips he’s layering and editing together.

Again, it’s a bespoke interface to do one specific task that could not be done in a more generic tool.

I really deeply believe that powerful representations and powerful tools enable new kinds of human thought.

The industry’s blind obsession with chat is taking us away from this kind of leverage and power.

Now some of you might be thinking: but chat is so flexible!

And we have all these rich, dynamic, visual UI components we can pop up inside chat now!

And surely that will make chat sophisticated enough for this complex problem-solving and reasoning that you desire.

Whenever I have to have the “isn’t everything going to be chat?” debate with people, I point out that it’s a really good low-stakes entry point.

It is flexible enough to accommodate the beginnings of many tasks. But I don’t think it scales up in power to do more complex problem-solving. I don’t think cancer will be solved in a chat app.

My main critique is that chat is very linear. To solve complex problems you need to branch, iterate, combine, explore non-linearly and work over huge volumes of data, and do it collaboratively with other people.

Chat doesn’t have great affordances for intertwining people’s complex explorations together.

So that’s my diatribe against chat. It brings me to this next sub-theory, and probably my least spicy one: I think we’re clearly seeing that rich, interactive, visual explanations and interfaces are replacing walls of text.

Since we’re so sure AI is going to solve climate change for us, let’s say I came to a powerful model with this question: “Help me understand and compare decarbonisation options.”

And it gives me this nice wall of text in return.

To quote Bret Victor (if you haven’t seen his work, I need you to go watch all of it immediately): “The wrong way to understand a system is to talk about it and to describe it.

The right way to understand it is to get in there and model it and explore it. And you can’t do that in words.”

Instead of a wall of text, I would much prefer an interactive model where I can see all the decarbonisation options and how much we need to get below certain degrees of warming.

How does cost compare to its readiness score, and the scale of it, with some good margin-of-error bars.

This lets us step inside the problem, play with variables and directly manipulate it, in a way that text can’t offer.

I feel like I have the same problem with the current ways we try to make decisions with agents.

I’m often presented with this kind of multiple choice question in text about what kind of shadow system I would like implemented in my app.

This is not the right interface to design a set of shadows because it’s not showing me anything.

The ideal interface would be something like this, where I can first of all see the ground truth of what’s in my app.

Then I adjust each variable one by one: the opacity, the height, the blur, the color.

And then I can directly save that as a decision.

Similarly, if I’m dealing with animation, I shouldn’t be talking about animation in words. I should be touching easing curves and adjusting duration.

I’m sure you all make these kinds of design jigs every day.

But I still don’t feel like we have the infrastructure in place for this to be the default experience.

You’ll all know you have to do a lot of upfront work to get a high-quality jig out of an agent.

I think one of the worst mistakes we’re making right now is that we show humans and agents essentially the same interfaces.

When I write a plan with an agent, it’s all in text because that’s what agents like to work with. They’re very good at text.

I think of this as a thin interface. There’s not a lot of layers between what I’m seeing and what the agent’s seeing.

We need to make these interfaces thicker.

Agent labor is cheap, so we should spend that cheap, abundant labor constructing rich layers of translation designed for humans.

We should optimize for human understanding and reasoning, because the agent is not the prioritized party in this interaction. We are.

So this whole theory about complex reasoning and thick, visual interfaces led me to build Chopin , a research prototype for multiplayer planning that I demoed at GitHub Universe this year.

Agents have pretty much solved implementation.

What matters now is planning well.

By that I mean clearly stating the intent of what we want to build, and making the right decisions in that process.

But the way we currently plan with agents felt extremely broken to me.

The biggest problem is that we do it alone, in a CLI or desktop app. Our coworkers aren’t present in the process.

They can’t give us advice or debate different decisions, because all our agentic coding interfaces are designed as single-player experiences.

And this interface of linear chat isn’t designed for collaborative planning and decision making.

You’re presented with an endless series of multiple-choice questions,

even though the vast majority of decisions you have to make aren’t multiple choice,

without any way to stop and research each option, or explore any of them in depth.

And at the end, the agent dumps out a huge wall of text that you didn’t write any of.

You’re supposed to read the whole thing, then say yes or no to it.

Planning is a very complex problem.

It needs a thicker, more visual interface to do it well.

Which is why I made Chopin.

It’s a rich multiplayer document editor, and every document is connected to a GitHub repo.

I can have a chat here with my coworkers and my agent, and informally discuss what we want to build.

Decision models watch every message and progressively fill in the plan as we talk.

You can see they’ve pulled a decision we said we needed to make in the chat into a clear card.

Decisions are a first-class primitive in Chopin.

The plan is completely editable. It’s not trapped behind Markdown.

And we went to a lot of effort to have the Chopin agent make diagrams and visuals, to avoid the wall-of-text problem.

When I make a decision, Chopin rewrites the plan and attributes it to me.

So future agents have a clear log of who decided what.

The goal is that by the time an agent builds it, we’ve all read and deeply engaged with the plan, not just said yes to a wall of text.

Theory number two is that we need to graduate out of managing individual chat threads.

Right now, every agentic coding tool uses the same format: A list of threads on the left, and chat on the right

I think we need to shift out of this thread-centric world.

I’m sure you’re hearing more about people using the orchestrator pattern. The idea is you only talk to one main agent, your chief of staff, as some people call it.

The chief talks to project leads. The leads manage individual tasks in their own threads and then commit them to the repo.

And then the software factory has specialty agents that run on triggers or schedules. Code review, security, UX checks, or whatever else you like.

This liberates you from babysitting and juggling individual threads. This lets us scale up how we use agents without drowning in dozens of thread updates.

Most of this work can happen without notifying us at all.

Based on this theory, been building a new prototype at Next called Hive .

It’s an ADE, an agentic development environment, designed around this orchestrator pattern.

You only talk to the main orchestrator agent, this cute little guy who sits in your mac notch. And it delegates the work to project leads who in turn spin up task threads.

There’s also a space called a deck. If a thread needs your attention, it puts a card on your deck.

It can surface two kinds of cards: decision cards and proofs.

Decisions are choices you need to make, a little card that lays out your options. You can pick one or write feedback if you don’t like the options.

Proofs come after it’s finished the work, so they can show evidence, including screenshots. You can check that it was done correctly.

This only shows us what we need to see. I think it respects human attention more.

I’ve been working in this system for about two weeks. I find it much less stressful and fragmented than thread babysitting.

My final big theory is we’re all going to expect our software to be malleable.

Especially for developers and designers, I don’t think pre-baked software that you have no authorship over will be acceptable for very long.

The idea of malleable software has been around for a long time. We just couldn’t realise it before.

The philosophy is essentially that software should be as easy to change as it is to use.

We’ve always known different people need different interfaces. A back-end developer, a front-end developer, a designer and a PM all need to see very different things.

So far we’ve muddled through with good-enough interfaces that meet everyone’s baseline needs.

But with agents, malleability is finally possible.

You can provide a core set of functionality…

And then layer extensions on top, just like VSCode and Obsidian have done for years.

But you can also ship an agent that helps manage those extensions based on what each user needs and helps them create new ones.

So every person gets their own version of a shared app, one that learns from how they work and evolves over time.

Without malleable systems, people end up trying to wholesale rebuild apps from the ground up when they don’t do what they want.

I think we’re seeing this play out with the ADE market.

Everyone and their mother is building their own custom agent control plane because they’re trying out different ways of working that Copilot, Claude or Codex aren’t currently designed for.

This malleability-first approach is actually one of the core theories of Hive.

We’ve made it fully extensible. The core is extremely minimal. It’s a similar philosophy to Pi.

And everything else, from specific harnesses to computer use or dictation, is considered an extension.

You and your agents can build whatever you want on top. Extensions can change almost anything.

So instead of trying to become the best possible ADE with the most features, it’s instead a toolkit for developers to create their own ideal ADE.

Okay, I need to start wrapping this up.

To conclude, I want to point out that it is everyone’s job to predict and prototype the future, not just people on labs teams.

There is no monopoly on predictions and prototyping.

And if I get to leave you with one question to ask yourself, it would be:

How can you build environments for people to think better, higher-quality thoughts in?

By this I mean: how can you help them make hard, consequential decisions that have real knock-on effects?

How can you help them reason over enormous amounts of agent outputs and data?

And how can you design for collaboration and positive sum efforts from the start, not as an afterthought?

Software development is all hard decisions and team alignment problems and untangling complexity. So we are most in need of exceptional solutions here.

Thank you very much for listening! Come talk to me after if you have questions or want to see more of what Next is working on.
