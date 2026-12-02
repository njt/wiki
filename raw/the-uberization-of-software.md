---
url: https://lsrx.net/blog/the-uberization-of-software
date_fetched: 2026-12-03
---

# The Uberization of Software

In 1937, New York City passed the Haas Act to stop cutthroat Depression-era competition from choking Midtown traffic. The law froze the supply of legal street-hail taxis by issuing small metal plates, bolted to the hood of each cab, and capping the total around 13,587.1 For the next seventy-five years, New York's population grew, Wall Street expanded, tourism boomed, and the cap barely budged.

That regulatory bottleneck turned an ordinary service job into one of the most reliable working-class paths to middle-class wealth in America. Similar caps in Chicago and Boston worked the same way. If you saved enough to buy a medallion, or leased one while building toward ownership, regulated supply protected your fares, your utilization, and your resale equity. A New York City medallion that traded around $200,000 in the early 2000s climbed past $1 million and peaked near $1.3 million in 2013 and 2014.12 Chicago medallions topped out around $350,000 in 2013.1 People financed them as retirement plans, family businesses, and college funds.

Then smartphones and ride-hailing apps showed up, and something counterintuitive happened. People started taking far more for-hire rides than ever before. Demand for urban point-to-point transport exploded. Yet medallion owners were wiped out and everyday driver pay got squeezed to the bone.

Software engineering is running into the exact same economic wall.

## The Demand Paradox

Most people carry a simple mental model of markets: if demand for what you sell doubles, you should make more money. It feels obvious. It is also wrong whenever demand grows because a supply bottleneck just shattered.

Look at what happened to New York City trip volumes after UberX scaled in 2013 and 2014. According to NYC Taxi and Limousine Commission trip records tracked by Todd Schneider, yellow taxis logged roughly 165 to 173 million trips a year at their 2013–2014 peak, while app-based rideshare accounted for around 20 million.3 By 2019, yellow cabs had shrunk to roughly 60 to 70 million annual trips, while high-volume app services (overwhelmingly Uber and Lyft) had surged to 225 to 230 million.3 Combined annual trips jumped well past anything the yellow-cab monopoly had ever served. By 2024 and 2025, yellow cabs hovered near 48 million annual trips while Uber and Lyft logged roughly 250 to 280 million a year.3

Transportation analyst Bruce Schaller quantified how much of that surge was genuinely new demand. Between 2013 and 2016, app-based services added 50,000 vehicles and 600 million annual vehicle miles to New York streets, surpassing the total annual mileage driven by yellow cabs in Manhattan and pushing combined taxi and app trip growth ahead of public transit growth for the first time in twenty-four years.4 Nationally, Schaller's 2018 study found that ride-hailing platforms moved 2.61 billion passengers in 2017, up 37 percent from 1.90 billion the year before, and roughly 60 percent of riders in dense U.S. cities would otherwise have taken transit, walked, biked, or stayed home.5 Lower friction and lower prices pulled millions of new trips into the market.

You might expect a booming market like that to lift the people behind the wheel. The opposite happened.

Between 2014 and 2019, New York City medallions collapsed by more than 80 percent, trading between $100,000 and $200,000 in auctions and private sales.12 Chicago medallions fell from roughly $350,000 in 2013 to around $60,000 by 2016.1 As Brian Rosenthal documented in his 2019 *New York Times* investigation, reckless and predatory lending had already inflated medallion prices far beyond what cab revenues could support, leaving thousands of immigrant owner-drivers buried in debt the moment competition arrived.2 The damage was severe enough that New York City had to create the Medallion Relief Program, eventually forgiving $476 million in debt across 2,082 owners covering 2,422 medallions.6

Earnings followed asset values downward. In a 2018 *European Economic Review* study across U.S. metro areas, economists Thor Berger, Chinchih Chen, and Carl Benedikt Frey found that Uber's arrival cut incumbent taxi drivers' relative earnings by about 10 percent (with no significant drop in hours worked), even as the number of self-employed drivers in those cities expanded by nearly 50 percent.7

Drivers on the booming new platforms did not capture the windfall either. In July 2018, economists James Parrott and Michael Reich analyzed NYC TLC administrative records for the city and found that app-based drivers ran at a 58 percent industry-wide utilization rate, spending roughly 42 percent of their logged-in time waiting for dispatches or cruising empty to supply the idle fleet platforms needed for fast pickups.8 Across 61,000 drivers in October 2017, median net pay after expenses sat at $14.25 an hour, and 85 percent of app-based drivers earned less than the $17.22 net hourly floor equivalent to New York's $15 minimum wage plus paid time off.8 The city had to pass the country's first minimum pay standard for gig drivers just to keep earnings from sliding further.

## Why Booming Volume Destroys Scarcity Rents

The math behind that collapse is plain microeconomics, even if our instincts fight it.

A taxi medallion drew its market value from scarcity rent: the gap between the fare passengers would pay in a supply-capped city and the actual cost of operating a car. Remove the cap, and two things hit simultaneously.

First, supply becomes radically elastic. In their 2016 NBER study of Uber's labor market, Jonathan Hall and Alan Krueger showed that Uber driver-partners looked much closer demographically to the general U.S. working-age population than to career taxi drivers; most already held full-time or part-time jobs and logged onto the app for flexible supplemental income.9 Overnight, the pool of potential competitors jumped from a few tens of thousands of licensed cabbies to anyone with a clean driving record, a four-door car, and a spare Tuesday evening.

Second, dispatch software lowered the marginal cost of delivering a ride. Judd Cramer and Alan Krueger found in a separate 2016 NBER study that UberX drivers achieved roughly 30 percent higher capacity utilization by time and 50 percent higher by mileage share than traditional taxis, thanks to GPS matching, network density, and flexible peak-hour staffing.10

When entry barriers disappear and unit delivery costs drop, the supply curve shifts far to the right. Quantity transacted surges, equilibrium prices fall toward marginal cost, and scarcity rents evaporate. Commodity labor gets pushed down toward its reservation wage: whatever the marginal part-time worker will accept to clear a bit of extra cash. Meanwhile, surplus and pricing power concentrate in the dispatch layer, where the platform collects a cut on every trip while sitting above the commoditized supply.

This is the half of Jevons paradox that Silicon Valley keeps glossing over. When DeepSeek rattled AI infrastructure stocks in January 2025, Microsoft CEO Satya Nadella posted a widely quoted line: *"Jevons paradox strikes again! As AI gets more efficient and accessible, we will see its use skyrocket, turning it into a commodity we just can't get enough of."*11 William Stanley Jevons observed in 1865 that more efficient steam engines led Britain to burn more coal, not less. Nadella was right about consumption. Cheaper intelligence and cheaper code will almost certainly produce vastly more software.

What Jevons never promised is that incumbents get rich when their product becomes abundant. Total rides skyrocketed after Uber arrived. Coal tonnage skyrocketed in Victorian Britain. Volume tells you how big the pipe gets. Market structure determines who keeps the margin.

## The K-Shaped Split on the Road

Even so, ride-hailing did not flatten every driving job equally. Standard point-to-point trips turned into a low-margin commodity priced by an algorithm. At the top end of the market, something very different happened.

Private chauffeurs, corporate roadshow fleets, executive black-car operators, and diplomatic or family drivers kept their accounts and their rates. Ask an executive assistant booking ground transport for a CEO landing at Teterboro before four investor meetings why they skip the rideshare app. They are buying predictability when a missed connection ruins a quarter.

A spot-dispatch app optimizes for average wait time across anonymous contractors. A corporate travel buyer operating under zero-margin-for-error conditions buys the opposite: a named chauffeur assigned in advance, active flight tracking that absorbs a ninety-minute tarmac delay without cancelling, terminal meet-and-greet, vetted commercial insurance and corporate duty-of-care compliance, continuity with a driver the passenger already knows, and strict discretion while confidential deals are discussed in the back seat.

The clearest proof that Uber and Lyft could never commoditize that upper tier arrived over the past year. In October 2025, Lyft paid £83 million (roughly $110 million) to acquire TBR Global Chauffeuring, a specialist executive transport network spanning 120 countries and more than 3,000 cities.12 Five months later, in March 2026, Uber announced a definitive agreement to acquire Berlin-based global chauffeur network Blacklane, operating across 500-plus cities in more than 60 countries, to anchor its reservation-only Uber Elite tier.13 Twelve years after breaking the taxi medallion, both platforms still had to buy white-glove chauffeur businesses because spot algorithms could not replicate trust, reliability, and direct accountability.

Driving split into a K. Commodity point-to-point transport absorbed relentless margin and wage compression, while high-trust, relationship-driven chauffeur work held its ground.

## Software's Informal Medallion

Software engineering never needed a municipal licensing board because technical friction functioned as an informal medallion.

For thirty years, turning a business requirement into working software required fluent command of syntax, frameworks, build pipelines, database migrations, and deployment quirks. Learning that craft took years. That natural supply cap protected a wide middle tier of the industry: solid six-figure salaries for routine feature work, healthy hourly rates for agencies assembling standard web apps, massive offshore delivery pyramids billing by headcount, and dozens of SaaS companies whose real moat was having built clean forms and permissions on top of a relational database first.

AI coding agents and autonomous "software factories" are dismantling that informal cap.

In February 2026, security company StrongDM published an account of its internal Software Factory, documented by Simon Willison.14 Its engineering team operates under two explicit rules: *"Code must not be written by humans"* and *"Code must not be reviewed by humans."*14 Instead of writing implementation code by hand, engineers write specifications, behavioral scenarios, and a "Digital Twin Universe" of simulated third-party backends (Okta, Jira, Slack, Google Workspace) so agent loops can build, test, and verify changes continuously without human code inspection.14 StrongDM CTO Justin McCarthy even framed throughput around token spend: *"If you haven't spent at least $1,000 on tokens today per human engineer, your software factory has room for improvement."*14

Even outside dark factories like StrongDM's, software output is already surging on a scale that mirrors post-Uber trip counts. GitHub's 2026 Octoverse report recorded 17.9 billion pushes over twelve months, surpassing 2024 and 2025 combined.15 Merged pull requests more than tripled to 1.3 billion, roughly 3.5 million a day.15 By September 2026, AI agents were starting more than 40 percent of all pull requests on GitHub, up from 17 percent just six months earlier in March, and repositories with an agent configuration file averaged eight times as many commits as those without.15

People are building far more software: bespoke internal tools that never justified an engineering sprint, one-off data pipelines, prototypes spun up in an afternoon, automated workflows replacing manual spreadsheet work. Jevons paradox is visibly alive in code volume.

Now look at the labor market sitting underneath that boom.

According to the Indeed Hiring Lab index tracked by the Federal Reserve Bank of St. Louis (`IHLIDXUSTPSOFTDEVE`), U.S. software development job postings surged past double their February 2020 baseline during the 2022 hiring peak, fell into the 60s and 70s through much of 2024 and 2025, and still stood at 81.7 in November 2026 (roughly 18 percent below pre-pandemic levels) even while overall U.S. job postings held above 100.16

More telling than the aggregate decline is *who* got hit. In a 2025 working paper from the Stanford Digital Economy Lab (*Canaries in the Coal Mine?*, revised in August 2026 with payroll records through June 2026), Erik Brynjolfsson, Bharat Chandar, and Ruyu Chen analyzed high-frequency ADP data and found a widening gap by age.17 Employment for workers aged 22 to 25 in the most AI-exposed occupations stood 19 percent below where it would have been had it kept pace with less-exposed peers, widening from a 15 percent shortfall in July 2025 (with young software developers falling nearly 20 percent from their late-2022 peak).17 Over the same late-2022 to June 2026 period, employment for experienced workers aged 35 to 49 in the highest-exposure quintiles grew roughly 10 percent.17

Other datasets show the same fracture. SignalFire's May 2025 *State of Tech Talent Report* found that new-graduate hires fell to just 7 percent of Big Tech hiring (down more than 50 percent from 2019) and under 6 percent at startups, as engineering organizations concentrated headcount on autonomous senior individual contributors.18 In the freelance market, a *Management Science* study by Ozge Demirci, Jonas Hannane, and Xinrong Zhu found that job postings for automation-prone online work (writing and coding) dropped 21 percent within eight months of ChatGPT's launch, while the postings that survived shifted toward greater complexity and higher pay.19

Code volume is at an all-time high. Entry-level and commodity implementation demand is shrinking. Experienced, high-judgment builders are holding ground. That is a textbook K-shaped split.

## Mapping the Two Shocks

Put the two markets side by side, and the structural parallel stops looking like a loose metaphor.

| Dimension | Urban Rides (2013–2026) | Software Engineering (2023–2026) | 
|---|---|---|
| Scarcity barrier | Municipal medallions capping fleet size | Technical fluency capping who can ship working code | 
| Volume effect | Total for-hire trips surge well past taxi-only peak | Pushes, merged PRs, and bespoke software explode | 
| Dispatch / platform layer | Uber and Lyft capturing routing, payments, and take rate | Frontier model labs, inference compute, and agent harnesses | 
| Bottom arm of the K | Street-hail cabs and commodity spot rides; compressed pay and collapsed medallion equity | Ticket execution, boilerplate CRUD, thin hourly dev shops, generic SaaS wrappers | 
| Top arm of the K | Private chauffeurs and corporate black-car fleets built on reliability, compliance, and trust | Systems architects, domain-deep engineers, and product owners accountable for outcomes | 

Value in software is migrating toward the same two poles that won in ground transport.

The first pole is the platform and compute layer: frontier model providers, cloud GPU fleets, and the orchestration harnesses that sit in the middle of every agentic loop. When an engineering team burns $1,000 a day in tokens per builder to run autonomous build-and-verify pipelines, token spend acts a lot like Uber's take rate: a recurring tax collected on surging volume regardless of which downstream shop wins or loses a contract.

The second pole is the top arm of the K. The engineers, architects, and product teams who thrive in an era of abundant code are the private chauffeurs of software. Nobody pays them to type syntax or wire up another authentication flow. Clients and employers pay them for the parts an agent swarm cannot hold liability for:

- **Problem selection and architecture.**Deciding what should be built, which invariants actually matter, and where a system will break under ten times the load or messy real-world data.
- **Verification and harnesses.**Designing the evaluation suites, security boundaries, and simulated environments (like StrongDM's digital twins) that prove generated code actually works before it touches production.
- **Domain and regulatory reality.**Navigating healthcare compliance, financial settlement rules, physical-world hardware constraints, or enterprise procurement where a subtle mistake costs millions rather than a minor UI glitch.
- **Accountability and continuity.**Being the named human or team who owns the outcome at 2 a.m. when an edge case fires, understands the client's business over years, and earns trust that cannot be outsourced to an anonymous prompt.

Meanwhile, the bottom arm of the K faces the exact squeeze that broke commodity driving. If your agency sells time-and-materials hours for straightforward CRUD apps, your client now knows an agent can scaffold eighty percent of it in an afternoon. If your SaaS product charges per seat for a thin workflow wrapper around a database, customers start asking whether to build a tailored internal replacement over a weekend. And if your career strategy is taking well-scoped tickets and translating specs into boilerplate code, you are competing directly against a supply curve that just shifted outward by an order of magnitude.

## Where This Leaves Builders

Software engineering as a profession is going nowhere. People still take hundreds of millions of rides a year in New York City, and far more people drive for hire today than did in 2012. Software is heading down the same road: more code shipped, more manual work automated, more industries running on custom software than at any point in history.

What disappears is the quiet subsidy that syntax scarcity used to pay across the entire middle of the market.

That shift creates a real long-term headache that the industry has barely started to solve: the apprenticeship gap. Private chauffeurs rarely start at the top; they learn city judgment, etiquette, and client handling somewhere first. Senior systems architects did not spring out of computer science lectures fully formed. They developed taste and scar tissue by writing boilerplate, breaking staging databases, and debugging ugly production issues as juniors. Companies cutting new-grad intake to 7 percent of hires are boosting short-term productivity while starving their future senior bench. For early-career engineers entering the market right now, the path upward has narrowed sharply: getting paid to learn syntax on the job is disappearing, which means climbing into systems thinking, product judgment, debugging, and ownership has to start on day one.

For founders, engineering leaders, and technical studios, the strategic lesson is blunt. Cheaper code generation is extraordinary leverage if you already sit on the upper arm of the K, owning hard domain problems, architecture, reliability, and direct partner trust. It lets a sharp five-person team build and operate systems that used to require fifty people.

Just do not confuse booming software demand with safety for commodity work. New Yorkers took far more for-hire rides after 2013 than yellow cabs had ever carried, and medallion holders still lost everything. Anyone whose career or business model still relies on the old scarcity of getting code written at all is holding a medallion in 2014.

## Footnotes

- 
Sutirtha Bagchi, A Tale of Two Cities: An Examination of Medallion Prices in New York and Chicago, *Review of Industrial Organization*, Vol. 53 (2018), pp. 295–319 — examines NYC's Haas Act cap (~13,587 medallions) and documents NYC's ~50% initial drop through 2016 alongside Chicago's ~80% collapse from its ~$350,000 peak to ~$60,000. ↩ ↩2↩3↩4↩5
- 
Brian M. Rosenthal, "They Were Conned": How Reckless Loans Devastated a Generation of Taxi Drivers, *The New York Times*(May 19, 2019) — Pulitzer Prize–winning investigation into how inflated loans and NYC's >80% medallion collapse from ~$1.3 million to $100,000–$200,000 trapped thousands of drivers. ↩ ↩2↩3
- 
Todd W. Schneider, NYC Taxi & Ridehailing Usage Dashboard, aggregating official NYC Taxi and Limousine Commission Trip Record Data. ↩ ↩ 2↩3
- 
Bruce Schaller, Unsustainable? The Growth of App-Based Ride Services and Traffic, Travel and the Future of New York City, Schaller Consulting (February 2017) — reports 50,000 added vehicles and 600 million added annual vehicle miles in NYC between 2013 and 2016. ↩ 
- 
Bruce Schaller, The New Automobility: Lyft, Uber and the Future of American Cities, Schaller Consulting (July 2018) — reports 2.61 billion U.S. TNC passengers in 2017 (+37% YoY) and ~60% diversion from transit, walking, biking, or induced trips in large dense cities. ↩ 
- 
New York City Taxi and Limousine Commission, Taxi Medallion Owner Relief Program — details $476 million in debt forgiveness across 2,082 owners and 2,422 medallions under MRP and MRP+. ↩ 
- 
Thor Berger, Chinchih Chen, and Carl Benedikt Frey, Drivers of disruption? Estimating the Uber effect, *European Economic Review*, Vol. 110 (2018), pp. 197–210 — estimates an ~10% relative earnings decline for incumbent taxi drivers alongside an ~50% expansion in self-employed drivers. ↩
- 
James A. Parrott and Michael Reich, An Earnings Standard for New York City's App-based Drivers: Economic Analysis and Policy Assessment, Center for New York City Affairs at The New School and UC Berkeley IRLE (July 2018) — finds 58% industry-wide utilization, $14.25 median after-expense hourly earnings (October 2017), and 85% of NYC app drivers earning below the $17.22/hr net standard. ↩ ↩ 2
- 
Jonathan V. Hall and Alan B. Krueger, An Analysis of the Labor Market for Uber's Driver-Partners in the United States, NBER Working Paper No. 22843 (2016; published in *ILR Review*, 2018). ↩
- 
Judd Cramer and Alan B. Krueger, Disruptive Change in the Taxi Business: The Case of Uber, NBER Working Paper No. 22083 (2016; published in *American Economic Review*). ↩
- 
Satya Nadella, post on X citing Jevons paradox (January 27, 2025); see also Fortune coverage. ↩ 
- 
*Business Travel News*, Lyft Acquires TBR Global Chauffeuring (October 2025), and Clearwater Corporate Finance, TBR Global Chauffeuring acquired by Lyft — £83 million (~$110 million) acquisition covering 120 countries and 3,000+ cities. ↩
- 
Uber Investor Relations, Uber to Acquire Global Chauffeur Service Leader Blacklane (March 30, 2026); see also the Business Wire release and *Business Travel News*coverage. ↩
- 
StrongDM AI, Software Factories And The Agentic Moment (February 6, 2026), and Simon Willison, How StrongDM's AI team build serious software without even looking at the code (February 7, 2026). ↩ ↩ 2↩3↩4
- 
GitHub, Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents (2026) — reports 17.9 billion pushes, 1.3 billion merged PRs, and AI agents initiating >40% of PRs in September 2026. ↩ ↩ 2↩3
- 
Indeed Hiring Lab via Federal Reserve Bank of St. Louis (FRED), Software Development Job Postings on Indeed in the United States ( `IHLIDXUSTPSOFTDEVE`) — seasonally adjusted daily index (Feb 1, 2020 = 100), reading 81.71 as of November 13, 2026. ↩
- 
Erik Brynjolfsson, Bharat Chandar, and Ruyu Chen, Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence, Stanford Digital Economy Lab (August 2025; revised August 12, 2026) — ADP payroll analysis through June 2026 documenting a 19% relative employment shortfall for workers aged 22–25 in AI-exposed occupations alongside ~10% growth for ages 35–49 in the highest-exposure quintiles. ↩ ↩ 2↩3
- 
SignalFire, The SignalFire State of Tech Talent Report - 2025 (May 20, 2025) — reports new-grad hires falling to 7% of Big Tech hiring (>50% down from 2019) and under 6% at startups. ↩ 
- 
Ozge Demirci, Jonas Hannane, and Xinrong Zhu, Who Is AI Replacing? The Impact of Generative AI on Online Freelancing Platforms, *Management Science*(2025); open working paper via CESifo Working Paper No. 11276. ↩
