---
url: https://anil.recoil.org/notes/ai-prepping
date_fetched: 2026-12-03
---

I'm getting queries from friends about the dire warnings being issued about how to keep safe in case of an AI-driven societal meltdown. Today, the UK advised people to open a second bank account in case of cyber shutdown. Last week, Ron Lieber wrote in the NYTimes on how his family would get through a shutdown week in Brooklyn if American infrastructure went offline. John Palfrey also wondered whether he’d become an AI prepper.

I’ve been musing about the medium-term version of this. In other situations like social media and misinformation, society seems to never take preventative actions until it's too late. So, assuming the power stays on  for the next few months/years, what might we do today? As AI gets woven into more of the services your family uses, what should we collectively do *now* to prepare?

There are two things I've been doing that are a bit off the beaten path for most people: firstly, have agency over my own digital identity, and to get better control how you consume information.

## 1 Having agency over your own digital id

Before worrying about AI, check the basics of your digital presence: who owns it, who controls it, and who can mess you around? Most people's primary digital identity is their email. If your primary email is compromised, then all sorts of havoc ensues. Many of your online services can be reset, and if your phone is also compromised then you risk serious loss of control.

Along the same lines, if you don't have a good relationship with your email provider, a suspension can be about as bad as the email being compromised! Noah Dunnagan lost access to his Google account last week while using the Antigravity coding agent. He traced the suspension to a false fraud alert from the AI usage, but without the dramatic publicity of his tweet he'd probably still be stuck without email due to Google's famous lack of customer service.

You can get around this by shopping around for dedicated, privacy-centric email providers such as Fastmail, who we use in the Cambridge Computer Lab and are *very* happy with. In addition to being focussed on provisioning secure email, they're also standards-compliant which makes interoperability straightforward no mattter what other devices you're using. The Internet is so open to this sort of 'smallholder' provisioning that Nick Ludlam and I have been running our own mail servers as a a cooperative since the mid-1990s, by purchasing the `recoil.org` domain you are browsing right now.

### 1.1 Towards owning your own agents

Way before agents were a thing, we proposed the Databox, a personal device that would gather your digital records and permit *you* to decide who accessed it. This was an idea ahead of its time, but AI has made it quite practical now. Rather than give all your personal information to third-party agents like Muse, you could instead try to find services like Fastmail that will give you the affordances of AI agents, but under your control. I'm not aware of any such providers yet, but Tom Loosemore and friends are doing lots of interesting work here.

I’m hopeful the (formerly rather high) skill bar for hosting your own services is dropping too. Jan-Lukas Else describes using AI to get back into self-hosting, including getting the rather formidable NixOS running on his home server and automating updates. I don't use NixOS myself, but if you're using local LLMs then it's all self-contained.

## 2 Watching your own attention threshold with feeds

Another aspect of AI is just how attention-sapping it all is, since you can *always* be "doing something" rather than productive actions or just resting your brain.

One thing I've been doing this year to counter this is subscribing to newsfeeds via an ancient bit of web technology called RSS and Atom. RSS stands for “Really Simple Syndication”. If a blog you peruse (like the BBC!) publishes one of these feeds, you give its address to a feed reader you run. The next time the site publishes something, the reader picks up the post and shows it to you like email.

This used to be how most people used to read online sites back at the turn of the century, until one fateful day in 2013 when Google shutdown down their Reader service, which was a (downwards) turning point for the open web. Back then, Science covered what losing Reader meant for academics. You used to be able to export and share your subscriptions with others, and control the information input in the same way as we manage email. Once we lost that control, we descended into the algorithmic feeds of social media, and today increasingly getting AI content shoved directly into our brains.

Luckily, many old feeds still work and there's something of a renaissance ongoing. Jon Sterling has been building NewsDrawer, a modern feed reader for the Mac. My own site has a network view of people I follow, which is where I read John Palfrey's blog on prepping that triggered this post. You can also grab the whole blogroll there as an OPML file, which can be imported into many feed readers. In our research group, we also pipe our colleagues' feeds into into Matrix chat and Zulip.

Shifting to feeds doesn't mean going cold turkey on social media. I find that intentionally selecting what I read first, and then cherrypicking when I dive into "the algorithm" has greatly helped me control my own attention span to minimise doomscrolling.

Brief exposure to social media during the COVID-19 pandemic: Doom-scrolling has negative emotional consequences, but kindness-scrolling does not [...] Compared to a no-information exposure group, consumption of just 2–4 minutes of COVID-related news led to immediate and significant reductions in positive affect and optimism. Exposure to COVID-related kind acts did not have the same negative consequences, suggesting that not all social media exposure is detrimental for well-being. We discuss strategies to counteract the negative emotional consequences of exposure to negative news on social media. -- Buchanan et al, 2021


## 3 Avoiding the eternal polycrisis of the AI

My biggest worry about the AI discourse today is the "boiling-frog" nature. Every week now seems to bring alerts of imminent disaster, like today's call to open two bank accounts and last week's stock-pumping manufactured cryptographic crisis. Will this really help? Or should I have two email accounts instead? What about my phone number? We'll end up thoroughly fed up with hearing about AI while coming to utterly depend on it -- just like happened with social media!

I read my colleague Mike Hulme’s book *Climate Change Isn’t Everything* in the Pembroke Senior Parlour a few years ago (we have a tradition of putting our fellow Fellow's books in hard copy for others to browse through there). Mike observed that in the mid-2010s, "climate" became the explanation for everything going wrong, while avoiding the systemic causative forces behind it.

Any and all social, political and ecological phenomena facing the world today – from the Russian invasion of Ukraine to the management of wildfires – quickly become climatized, explained with reference to ‘a change in the climate’. With complex political and ethical challenges so narrowly framed, arresting climate change becomes the supreme political challenge of our time and everything else becomes subservient to this one goal. -- "Climate Change Isn’t Everything", 2023


This is really frustrating (as someone who works on arresting biodiversity loss!) since the overexposed public then backs away from the topic. This is reflected in the 2026 World Economic Risks where you can see what people are worrying about in the immediate- and longer-term horizons.

I think the challenges around AI discourse are similar. We’ve managed to hand over an huge amount of agency over our digital lives to mega-corps well before AI came along, and now we're paying the price!

Perhaps we need the equivalent of Hannah Ritchie’s superb "*Not the End of the World*", which was a great book to combat climate anxiety! We need a 'constructive optimists' guide to help normal people regain control their digital identities and attentions and therefore gain more control over their own uses of AI. This won't happen overnight, but it's not too late to start "prepping" today.

## Nnerdypepper80 comments · 86 pointsAI 'Prepping' for the Medium Term

AI 'Prepping' for the Medium Term

## NNegitivefrags11 repliesThis isn’t really on the topic of the article but I couldn’t help but notice that the Google Reader shutdown is still generating bad PR for Google even 13 y…

## Bbryanrasmussen1 replyperhaps they knew then what we know now, that don't be evil is bullshit, and sooner or later they were going to do something to turn public opinion against them…

## UulfwIt was always bullshit. Larry Page and Sergey Brin are the 3rd and 4th richest men in the world at about a quarter trillion dollar each ( https://www.bloomberg.…

## SSecretDreams4 repliesBring back the custom Google home pages...

## Eemdash2 repliesBring back iGoogle

## Rreaperducer1 replyBring back GOOG-411

## Rrootsudo20 years ago

## GghastmasterThat was a great time for me! Your comment reminded me to check out my old screen shot. I had a half-life Windows XP skin and google homepage open. May 2, 2009.…

## GGrombobulousBad PR for a very small group of people who still know what Google Reader is. I don’t think Google is wiping their tears away with their container ships of $1…

## Nnutjob2I' more worried about the next Google product cancellation than being enslaved by AI frankly.

## OOroPlaGoogle makes too much money to care. What I never understood is why anyone sincerely believed that Google Stadia wouldn't be killed off a few years down the lin…

## ZzamadatixProbably. It's easy to overestimate how much negative PR from a specific event actually matters, especially when you're in the bubble that is going to hear it. …

## Nnemomarx28 repliesThis misses an obvious one to me - already have some solid wealth in case your job gets obsoleted and you can't find comparable work. Probably own your place of…

## Sskrebbel10 repliesHow to prep: be rich

## Ccyanydeez6 repliesHow to survive the future: don't be dead There's so much existential ignorance that I'm overwhelmed. I watch these forums day in and day out, and then I walk ou…

## Nnemomarx1 replyThere's this fun idea where an AI model will solve climate change by telling everyone what they need to do, as if the issue is that we don't know what would nee…

## CclassifiedAll the while heating up the planet by using LLMs.

## Ggrogenaut1 replyI generally agree with you but also what was it like walking around in July 1939 in poland? How about March 1, 2020 on the west coast of the US? What was it lik…

## Vvinyl7If a person is backwards looking..e.g things were so much worse or things could be so much worse...then the general movement is toward is the worse thing. If a …

## LlenerdenatorTwo things to keep in mind: 1) The average HN poster is not the average person 2) A relatively large plurality of this forum's user base is actively incentivize…

## EeverdriveWe've had the intelligence to solve hunger and homelessness for decades Intelligence (at least narrowly defined) is not the answer to our problems. We lack the …

## Xxnorswap1 replyThat did rather come across as a tech-bro equivalent to, "Why don't they eat cake?"

## Nnemomarx"have a lot of cake to eat" is also maybe good prep advice for some situations. do you think most people fail to prepare for disasters / famine / disruption bec…

## JjmkniIt's so obvious!

## NnextlevelwizardYeah, just be the major shareholder of every AI company, duh? Are people just stupid?

## Sstetrain2 replieshave some solid wealth > own your place of residence outright Can I pick these up at Costco? Do they offer payment plans?

## QQDwQ1There's really no excuse for not having enough money. All you have to do is go to Costco and buy a $10 bill for $5. Then use the $10 bill to buy two more $10 bi…

## TtriceratopsBuying houses on payment plans is very common...

## Mmeindnoch9 repliesMy trick is that whenever I move to a new place, I don't sell my previous apartment, but keep it and rent it out. I now have my own house and 2 additional renta…

## Ggiwook1 replyThat's great but the majority of people can not afford to take out a mortgage (particularly in the current market) let alone buy a home outright with cash.

## GGrombobulousEven most people in the top 10-15% of incomes can’t do this “trick” lol

## Rriiiiiiighht2 repliesYour trick is being rich and/or lucky? If I move to a new place I need to buy it. With what money exactly? How did you get your first house without mortgage?

## NneutronicusAlso retrospectively it has been a "trick" for leaving money on the table relative to just buying index funds.

## MmeindnochHow did you get your first house without mortgage? I work for US companies for US salaries from Europe, so I used that money to buy my first apartment. Then I j…

## Jjr3592"I never took out mortgage, and never will." Tell me you are a nepo baby without telling me you are a nepo baby...

## FFunkyMushroom1 replyThat is a very libertarian solution. It works for you, the individual but is not a general solution. Besides the obvious problems in the housing market, you're …

## MmeindnochIt works for you, the individual but is not a general solution. I mean, that's true for every kind of passive income. That's literally the point of passive inco…

## Ssph[delayed]

## SspicyusernameProbably own your place of residence outright if you can too For most renters / mortgage owners this isn't exactly a choice. have some solid wealth lol

## Aavsm1 reply(Article author here) I probably should have stated this more explicitly, but I was aiming to discuss more immediate actions, like sorting out digital identitie…

## NnemomarxThat's also fair, I just worry any small thing you can do today will not have as much impact. I'm also in the position of not having wealth and a house, after a…

## Ffreshtake12 replieslastbook.org is how to survive. As city dwellers most of us enjoy luxuries like hot water and on demand food delivery, but life in the country really isn't that…

## JjvanderbotCorrection: Nature gives _some_ everything they need. Natural systems cannot support the earth's population as is, unless you include all of man's activities un…

## SscottLobster7 repliesYeah, you'll just have to worry about hundreds of millions of starving former city dwellers descending on your small town to try and feed their families at your…

## Eeverdrive6 repliesBetter to keep turning the ratchet towards more population and more complexity just in case it works out though. /s

## SscottLobster5 repliesWe've been doing it for centuries and it's worked out pretty well for most people. You can move out to the sticks, be a subsistence farmer without any modern ag…

## Eeverdrive2 repliesI'm working on it, trust me.

## SscottLobster1 replySomething tells me you'll come running back to complex civilization next time you get bronchitis

## EeverdriveIronically, I've had viral bronchitis for the past few weeks. It's been awful, but there really wasn't anything the doctor could do for me other than recommendi…

## FflorenYou can move out to the sticks, be a subsistence farmer without any modern agricultural equipment and turn in your car for a horse anytime you like don't threat…

## IirishcoffeeSounds absolutely awful, I hope nobody does this. How can I sign up?

## Jjassyr2 repliesWhen society collapses I will be chatting to Gemma4 about butchering a cow? Get me off this timeline. Something unsettling about relying on AI on how to connect…

## RriiiiiiighhtSurvival is being used rather optimistically. Most of humanity did in fact not survive. Infant mortality was insane. All kinds of mortality were insane. So yeah…

## RrapindI think for this usage though it's basically just an information retrieval tool / encyclopedia right? Packed with a libraries worth of info?

## Rrhipitr2 repliesSometimes I wonder how bad things need to be for humans to give up and people just stop trying to survive. Obviously fake: but whenever I watch zombie apocalyps…

## NnemomarxHistorically the population has recovered from pretty small bottlenecks. Civilization maybe wouldn't, but the disaster has to work very hard to get below 50,000…

## FfedpostPeople do every day unfortunately. The most insidious facet of the hell we've created for ourselves is its stochasticity.

## RrchInitially I thought this would be a field guide for local inference and sneaker net tactics for keeping current with open weights models.

## CcamillomillerWhen I see discussions about collapse of society, it’s always about American society. Other poorer places that already scrap by, or where welfare will somehow…

## Sstuff4ben1 replyThis is nothing new. It's just using "AI" as another reason for the downfall of civilization. Used to be nuclear war, dirty bombs, EMP, climate warming, financi…

## RreacharavindhInteresting. Saganlife.com doesn’t want me visiting their website about aquabrick storage container from the EU/NL. Wonder what we did to deserve that? Asking…

## Sswed420It's never been a better time to disable the modem on internet-connected automobiles.

## Vvariety867513 repliesMoney only has value because society agrees that it does. If the 40% of people who do knowledge work find themselves out of work things will get bad quickly. Lo…

## DdarkwaterLook at what happens in countries that they have their economy destroyed by war They get some pity and prayers for their situation for a few months/years, then …

## Ttrentor8 repliesUntil they get data centers in space nothing will happen the infrastructure is just too fragile to takeover the world yet.

## ZZambyteWill they build a hyperloop stop at the space data center?

## Nnextlevelwizard3 repliesWasn’t there bunch of reason (cooling being primary) why space data centers are a terrible idea?

## Cclassified1 replyApparently investors don't know that, so that's the next hype to get their money.

## MmorkalorkWasn't there an argument about the surface area of radiator panels needed being proportional to the solar array in a reasonable amount or a I hallucinating?

## SsunaurusMaybe the trade-offs seem better for somebody comparing hosting in space to hosting on a planet where society might be collapsing soon?

## Aalcomatt1 replyThose DCs will only be good for 5-6 years max - so if the launch facilities are compromised - they will be junk in short time.

## DdeadbabeLong term, the data centers will be on the moon and people will track lunar orbit to maximize inference capacity.

## PptidhommeI'm realizing that data centers in space might be their plan to avoid a Butlerian Djihad by the masses.

## Iimhoguy1 replyLook at what happens in countries that they have their economy destroyed by war They use USD, EUR, BTC (prices are still expressed in USD for payments)... What …

## CchristophilusGoods and services and hard assets as has happened in previous collapses. I don’t see why it would be different this time. (If / when there is a this time.)

## Nnutjob2If the 40% of people who do knowledge work find themselves out of work things will get bad quickly. Why would that be? I imagine they're not a very violent lot.…

## TtrentorIsn't a week in Brooklyn pretty much standard prep because of snow storms?

## Wwslh1 replyI wonder why the crypto narrators haven't shifted now toward crypto as a measure against the aipocalypse (e.g. banks).

## Nnutjob2What is the rationale for AI attacking banks but not crypto?

## RrighthandShouldn’t the AI societal meltdown be so easy you shouldn’t have to prep for it?
