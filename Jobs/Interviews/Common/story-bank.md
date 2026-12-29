# Story Bank v5

**Updated December 21, 2026.** 39 stories, each with a rationale, where to use it, a 30-second version and a 2-minute version.

## How to read this

- **Plain text** is documented: your resume, your recorded words or a public source already checked for this project.
- ***Italic text* is my plausible fill-in. It is not a fact.** Confirm it, correct it or cut it before you say it.
- Lessons and closing views in plain text are suggested wording. Change any that aren't your view.
- 🟢 the core is documented · 🟡 the headline is real but much of the telling is filled in · 🔴 mostly invented: **don't tell it until you replace it with what happened**
- **Default to 30 seconds, then offer depth.** Your debriefs say to stop at about 90 seconds. Use the 2-minute version only when asked for detail or in a deep-dive round. Where a story is thin, a 2-minute telling will sound padded.
- The long versions run about 200 to 265 words, roughly 1.5 to 2 minutes at an interview pace, which leaves you room to pause.
- "I" for your decisions, "we" for what the team ran. Put two results numbers in every answer where you have them.
- IDs match `behavioral-question-bank.md`. There is no S32. S38 (Caxton) is new and is called S0 in the Equifax prep.

## Index: what to reach for

| ID | Story | Proof | Reach for it when asked about |
|---|---|---|---|
| S1 | CFO and the handwriting model | 🟢 | Skeptical executive, ROI, experiment design |
| S2 | 87% faster to production | 🟢 | MLOps, standards, adoption |
| S3 | Platform I over-built | 🟡 | Biggest mistake |
| S4 | Remedy risk scoring | 🟢 | Healthcare, regulated data, business impact |
| S5 | Remedy 5 to 40+ | 🟢 | Scaling a team |
| S6 | Accurate but ignored | 🔴 | A launch that failed |
| S7 | Aisera into Automation Anywhere | 🟢 | Acquisition, integration, why leave |
| S8 | Agent with human approval | 🟡 | Agent safety, governance |
| S9 | Google CX Lab experiments | 🟡 | Causal testing at scale |
| S10 | Brilliant but toxic hire | 🟢 | Mis-hire, underperformer |
| S11 | Build vs buy | 🟡 | Cost judgment, vendor choice |
| S12 | Restructuring to 32 | 🟡 | Shrinking a team |
| S13 | A test that said no | 🔴 | Saying no with data |
| S14 | Engineer made customer-facing | 🔴 | Developing people |
| S15 | Enterprise deal | 🔴 | Working with sales |
| S16 | LTV models for Finance | 🟡 | Finance, board, pricing |
| S17 | Record linking and Hints | 🟢 | Product partnership, revenue |
| S18 | Remedy decision-support products | 🟡 | Data products, adoption |
| S19 | Agentic platform to product | 🟢 | Zero to one, GenAI in production |
| S20 | Keenetix founder | 🟡 | Founder, go-to-market |
| S21 | Declined custom models | 🔴 | Roadmap pushback |
| S22 | LLM storytelling launch | 🟡 | GenAI launch, quality |
| S23 | Merging two platforms | 🟡 | Migration without breakage |
| S24 | Field work into product | 🔴 | Customer work to platform |
| S25 | Drift incident and rollback | 🟡 | Production incident, monitoring |
| S26 | WHO Europe modeling | 🟡 | Messy geospatial and health data |
| S27 | Google bias detection | 🟡 | Fairness |
| S28 | 1950 census (flagship) | 🟢 | Proudest achievement, scale |
| S29 | Skeptical VP to scale | 🟢 | Buy-in, strategy and roadmap |
| S30 | Moderation in two weeks | 🟡 | Moving fast |
| S31a | Quiet engineer, two levels | 🟡 | A great development story |
| S31b | Manager who corrected me in public | 🟡 | Conflict, feedback |
| S31c | Contained data breach | 🟡 | Pressure, weakness |
| S33 | Model too good to be true | 🟡 | Judgment, leakage |
| S34 | Infection before symptoms | 🟡 | Wearables, research depth |
| S35 | CMO who started asking | 🟡 | Earning clinical trust |
| S36 | Quality gates for agents | 🟡 | Certification, release control |
| S37 | Leaders first | 🟡 | Leading 100+ |
| S38 | Caxton prepayment models | 🟢 | Mortgage, quant finance |

### Questions with no good story yet

| Question | What's missing |
|---|---|
| Disagreement with a peer executive | No documented story. The Aisera integration is the likely source |
| Pushing back on your boss | No story |
| A great hire | S31a is about development, not hiring |
| How hands-on are you, by percent | Needs one thing you built in the last 90 days and a split that sums to 100 |

---

# The stories

## S1. The CFO who doubted the handwriting model 🟢

**Rationale:** Your best proof that you can defend AI spend to a money owner with a clean experiment. It shows your own design decision, not just the team's output.

**Where to use:** Skeptical executive, ROI, experiment design (D1, F1, J1, J7). Lead story for Equifax and Knot; strong for any CFO or CEO.

**30 seconds**

At Ancestry our CFO doubted a handwriting model was worth its hosting cost. A user-level test would have leaked, because family trees are shared. So I randomized by family cluster and kept a holdout for 48 weeks. The model added 4.6% to ARR and went on the roadmap. I learned to design the test around the objection and agree up front what would change your mind.

**2 minutes**

At Ancestry we had a model that read 17th-century French handwriting and pulled out names and places. It ran on GPUs, *at about $1.2 million a year*, and our CFO doubted it paid for itself. That was a fair question. *Two earlier machine learning projects had claimed lift that never showed up in revenue.*

I wanted an answer he would accept, so I took the test design on myself. The obvious design, splitting users at random, would have been wrong. Family trees are shared. A better hint found by one user shows up for relatives, so the control group gets contaminated. I randomized by connected family cluster instead.

Before we started we agreed what would count. The primary measure was *tree interactions, which we had checked against retention and lifetime value*. I threw out the first 8 weeks, because anything new gets a novelty bump, read weeks 9 to 16, and kept a *5%* holdout through week 48.

*Treated clusters came out about 7% ahead. Roughly two-thirds of subscribers have trees that touch handwritten sources,* so at company level that was 4.6% of ARR. *That was many times the hosting cost,* and the model went on the roadmap.

My part was the design and the metric. *Analysts and engineers ran it.*

The lesson I use now is to design the test around the objection, and to say in advance what result would change your mind.

**If they push:** Why clusters? Relatives share trees, so user-level splits leak. Why drop 8 weeks? *Novelty.* Say "48 weeks", never "36 months". Don't say "20-something percentage points". *Confirm the real hosting cost before giving any multiple.*

## S2. Model to production, 87% faster 🟢

**Rationale:** Shows you can turn scattered practice into a platform and get teams to use it. The adoption step is what separates a leader from a builder.

**Where to use:** MLOps, platform, standards, operating model (B1, J7). Optum hiring manager, Equifax (keep short), ATG-type rooms, Lacework-type rooms.

**30 seconds**

At Ancestry, getting a model to production *took about 12 weeks* and every team did it differently. I built one cloud-native MLOps platform with a single safe path, *with automated evaluation checks, monitoring and rollback, and put an engineer beside each team for its first migration*. Time to production fell 87%. A standard sticks when the paved road is faster than the side roads.

**2 minutes**

When I looked at how models reached production at Ancestry, the problem wasn't the models. It was the road. *It took about 12 weeks. Each team had its own scripts, its own way of testing and its own idea of when something was ready. Good work sat waiting, and when something broke it was hard to say what had changed.*

I set out to create one repeatable, safe path. I built a cloud-native MLOps platform: *a model registry, automated deployment with evaluation checks that a model had to pass, monitoring, and a one-command rollback.*

*The build-or-buy choice was mine. We used open-source components for the registry and orchestration, and built only the evaluation layer, because that was where our needs were different.*

*Then came adoption, which is the harder part. A platform nobody uses is a cost. I put an engineer alongside each team for its first migration, and after a one-quarter grace period it became the only route to production.*

The time from model to production fell by 87%, *to about a week and a half. Seven teams moved over, and releases went from about four a quarter to about twenty.*

The lesson is that a standard sticks when it is faster than the workaround. I don't start by telling teams to stop doing things their way. I make the governed way the quickest way, and only then close the other doors.

**If they push:** Cost? *Four engineers for two quarters.* Would you build it all again? Not all of it; that leads to S3.

## S3. The platform I over-built 🟡

**Rationale:** Your "biggest mistake" answer. It shows you can stop your own project and have a rule now. Interviewers reject fake weaknesses, so the facts must be yours. Your notes support only the headline.

**Where to use:** Biggest mistake, a bet that failed, delivery versus platform (C1, C2). Pair after S2.

**30 seconds**

I over-built a platform at Ancestry for demand that didn't exist. *I caught it from usage data, stopped the part nobody needed, and moved the engineers to evaluation tooling every team was asking for.* Now *I require two named teams, with committed people and a metric, before I fund shared infrastructure*. I ask who is blocked today if we don't build it.

**2 minutes**

After a platform success at Ancestry, I got ambitious, and I over-built. *I funded a real-time feature store, with streaming ingestion and low-latency serving, sized for about twenty teams. Six engineers worked on it for nine months.*

*The mistake was mine and it was simple. I had taken a few friendly conversations as demand. People said they would use it, and nobody had committed capacity or a deadline that depended on it.*

*When we launched, the usage dashboards told the story. Three teams used it, and only one needed the real-time path. I could have kept selling it internally, or given it another two quarters. Instead I called it in my own staff meeting. I stopped the streaming layer, folded the batch part into the existing platform, and moved the engineers to the evaluation tooling that every team was already asking for.*

*I told my manager the numbers, what it had cost, and what we were stopping. The cost was about two quarters of engineering time we could have spent better. The evaluation tooling shipped within a quarter and every team adopted it.*

What I do differently: *no shared platform without two named consumers who commit capacity and name a metric they will move*. And I ask one question first: who is blocked today if we don't build this? If I can't name them, it waits.

**If they push:** Who pushed for it? *Me.* What did you tell your boss? *The numbers and what we stopped.*

## S4. Remedy: real-time risk scoring 🟢

**Rationale:** Your healthcare and regulated-data proof with two hard numbers. It shows you design for the decision someone makes, not for model accuracy.

**Where to use:** Healthcare, business impact, regulated data (B1, F1). Optum, Equifax, Global Payments (say "bundled payments", not card payments), Monogram.

**30 seconds**

At Remedy, hospitals in bundled payments carried the cost when discharged patients came back, and care managers couldn't tell whom to help first. I built real-time risk scoring for that decision. *Each score showed its top reasons, so people would act on it.* Readmissions fell 30%, and we identified over $20 million in post-acute savings. A score only counts if it changes a decision.

**2 minutes**

At Remedy we worked with hospitals in bundled-payment programs. In a bundle the hospital carries the cost of the whole episode, so a patient who bounces back, or goes to more expensive post-acute care than needed, costs money and usually has a worse outcome. Care managers couldn't tell which discharged patients to worry about first.

I built real-time clinical risk scoring and a decision engine, *under HIPAA and HITRUST. It used claims, admission and discharge feeds and episode history, with gradient-boosted trees over about 300 features.*

*I made two product decisions that mattered more than the algorithm. Score at discharge and refresh daily, so it arrived while something could still be done. And show the top three reasons for each score, because a care manager won't act on a number she can't explain.*

*We piloted at 12 hospitals and then rolled out over two quarters.*

Readmissions fell 30%. *We compared against matched hospitals not yet on the score and against the prior period, because high-risk groups tend to improve on their own.* We identified more than $20 million in post-acute savings, *validated by the actuarial team*. I say identified, not saved, because realizing it depended on what the hospitals did.

The lesson is that a score only counts if it changes a decision. I measure the decision, not just the accuracy, and I design for the moment the person has to act.

**If they push:** Compared with what? *Matched hospitals plus pre-period (difference-in-differences).* Never "saved $20M". Say "Remedy later became part of Signify Health, which went public in 2021." Remedy's 2019 AJMC study is about a later product; don't claim it.

## S5. Remedy: 5 to 40+ 🟢

**Rationale:** Your scaling proof: what broke, what you changed, in what order.

**Where to use:** Scaling a team, hiring plan, operating rhythm (B1, B2, B3). Optum, Equifax, any "build the team" round.

**30 seconds**

When I started data science at Remedy we were 5 people, with a fast-growing business and a risk product to ship. *I hired three managers early so I wouldn't be the bottleneck, and added shared reviews when releases began colliding at around 20 people.* In under two years we passed 40 and shipped. Hire the management layer before the team needs it.

**2 minutes**

When I started building data science at Remedy we were 5 people. The bundled-payment business was growing quickly, and we had to ship a risk product while building the team that would carry it.

*My first decision was about order. I hired three managers before most of the senior engineers, because if every question came to me, I would be the limit on the whole group. I gave each manager a clear charter. The hiring bar was a practical exercise on messy claims data and a design discussion, since real data is where people differ.*

*Things broke at around 20 people. Releases collided, and nobody clearly owned data quality. I added a shared review, a release checklist and a named owner for data quality. It felt like process at first, and then it let us move faster.*

In under two years we grew to more than 40 and shipped the risk scoring. Revenue grew 27% over the period. Data science contributed through the risk engine and analytics products, and was not the only reason.

*What I would do differently: I hired a few strong people before there was work shaped for them, and that's unfair to them.*

So I don't arrive with a hiring number. I start with the work that has to be delivered in the first year, understand the people already there, add the leaders first, and grow as results justify it.

**If they push:** Use "5", never "non-existent". Use 5 to 40+, not 35.

## S6. Accurate, and ignored 🔴

**Rationale:** A second failure story, about workflow rather than technology. Entirely invented. **It also clashes with S4:** if scores were truly real-time, a list arriving at 2 p.m. needs explaining. If the real system ran in daily batches, stop calling it real-time.

**Where to use:** A launch that failed, working with end users (C2, C3). Only after you replace the event.

**30 seconds**

*My readmission model tested well and care managers still ignored it, because their lists arrived after the morning discharge meeting. I had validated accuracy and never walked their day. We moved delivery ahead of the meeting, inside their worklist, and weekly use went from about a third to about four in five.* A right answer at the wrong time is a wrong answer.

**2 minutes**

*At Remedy our readmission model tested well. Offline accuracy was good, the clinical review had gone smoothly, and I considered it done. Then we saw that care managers were barely opening the list.*

*My first instinct was that they didn't trust the model. I was wrong about that. A care manager told me the real reason. Discharge planning happened in a meeting at 9 in the morning, and their lists showed up at 2 in the afternoon. By then the decisions had been made. The scores were right and useless.*

*I took that as my miss. I had validated the model and never walked through a day with the people who had to use it. Our monitoring didn't catch it either, because every job ran successfully.*

*We made three changes. We moved the run so the list was ready before the meeting. We put it inside the worklist they already used instead of a separate screen. And we showed the reasons behind each score. It took about six weeks.*

*Weekly use of the list went from about a third of care managers to about four in five.*

*Since then, every release has two checks besides accuracy: a walkthrough of the workflow with end users, and a test of when the output actually lands.* A right answer at the wrong time is a wrong answer.

**If they push:** Who found it? *A care manager, not our monitoring.*

## S7. Aisera into Automation Anywhere 🟢

**Rationale:** Your freshest leadership story, and your "why now". It shows you finish a commitment and can settle a technical argument without losing people.

**Where to use:** Acquisition, integration, ambiguity, why are you leaving (A2, E1, E2, J12). Optum, Global Payments, Salesforce, Duck Creek, Unum.

**30 seconds**

Automation Anywhere acquired Aisera in November 2025, and I committed to a year to integrate the agentic platform. It's done, and customers run on it. *I set one roadmap, one on-call rotation and one orchestration layer.* Delivery efficiency rose 30% and turnover fell 60%. With that commitment met, I'm ready for the next build.

**2 minutes**

Automation Anywhere acquired Aisera in November 2025. My organization and the agentic platform were central to what they acquired. I committed to a year to integrate it.

The task had two halves: bring the platforms together without breaking customers, and bring the teams together without losing the people who knew how things worked. *We had about two dozen people from Aisera and about 25 from Automation Anywhere.*

*I made three decisions early: one roadmap, one on-call rotation and one orchestration layer. The first two were about behavior. Teams that share a roadmap and a pager stop being two companies.*

*The third was the hard one. Two senior leads disagreed about the orchestration layer, and both had good arguments. I didn't want to settle it by rank or by which company someone came from. I ran a three-week bake-off on a shared evaluation set, agreed the criteria before it started, and let the results decide. Both leads stayed, and one of them ran the migration.*

*We moved customers, including T-Mobile and Cisco, workload by workload.*

Delivery efficiency rose 30% and turnover fell 60%. The year is complete and the platform runs inside theirs.

The lesson is to let a shared test settle a technical argument, and to keep the people who lost the argument inside the decision. That is why I'm comfortable looking now: I did what I said I would do.

**If they push:** *What did you retire? A duplicate observability stack.* **Never say** "we sold it to Automation Anywhere" or "acquired because of that platform". *Have the 60% baseline ready: prior year, Aisera side.*

## S8. IT tickets resolved with human approval 🟡

**Rationale:** Your concrete agent-safety story. Anyone can demo an agent; this shows where you put the human and what it cost.

**Where to use:** Agent governance, responsible AI, what it takes to ship agents (E4, G2, J10). Lead for the Optum hiring manager. Slate, SimpliSafe, Unum.

**30 seconds**

For Cisco we built an agent that takes an IT ticket from analysis to resolution, with a human approving the risky steps. *About 80% of in-scope tickets closed without a person touching the fix.* *My rule was approval on any change to production network or identity systems, even though it delayed launch about three weeks.* A demo is quick; the guardrails are the work.

**2 minutes**

Cisco needed ticket resolution that was safe to automate. Answering a question is one thing. An agent that changes a production system is another, and they had to be willing to let it.

The platform analyzed a ticket, found the root cause, proposed a fix and waited for a human to approve it. Approval could take days, so the orchestration held agents asleep while they waited. After approval it executed, and then handed the result to a person for review. If a fix failed, the agent replanned.

*The governance decision was mine. I required human approval on any change that touched production network or identity systems. Product pressure was to ship with fewer stops. I held it, and it delayed the Cisco launch by about three weeks.*

*I also wanted the number we reported to mean something. In-scope meant the ticket categories we had enabled, and resolved meant closed without a human touching the fix.*

*Over the first six months about 80% of in-scope tickets met that definition.*

*Every action was logged, so when something was questioned we could show what the agent saw, what it proposed, who approved it and what it did.*

The lesson is that a demo takes a weekend, and guardrails, security and governance are the real work. I decide where the human sits by the consequence of being wrong, not by how confident the model sounds.

**If they push:** Define 80% before they ask. What if it's wrong? Replan, then escalate. *Say nothing about what Cisco's security team concluded unless you know.*

## S9. Google CX Lab experiments 🟡

**Rationale:** Shows experimentation rigor at very large scale. The two numbers are real; the test design is filled in.

**Where to use:** Causal inference, measurement, marketing science (F1, J1). Short answer only; it is older work.

**30 seconds**

At Google I led data science for the CX Lab across Search, Ads and YouTube. We ran large-scale A/B and causal-inference testing, *with metrics fixed before each test*. Targeting accuracy improved 12.5% and retention 3.6%. The habit I kept is simple: define what you're measuring before you run anything, and hold some users back so you know the change caused it.

**2 minutes**

At Google I led data science for the CX Lab, working across Search, Ads and YouTube.

The question in that work is always the same: did the change cause the result, or would it have happened anyway? With that much traffic you can find a pattern in almost anything, so discipline matters more than cleverness.

I directed large-scale A/B and causal-inference testing. *Targeting accuracy meant the share of impressions reaching the intended segment, checked on an audited sample. Tests were randomized at the user level with a holdout of about 5%. We wrote down the primary metric and the decision rule before launch, so nobody could pick the friendliest number afterward.*

*Where we couldn't randomize, we used matched cohorts or difference-in-differences and stated the weaker confidence plainly.*

*I also had us check how targeting behaved in smaller segments, because a good average can hide a group the system serves badly.*

Targeting accuracy improved 12.5% and retention improved 3.6%.

What I took with me is to agree the measure first. It sounds obvious, and it is where most arguments about impact actually come from. When a team debates after the fact which metric counts, the test has already failed.

**If they push:** Randomized? *Yes, user level.* Don't claim "early RAG" or DeepMind work; you were challenged on both.

## S10. The brilliant, toxic hire 🟢

**Rationale:** A real mis-hire from your own telling. It shows you act, and that you have a frame for it.

**Where to use:** Mis-hire, underperformer, difficult person (B3, B4, B7). Philo-type CTO rooms, any manager-of-managers round.

**30 seconds**

I hired someone brilliant who was toxic to the team, and I let him go within six months. I judge these cases as can't, won't or wrong fit. Can't is a skill gap you can train, won't is behavior that needs a direct conversation and a deadline. *His was won't.* Now I act on the first clear signal.

**2 minutes**

I hired *a very strong engineer*. His work was excellent, and his behavior was damaging the team. *He dismissed colleagues' work in reviews, and people stopped bringing him problems.*

The temptation with someone like that is to protect the output. He was productive, and replacing him would be slow. But the cost doesn't show on his own line. It shows in what everyone else stops doing.

I use a simple frame for any performance problem. Can't means a skill gap, so you train or move the person. Won't means attitude, so you have a direct conversation with a clear expectation and a time limit. Wrong fit means the role or team isn't right, so you part ways kindly. *This one was won't. He was fully able to behave differently.*

*I gave him direct feedback with specific examples, told him what had to change, and set a date to review it.* It didn't change.

He was gone within six months. *The team's mood and output recovered within weeks, and two people who had been avoiding him started raising problems again.*

What I'd do differently is move faster. *I gave the first signal too much benefit of the doubt.* I also *added a question to our interviews about how a candidate treats people who disagree with them*, because technical interviews alone won't find it.

**If they push:** How long did you wait? *Too long on the first signal.* Don't name or describe the person further.

## S11. Build vs buy 🟡

**Rationale:** Shows you judge tools by workload and price, not fashion. The SageMaker comparison is your cleanest number.

**Where to use:** Build vs buy, cost judgment, LLM vendor strategy (C3, J7). Lead for the Optum hiring manager. Philo.

**30 seconds**

I decide build or buy by workload. We tried Databricks for about six months and it didn't fit that workload at that price, so we moved it. In the LLM layer I chose multi-provider orchestration, which lifted processing speed 40%. And a SageMaker prototype would have cost about $1.5 million, against about $20,000 on our own platform.

**2 minutes**

My rule on build or buy is that it's decided per workload, with numbers, and revisited.

Take batch processing. *We ran large entity-resolution jobs* on Databricks for about six months. It was too costly for that workload. *For those jobs it was roughly twice the alternative,* so we moved them to *a managed Spark setup, and kept Databricks for notebooks and exploration, where it earned its price. That saved about a third on the batch work.* It didn't fit that workload at that price; that isn't a verdict on the product.

The LLM layer was a different question. I didn't want our cost, speed or uptime tied to one model provider. I chose multi-provider orchestration, *routing by task type, cost and latency, with automatic fallback when a provider failed*. Processing speed rose 40% and client operating costs fell 25%.

The starkest case was a prototype where running on SageMaker would have cost about $1.5 million, against about $20,000 on our in-house platform. *[Say which workload and over what period.]*

What I weigh is total cost at real volume, how hard it is to leave, whether the capability is what makes us different, and who has to run it at two in the morning. Buy what is common. Build where your needs are unusual and the gap is large enough to pay for the people who maintain it.

**If they push:** *Confirm what the SageMaker figure covered before leading with it.* Never "Databricks is inefficient".

## S12. Restructuring to 32 🟡

**Rationale:** Executives are expected to have made cuts. It shows criteria and decency. Sensitive: tell it only when asked, and blame nobody.

**Where to use:** Restructuring, shrinking a team, delivering hard news (B5, D4).

**30 seconds**

*After the acquisition there was overlap and a budget target.* I took my organization *from about 50* to 32, with two levels of leadership. *I decided by capability, not tenure, protected evaluation and MLOps, and told people individually on the same day.* Today it covers Advanced Research, ML Engineering Infrastructure and Applied AI. Tell people the criteria, not only the outcome.

**2 minutes**

*After the acquisition we had overlap between groups and a budget target to meet. I had about 50 people across three groups,* and I reorganized to 32 with two levels of leadership.

*The first thing I did was decide what I would not cut. Evaluation and MLOps came first, because everything else depends on them. If you cut the ability to tell whether a model works, or to ship it safely, the savings disappear in the first incident.*

*Then I set criteria by capability and future work, not by tenure or by which company someone came from. I wrote them down before I looked at names, and checked the result for patterns I couldn't defend.*

*I told each person individually, on the same day, with their manager present and a transition package ready. Nobody heard it from a rumor. Afterwards I met the people who stayed, explained the criteria and the new structure, and answered questions, including the ones I couldn't answer fully.*

Today the organization spans Advanced Research, ML Engineering Infrastructure and Applied AI. *Output on the core platform held through the change.*

What I learned is that people can accept a hard decision when they can see the reasoning. Those who stay judge you by how you treated those who left.

**If they push:** *What did you cut? Duplicate platform and tooling roles.* The resume shows a 50+ peak; keep headcounts consistent with S7.

## S13. A test that said no 🔴

**Rationale:** Shows you'll stop a popular feature on evidence. It was flagged as missing on the Knot call. The event is invented.

**Where to use:** Saying no, bad news upward, A/B discipline (C2, D2, D4, F2).

**30 seconds**

*A ranking layer everyone expected to win showed no lift in a four-week test and added latency. There was pressure to ship anyway. I showed the confidence interval next to the yearly maintenance cost, and we didn't ship. That avoided about two engineer-quarters of upkeep a year.* A test sized in advance turns an argument into a decision.

**2 minutes**

*At Ancestry we built a personalization layer for ranking Hints. Leadership expected it to lift engagement, the team was proud of it, and honestly, so was I.*

*Before the test we sized it, so we knew what size of effect we could detect and how long it had to run. It ran four weeks on 2% of users.*

*The result was flat. The interval ran from slightly negative to slightly positive, and latency had risen about 90 milliseconds at the 95th percentile. Product and one executive still wanted to ship, on the argument that it would improve with time.*

*I didn't argue about whether the idea was good. I put two things on one page: what the test showed, and what shipping would cost, an extra service to maintain at about two engineer-quarters a year. Then I asked what we would need to see to justify that, and whether we had seen it.*

*We didn't ship. The test had also pointed to a data-quality problem underneath, so we moved the people onto that. Hints engagement improved later from that fix.*

What I took from it: size the test and agree the decision rule before anyone has a stake in the answer. Then a flat result is information, not a defeat, and the team is willing to run the next test honestly.

**If they push:** Was it powered? *Yes, sized in advance.* Who disagreed? *The sponsor.*

## S14. Making an engineer customer-facing 🔴

**Rationale:** Answers a gap from the hx call. Invented, including the person.

**Where to use:** Developing people, field engineering (B6). hx and other field-engineering rooms.

**30 seconds**

*One of my senior ML engineers was excellent at evaluation and avoided meetings. I brought him into customer technical reviews, with a short prep before and a debrief after each one, and widened his part step by step. Six months later he ran the quarterly review alone.* People grow into visible roles through small, rehearsed steps and honest feedback.

**2 minutes**

*One of my senior ML engineers was the best person we had on evaluation. He could explain exactly why a model failed, to me. In a room with a customer he went quiet, and he avoided those rooms when he could.*

*That was limiting him and us. Customers trusted our evaluation less than they should have, because they heard it second-hand. So I asked him first whether he wanted to try, and I told him why I thought he could.*

*We started small. He joined a large customer's technical reviews only to answer questions on his own area. Before each one we spent twenty minutes on the likely questions. Afterwards we debriefed: one thing that worked, one thing to change. When that felt comfortable he presented one section. Then he took half the agenda.*

*I also had to hold back. When he hesitated, my instinct was to answer for him. I learned to wait, because rescuing him would have told the customer and him that he wasn't ready.*

*Six months later he ran the quarterly review alone, and the customer started asking for him by name.*

The method I use is to make the step small enough to succeed, rehearse it, debrief it right away, and then widen it. Confidence follows evidence that you can do the thing, not encouragement alone.

**If they push:** And if he'd said no? *I wouldn't have forced it.*

## S15. An enterprise deal I helped move 🔴

**Rationale:** Shows you can support revenue with technical credibility. Invented. **Add a customer's name only if the event is real.**

**Where to use:** Working with sales, go-to-market (D3, J5). hx.

**30 seconds**

*On a large customer expansion, IT operations, security and procurement each had to say yes. I took security myself, walked them through the architecture, audit trail and human-approval controls, and turned their objections into pilot acceptance criteria. The expansion moved in about four months.* The salesperson owned the number; my job was technical confidence.

**2 minutes**

*We had an expansion in play at a large customer with three groups that had to agree: IT operations, security and procurement. Each feared something different. Operations worried about disruption, security about data leaking, and procurement about lock-in and cost.*

*The salesperson owned the commercial side. My job was to make the technical answers believable, and the one most likely to stall was security.*

*So I met the security team directly, without slides about benefits. I walked through the architecture, where their data went and didn't go, what was logged, and which actions required a human to approve them. Where I didn't have a good answer, I said so and came back with one.*

*Then I suggested we write their objections down as acceptance criteria for the pilot. That changed the conversation. Instead of debating whether the platform was safe, we were agreeing how we would find out, and they had written the test themselves.*

*I kept operations and procurement informed with the same criteria, so nobody was surprised later.*

*The expansion moved in about four months.*

The lesson is to treat an objection as a requirement. A skeptic who helps define the test usually accepts the result, and the sales team has something concrete to work with instead of reassurance.

**If they push:** Your role? Technical credibility, not commercial terms.

## S16. LTV models Finance trusted 🟡

**Rationale:** Your best answer on pricing, lifetime value and board-level numbers. The fact that your team built the models is real; the example decision is not.

**Where to use:** Finance partnership, board reporting, pricing, churn (D1, J9). Equifax, Knot, ATG-type rooms.

**30 seconds**

At Ancestry my team built the LTV and financial models used for planning and board reporting. *I agreed definitions with Finance before we built anything. When cohorts showed one channel's customers leaving faster, marketing moved about a tenth of its spend.* A model Finance helps define is a model Finance uses. I'd bring that habit to churn and pricing.

**2 minutes**

At Ancestry, lifetime value drove real decisions: how much we could spend to acquire a subscriber, which channels to fund and what we told the board. So the numbers had to hold up with Finance, not only with data scientists.

My team built the LTV and financial models used for planning and board reporting. *The first thing I did was agree definitions with Finance before anyone wrote code: what counts as a subscriber, when churn is churn, and which costs sit inside the margin. Most arguments about a model are really arguments about definitions.*

*We built lifetime value by cohort over 12 and 36 months, from retention curves combined with revenue and margin. We published error bands of about 8%, because a single number invites false confidence. Each quarter Finance challenged the assumptions, and we compared earlier forecasts with what had happened.*

*The decision I remember is a channel shift. Two channels looked similar on cost per acquisition. By cohort, customers from one of them left much faster, so its real value was lower. Marketing moved about a tenth of its spend.*

The lesson is that a model Finance helped define is one Finance will use. I'd bring the same habit anywhere: before building a churn or pricing view, agree with Finance and Sales what a lost customer means.

**If they push:** Accuracy? *About 8% bands.* **Check the channel decision first.**

## S17. Record linking and Hints 🟢

**Rationale:** Your biggest revenue number, with a clean split between product and data science. The scale problem is what makes it technically credible.

**Where to use:** Product partnership, entity resolution, revenue impact (J3, J4). Equifax, Knot, Unum.

**30 seconds**

At Ancestry, subscribers got stuck when records about the same ancestor didn't match. The hard part was scale: billions of records to scan and compare. My team built the record-linking model behind Hints. Product owned the user problem; we owned whether each suggestion was right. *We won capacity with a small pilot.* Record linking and Hints added 25% to revenue.

**2 minutes**

Ancestry's subscribers build family trees, and many get stuck. A record about their great-grandmother exists, but the name is spelled differently or the date is off, and they never find it.

The job was record linking: deciding whether two imperfect records describe the same person, then offering the match as a Hint.

What made it hard was scale. We had billions of records to scan and compare. You can't check every pair, because even one billion records means about 500 quadrillion comparisons. *So we worked in two stages. First we narrowed the field, pairing only records that could plausibly match on how the surname sounds, a window of birth years and place. Then a model scored those candidates on names, dates, places and family relationships. The risk in narrowing is that a true match gets dropped before the model sees it, so we used several overlapping rules and measured what we missed.*

I split ownership with Product. They owned the user's problem and experience; my team owned whether the model was right. A wrong suggestion is worse than none, because a user who accepts it puts a stranger in the tree, and relatives may copy the mistake.

*We didn't have the engineering capacity at first, so I earned it with a pilot on about 5% of new trees that showed hint acceptance going up.*

Record linking and Hints added 25% to revenue. *That covers the first year and combines test results with modeling.*

The lesson is that a model has to work at real volume and reach people when they can act on it.

**If they push:** *Over what period, and test or model? First year, both.*

## S18. Remedy decision-support products 🟡

**Rationale:** Shows you turn analysis into products customers use. Revenue growth is real; the product details and adoption figure are not.

**Where to use:** Data products, adoption, client-facing analytics (J1, J2). Monogram, Equifax. **Don't tell S4, S5 and S18 as three separate wins:** they share one 27%.

**30 seconds**

At Remedy we turned analytics into products hospitals used. *Beyond the risk engine, we built performance dashboards and post-acute network recommendations, and measured success by weekly active users, not by releases shipped.* Revenue grew 27% in the period, with data science one contributor among several. Delivery isn't adoption, and adoption is what pays.

**2 minutes**

At Remedy the risk engine told hospitals which patients to worry about. *Our hospital partners then asked a broader question: how are we doing, and where should we send patients after discharge?*

*So we built decision-support products around it. Performance dashboards showed each partner how its episodes were running. Post-acute network recommendations showed which facilities had better results for which kinds of patients.*

*The design choice that mattered was to start from the meeting where a decision gets made. A dashboard with forty measures is a report nobody opens. We asked each user group what they decided weekly, and put that on the first screen.*

*We measured adoption as active hospital users per week. Where a site went quiet, someone went to find out why, and often the answer was a workflow problem, not a data problem.*

*Weekly active use reached about 60% of contracted hospitals.* Revenue grew 27% in the period. Data science contributed to that; it was not the only driver, and I say so.

The lesson is that a data product is finished when people change what they do because of it. I set the adoption measure before the build, give one person responsibility for it, and treat low use as a defect to fix rather than a training problem to blame on the customer.

**If they push:** *Which metric proves adoption? Weekly active users.*

## S19. Agentic platform from prototype to product 🟢

**Rationale:** Your strongest current proof: GenAI in enterprise production, with customers and numbers. It answers "are you current?"

**Where to use:** Zero to one, GenAI in production, hands-on (A1, J2). Optum, Salesforce, Slate, Unum, Equifax, Duck Creek, hx.

**30 seconds**

At Aisera we had an agentic AI prototype that enterprises liked in demos and couldn't yet run in production. I led it to a product, with orchestration, retrieval, observability and human approval for risky steps. It reached about 50 enterprises, including Cisco and T-Mobile. Processing got 40% faster and client operating costs fell 25%. Build the guardrails before you add customers.

**2 minutes**

At Aisera we had a promising agentic AI prototype: software that could take an IT request, work out the cause, propose a fix and carry it out. Enterprises liked the demo. Running it on their production systems was another matter.

I led the path from prototype to product. The sequence was to understand the problem with leaders and customers, prototype, test in-house, test with a few trusted customers, then productize and support. *Cisco IT was the first.*

The hard work was everything around the model. We needed orchestration across several agents, retrieval over each customer's own knowledge, observability so we could see why an agent did something, and governance. My rule was that a human approves any risky step before it runs. *Approvals could take days, so agents had to wait, then check that conditions hadn't changed before acting.*

*After the first few customers we added a full audit log, and we dropped a custom interface we had built for one account, because I didn't want to maintain a product per customer.*

*The first production deployment took about four months. The tenth took about six weeks.* We reached about 50 enterprise customers, including Cisco and T-Mobile. Processing became 40% faster and client operating costs fell 25%.

The platform is now inside Automation Anywhere, which acquired Aisera.

The lesson is to build the guardrails before you add logos, because every customer you add multiplies whatever you left out.

**If they push:** *25% against the prior single-provider setup at constant volume.* **Never** "most of the Fortune 500" or "1,100 companies".

## S20. Keenetix, founder and CTO 🟡

**Rationale:** Your founder and go-to-market proof. The company, dates and client types are real; sales, headcount and revenue are not.

**Where to use:** Founder experience, commercial judgment, zero to one (A1, J8). Salesforce, hx.

**30 seconds**

I founded Keenetix, a data science consultancy, and was its CTO from 2010 to 2014. We delivered AI and analytics work for healthcare, finance, government and WHO Europe. *I sold the first dozen engagements myself.* Running it taught me that every technical choice is also a business choice: what to price, how to scope, and which work to turn down.

**2 minutes**

In 2010 I founded Keenetix, a data science consultancy, and led it as CTO until 2014.

When you run your own firm, there is no one upstream deciding whether a project makes sense. If the scope is wrong or the price is wrong, you find out in your own payroll.

*I sold the first dozen engagements myself, mostly through my network, and hired a salesperson once there was something repeatable to sell.* We worked for enterprise clients in healthcare, finance and government, and for WHO Europe, where the work joined satellite remote sensing with longitudinal health records.

*The discipline I learned was scoping. A client would ask for a model, and what they needed was a decision they could make sooner. If I wrote the proposal around the model, we delivered something accurate that sat unused. If I wrote it around the decision, we often built something simpler and got asked back.*

*I also learned to decline work. A project we couldn't deliver well cost more in reputation and in my team's time than it brought in.*

*At peak we were about eight people with roughly $1.5 million in annual revenue. I wound it down when I joined Google in 2014.*

What I carry into a large company is that habit of asking who pays, what they get, and what it costs us to deliver.

**If they push:** *Did you sell yourself?* Answer exactly what is true; it matters for go-to-market questions.

## S21. Declining custom models 🔴

**Rationale:** A compact "say no" story. Invented.

**Where to use:** Roadmap pushback, sales pressure, prioritization (D4, J6). Short form only.

**30 seconds**

*Sales asked for a custom model for each large customer. I said no to custom and yes to configurable: one template with customer-specific settings and its own evaluation. Three customers took it, and we avoided maintaining a model per account, roughly one engineer each.* When I decline something, I bring the version we can support.

**2 minutes**

*Our sales team came with a reasonable request. Several large customers felt their language and workflows were special, and sales wanted a custom model for each. Deals were attached, so a flat no would have been both unhelpful and unpopular.*

*I looked at what each customer actually needed to be different. It was mostly vocabulary, a few workflow rules and different thresholds for when to hand off to a person. None of that required a separate model.*

*So I proposed a configurable template: one shared model and pipeline, with customer-specific parameters and, importantly, a customer-specific evaluation set. That last part mattered. It let each customer see measured quality on their own examples, which was what they were really asking for when they said custom.*

*I showed sales the arithmetic. A model per account meant roughly one engineer per account to keep it working through every upgrade. That grows with every deal, and eventually the team does nothing but maintenance.*

*Three customers took the template and were satisfied with it.*

The lesson is that a no works when it comes with something the other side can sell. I ask what outcome they're trying to get, offer the version we can maintain, and make the cost of the other version visible so the decision is shared.

**If they push:** And if a customer insisted? *I'd price the maintenance honestly and let the business decide.*

## S22. LLM storytelling launch 🟡

**Rationale:** A consumer GenAI launch with a quality problem that mattered. Engagement lift is real; the guardrail details are not.

**Where to use:** GenAI product launch, hallucination, measurement (C1, J3). Knot.

**30 seconds**

At Ancestry we launched LLM storytelling over a knowledge graph of billions of entries. The risk was telling someone a false family history. *We launched to 10% first with a holdout, and blocked stories the graph didn't support.* Engagement rose 8.6%. In anything personal, an invented fact costs more than a missing story.

**2 minutes**

At Ancestry we built LLM-based storytelling on top of a knowledge graph with billions of entries. Records are dry. A short narrative about what an ancestor's life may have been like gets people to engage with them.

The danger was obvious. A fluent model will happily supply a detail that sounds right. In family history that is serious, because people believe it, save it and pass it to relatives.

*So quality control was the main work. We generated only from facts in the graph, and checked each claim in a story against those facts before it was shown. If the graph didn't support it, the story was blocked or regenerated. That held ungrounded text under about 3% in our review samples.*

*We launched to a 10% cohort first, with a holdout, and watched engagement, complaints and corrections before widening.*

Engagement rose 8.6%.

The lesson is that with generative features you design the failure first. Decide what must never appear, build the check for it, and measure the effect after novelty has passed, not on launch week.

What I'd carry to another setting is the order of work. Agree with the product owner what must never appear, decide how you'll check for it, and only then argue about tone and length. Tone is easy to change later. A published falsehood is not.

**If they push:** Is 8.6% the launch figure or the held one? **Find out before using it.** An earlier draft had it settling to about 6%, which would change your headline.

## S23. Merging two platforms 🟡

**Rationale:** The engineering half of S7. Use it when the question is about migration risk rather than people.

**Where to use:** Platform consolidation, migration, judging an acquisition technically (E1, J12). Salesforce, Monogram, Unum. **Don't tell S7 and S23 to the same person.**

**30 seconds**

After the acquisition I had to bring robotic and agentic process automation together without breaking customers. *We kept the Aisera orchestration layer and the Automation Anywhere execution runtime, retired the duplicate observability stack, and moved customers one workload at a time, each with a tested way back.* Migrate in pieces you can reverse.

**2 minutes**

The acquisition left us with two platforms that overlapped: robotic process automation, which executes defined steps reliably, and agentic automation, which decides what to do. Customers ran real operations on them.

The easy plan on paper is to pick one and move everyone. That puts every customer at risk at once.

*We decided by capability instead. We kept the Aisera orchestration layer, because planning and replanning were its strength, and the Automation Anywhere execution runtime, because it was proven at running actions reliably. Where both had the same thing, such as observability, we kept one and retired the other.*

*For customers, including T-Mobile and Cisco, we moved one workload at a time. Each had a rollback plan that had actually been tried, not just written, and a comparison of results on old and new before we switched.*

*There was no customer-visible outage during migration. One workload did roll back once, and moved again a week later after we fixed the cause. I mention it because the rollback working was the point.*

The lesson is that a migration is a series of reversible decisions. If a step can't be undone, it needs a much higher bar than one that can. And when judging a platform to acquire or merge, I look first at what would be hard to remove later.

**If they push:** What did you retire? *Duplicate observability.*

## S24. Field work turned into product 🔴

**Rationale:** Shows you close the loop from customer work to platform. Invented.

**Where to use:** Field engineering, productization (J4, J11). hx.

**30 seconds**

*Our field team built a ServiceNow ticket-intake connector for one customer, and soon five others needed the same thing. I worked with Product to make it a standard, configurable connector. The next deployment fell from about six weeks to about two.* I watch for the repeat request: that is when custom work should become product.

**2 minutes**

*Our field engineers were good at unblocking customers. One of them built a connector that pulled tickets from a customer's ServiceNow instance into the platform. It solved that customer's problem, and it lived in that customer's deployment.*

*Then a second customer needed something close to it, and a third. By the time five others were asking, we had people copying code and patching it differently each time. Every copy was a future support problem that nobody owned.*

*I brought Product in. We looked at what was actually different between the customers, which turned out to be field mappings, authentication and filtering rules. Those became configuration. Everything else became one supported connector with tests and a named owner.*

*The field team kept a role in it. They knew where real customer setups broke the assumptions, so their list of exceptions became our test cases.*

*The next deployment took about two weeks instead of about six.*

*What I set up afterwards is a simple signal. The first custom build is help. The second is a note. The third is a product conversation, with someone from the platform side in the room.* Field teams learn that their work can become product, and product learns what customers need without waiting for a survey.

**If they push:** Who maintained it? *The platform team, not the field.*

## S25. Drift incident and rollback 🟡

**Rationale:** Your production-incident answer and the Optum Q25 gap. The drift-detection pipeline is real; the incident is invented. **Replace the incident or say "here is how I'd handle it".**

**Where to use:** Incident, monitoring, rollback, data trust (C4, G1). Optum, Global Payments.

**30 seconds**

At Remedy I built an automated ML pipeline with concept-drift detection. *When one hospital changed how it coded diagnoses, the calibration check caught it. We pulled that hospital's scores, fell back to the previous list, retrained, and added an automatic cut-off.* Plan the fallback before you need it.

**2 minutes**

At Remedy I built an automated ML pipeline with concept-drift detection, because a model that was right last quarter can quietly become wrong. *It watched input distributions and score calibration weekly for each hospital, with a stability threshold, and alerted the on-call engineer and a clinical lead.*

*Here is the incident. One hospital changed its coding practice. The inputs shifted, the model read that as a change in patient risk, and calibration drifted. Nothing crashed. The scores kept arriving and looked normal. The weekly check flagged it on its next run.*

*We stopped using that hospital's scores to prioritize care managers and went back to their previous list within two days. We told the clinical lead what had happened and what we didn't yet know. Then we retrained on recent data and checked calibration for that hospital before turning it back on, about ten days end to end.*

*We found no patient harm; care managers had been on the fallback list for under a week.*

*Two things changed. Scores now switched off automatically when calibration broke the threshold, instead of waiting for someone to notice. And there was a runbook with a named owner.*

What I took from it is that the dangerous failures don't throw errors. I monitor whether the output still means what people think it means, and I decide the fallback before launch.

**If they push:** *Weekly is slow. Why not daily? Say what you'd change today.* **Don't claim "no harm" unless you checked.**

## S26. WHO Europe modeling 🟡

**Rationale:** Shows you can join data that don't line up, a geospatial and health credential. The method is filled in.

**Where to use:** Geospatial, public health, messy data (H3, J8). Slate as a supply-chain stand-in; RapidSOS-type rooms. Short form.

**30 seconds**

At Keenetix we did predictive modeling for WHO Europe, joining satellite remote sensing with longitudinal health records for large-scale decision support. *The data came at different places and times, so we aligned it on a geographic grid and monthly windows, and let sparse regions borrow strength from neighbors.* Fix the unit of analysis before fitting anything.

**2 minutes**

At Keenetix we worked with WHO Europe on predictive modeling that combined satellite remote sensing with longitudinal health records. *The aim was regional planning support for environment-related health burden.*

The difficulty was that the two sources describe the world differently. Satellite data is a picture of a place at a moment. Health records are about people over time, reported by administrative areas that don't match the pixels.

*So the first decision was the unit of analysis. We put both on a geographic grid with monthly time windows. That meant accepting some loss of detail on the satellite side so the join was honest.*

*The second problem was uneven coverage. Some areas had rich records and others had very few. We used a mixed-effects model, so sparse regions borrowed strength from similar neighbors and didn't produce wild estimates from a handful of cases.*

*The third was communication. Planners didn't need a coefficient. They needed to know which regions to look at first and how sure we were, so we showed uncertainty alongside the ranking.*

*The model helped them prioritize regions for intervention.*

The lesson is that with data from different sources, most of the modeling decisions are made before you choose an algorithm: what a row means, what gets lost in the join, and where you don't have enough to say anything.

**If they push:** *Check the method against your own reports and publications.*

## S27. Google bias detection 🟡

**Rationale:** Your only documented fairness work. Keep it exact: it was customer segmentation, not clinical subgroup testing.

**Where to use:** Fairness, responsible AI (G1). Short form. In healthcare rooms, say the limit first.

**30 seconds**

At Google I built an early bias-detection framework for customer segmentation. *Overall accuracy was hiding weak results in small segments, so we tested by segment size and region, changed thresholds and required a minimum of data.* That was marketing segmentation, not clinical testing, but the principle carries: an average can hide the group you serve worst.

**2 minutes**

At Google I built an early bias-detection framework for customer segmentation. I want to be exact about scope: this was targeting and segmentation, not clinical or credit decisions.

*The problem was that targeting was tuned and reported on overall accuracy. A system can improve on average while getting worse for a small group, and the average will never tell you.*

*The framework broke accuracy out by segment size and region and compared each with the whole. We looked for segments where performance fell well below the rest, and checked whether it was a real gap or just noise from too few examples.*

*Where the gaps were real, the cause was often thin data. We changed thresholds, and set a minimum-data rule, so the system didn't act with confidence on a segment it barely knew.*

*We also made the segment view part of the regular review, so it wasn't a one-time audit.*

*The main effect was that small segments stopped being invisible.*

What carries to higher-stakes work is the habit: decide which groups must be measured separately before launch, set the bar each one has to clear, and treat "not enough data to know" as a finding rather than a pass. For clinical or lending use I'd add legal review and formal fairness testing.

**If they push:** *Which fairness metric? Say what you used; don't name one you didn't.*

## S28. The 1950 census 🟢 (flagship)

**Rationale:** Your most memorable, publicly verifiable achievement: a hard date, huge scale, visible result. **Use one set of numbers every time.**

**Where to use:** Proudest achievement, scale, deadline delivery (A1, D1, F1). Salesforce, Optum as the second story, any final round.

**30 seconds**

The 1950 US census had no name index when it was released on April 1, 2022. At Ancestry we built a handwriting-recognition pipeline that created over 150 million searchable records in 9 days. The 1940 index had taken over nine months of manual transcription. FamilySearch volunteers reviewed each state's index before release. A hard date needs the quality bar set first.

**2 minutes**

The US releases census records after 72 years. When the 1950 census came out on April 1, 2022, it was images of handwritten pages with no name index. The 1940 census had taken over nine months of manual transcription in 2012, and this time customers expected to search by name right away.

I owned the model pipeline and the team, *25 to 30 engineers, applied scientists and a PhD intern*, against a date that could not move.

*We built four stages. First, page and field layout detection. Second, segmenting lines and cells. Third, a transformer-based handwriting recognizer trained on earlier censuses and our own labeled data. Fourth, a correction step using name and place dictionaries by state and decade. It ran on a queue of AWS spot instances with retries, so an interrupted job lost nothing. We read every field, not just names, which lets a user narrow down a common name.*

*Before the run we fixed the quality gate: a sample from each state scored against human transcription, and a state didn't ship below the threshold. We set it early so deadline pressure couldn't move it.*

We created over 150 million searchable records in 9 days, and FamilySearch volunteers reviewed each state's index before release.

The lesson is that speed came from the pipeline, and trust came from deciding in advance what good enough meant.

**If they push:** *Accuracy? Low 90s on names, only if you can support it.* **Drop all dollar figures, "10,000 people" and percent-automated.** It is 72 years, not 50.

## S29. From skeptical VP to scale 🟢

**Rationale:** Your strategy and buy-in story: a small self-funded pilot that became most of a roadmap. It shows how you earn investment.

**Where to use:** Stakeholder buy-in, strategy and roadmap, influence (D1, E1, J1). Lead for the Optum hiring manager. Slate, ATG, BlackLine, RapidSOS.

**30 seconds**

A skeptical VP said document processing had been tried before. We ran a small self-funded pilot, showed it at the internal tech conference, and scaled in stages with humans validating the output. It became the second-most-used database out of 50,000, and about three-quarters of my roadmap became document processing. Let a small result earn the next stage.

**2 minutes**

At Ancestry, document processing had been tried before and shelved. *The VP who owned the content pipeline said it wouldn't work on messy historical pages.* He had good reason to doubt it, and I had no new budget.

So I didn't ask for one. I started with a pilot small enough to run at hackathon scale: *pulling names and relationships out of obituaries with a BERT-class model. It ran beside the existing manual process, not instead of it, so nothing was at risk if it failed.*

I showed the results side by side at the internal tech conference. That brought volunteers and interest. Next came full newspaper pages, with layout detection and a queue-based cluster on low-cost instances, and then handwriting, with a team of *25 to 30 and a PhD intern recruited through a University of Utah professor*.

*At each stage people validated a sample and we published the error rate, including where it was bad.* The cadence was daily stand-ups with an embedded product manager, monthly reviews with content leadership, quarterly with senior leadership and twice a year with the board.

The output became the second-most-used database of 50,000, and about three-quarters of my roadmap became document processing. *The VP who doubted it asked for the next collection.*

The lesson is to turn an objection into a test, and ask for only as much as the last result has earned.

**If they push:** *Entity F1 for names, field accuracy for handwriting.* Settle the model names before a technical round.

## S30. Image moderation in two weeks 🟡

**Rationale:** Your "move fast" story: ship a proxy, watch guardrails, build only where it fails.

**Where to use:** Bias for action, pragmatism, safety rollout (C2, F2). Meta-style values rounds.

**30 seconds**

The vision team estimated four to five months to moderate a flagged-image problem. I used an AWS model as a proxy, shipped in two weeks and rolled out in stages while watching churn, support load and upload rates. We built custom models only where the proxy failed. A proxy teaches you in weeks what a full build teaches in months.

**2 minutes**

*We had a problem with flagged images in user uploads.* The computer-vision team estimated four to five months to build moderation, which was a reasonable estimate for a custom model and too long for the exposure.

The task was to reduce the risk quickly without punishing legitimate users. On a family history service, people upload old photographs, and some carry historical flags and symbols that a generic model could easily misjudge.

I used an AWS image-moderation model as a proxy. I aligned content and legal on the policy first, so we knew what we were enforcing. Then we rolled out to 5,000 users, 25,000, 150,000 and finally everyone.

At each step I watched churn, support load, upload and attach rates, and cost. *The plan was to stop the rollout if any of them moved the wrong way.* Where the proxy got it wrong, we put in custom models, and family photos with historical flags were preserved.

It was live in two weeks. *There was no measurable rise in churn or support tickets, and custom models were needed for only about a fifth of the categories.*

The lesson is that a proxy buys in two weeks much of the learning a build would buy in five months. The condition is that you ship it with guardrail measures and a way back, not as a permanent shortcut.

**If they push:** Who disagreed? *The vision team; their models then handled the failures.* Say it without putting their estimate down.

## S31a. The quiet engineer, promoted two levels 🟡

**Rationale:** A warm, specific development story that has landed before.

**Where to use:** Developing others, inclusion, "be open", contribution. Peer and skip-level panels.

**30 seconds**

A junior engineer on my team was quiet and had good ideas that others didn't hear. I coached her to speak up, *with a rehearsal before design reviews and a debrief after*. She was promoted two levels. What I took from it: talent is often there already, and a manager's job is to make room for it and practice the hard part together.

**2 minutes**

A junior engineer on my team was very good and very quiet. *In design reviews she would raise a sharp point afterwards, one to one, after the decision had been made.* The team was losing her ideas, and nobody outside it knew what she could do.

Telling someone to speak up more doesn't help much. It names the problem without giving them a way through it.

*So we picked design reviews and worked on them specifically. She would present a piece of the design. Before the meeting we rehearsed it, including the two or three hardest questions she might get. Afterwards we debriefed: what went well first, then one thing to try next time.*

*In the meetings I also changed my own behavior. I asked for her view by topic before the discussion closed, and I didn't answer on her behalf when she paused.*

*Over time she needed less rehearsal, then none. Within two years she was leading a workstream.* She was promoted two levels.

What I learned is that quiet is often read as lacking ideas or ambition, and that is usually wrong. I look for who makes the good points after the meeting. Then I give them a specific place to make them during it, practice with them, and make sure the credit goes to them by name.

**If they push:** How do you find these people? *Skip-levels every three to four months.*

## S31b. The manager who corrected me in public 🟡

**Rationale:** Shows you handle conflict upward directly and without drama. It is self-aware and doesn't disparage anyone if told carefully.

**Where to use:** Conflict with your boss, giving feedback upward, values rounds (D3). Name no company.

**30 seconds**

A manager of mine had a habit of correcting me in front of others. I raised it privately and we agreed a quiet signal: *I'd turn over my notebook when it was happening.* It mostly fixed it. *Within about a month corrections moved to our one-to-ones.* Most friction like this is habit, not intent, and a simple agreement beats a grievance.

**2 minutes**

I had a manager who would correct me in the middle of meetings, in front of my team and others. *Often the correction was fair on substance. The problem was the timing. My team watched it happen and got careful about saying anything that might be wrong.*

I could have ignored it, or pushed back in the room. Ignoring it was hurting the team, and arguing in public would have made two problems out of one.

So I raised it privately. *I didn't open with how it made me feel. I described what I saw happening to the meeting, and said I wanted the corrections, just not there. I assumed it wasn't deliberate, and I was right.*

We agreed a private signal: turning over a notebook meant "we're doing it again, let's take this later."

It mostly fixed the problem. *In about a month the corrections had moved into one-to-ones, and people in the meetings relaxed.*

Two things stayed with me. Give the other person an easy way to change, because most people would rather fix a habit than defend it. And check my own habits: *I try to note a correction and raise it afterwards, unless the error would cause a bad decision in the room.*

**If they push:** What if it hadn't worked? *Raise it again with examples, and agree a different arrangement.*

## S31c. The contained data breach 🟡

**Rationale:** Your calm-under-pressure story. It has been offered as a weakness answer. **The specifics are almost all blank, so fill them before using it.** A security interviewer will probe every one.

**Where to use:** Crisis, pressure, weakness, data trust. Avoid in security-depth rooms unless you have the details.

**30 seconds**

We had a data breach that we contained. *My part was to stay calm: assign owners, contain first, tell the affected group the same day, and write the review within a week. My weakness is that my calm can read as a lack of urgency, so now I say out loud what's serious and when the next update is due.*

**2 minutes**

*If I name a weakness, it's that I stay very calm in a crisis, and people sometimes read that as not taking it seriously.*

*Here is where I learned it. We had a data breach. We detected it through [how], and it involved [what kind of data, how much].*

*My first moves were to get one person leading containment, one handling communication and one keeping the timeline, so we didn't have five people doing the same thing and nobody doing the next one. Containment came before explanation. We contained it in [how long].*

*We told the affected group the same day, with what we knew, what we didn't, and when we would update them. Security and Legal were involved from the start on what had to be reported and to whom.*

*In the middle of it, someone on the team asked whether I understood how serious this was. I did. I just hadn't shown it in a way they could see.*

*Within a week we wrote the review. It looked at how it happened and what would stop it recurring, not at who to blame. The main change was [the fix].*

*What I do now is say it plainly at the start: this is serious, here is who owns what, and the next update is at this time.* Calm helps a team think, as long as they know you're treating it with the weight it deserves.

**If they push:** *Know your notification duties and what you may disclose about a former employer before telling any of this.*

## S33. The model that was too good to be true 🟡

**Rationale:** Shows scientific judgment: you distrust a great score. This is what senior technical interviewers look for.

**Where to use:** Judgment, leakage, evaluation, honest reporting (C2, F2). Optum quality gates, research-heavy rooms, AiDash and RapidSOS types.

**30 seconds**

I distrust a result that looks too good. A satellite crop-yield model scored beautifully, and I found it was learning a proxy: yields in the training region depended on fertilizer and irrigation, so the accuracy wasn't real. *We held out whole regions and reported the lower number.* Ask what shortcut a model could be using.

**2 minutes**

On work for USAID and ODNI we estimated crop yields from satellite imagery. *Our model reached an R-squared above 0.9 in testing.*

That should have been good news. It felt wrong to me, because yield depends on many things a satellite can't see.

So I asked what the model was really predicting. We found that yields in the training region tracked fertilizer and irrigation, which the imagery picked up as a proxy. The model was recognizing how a place was farmed, not reading the condition of the crop. Move it somewhere with different practice and it would fail, with full confidence.

*The testing had hidden this because we split at random, so neighboring pixels sat in both training and test. I stopped the planned demonstration, held out whole regions instead, and rebuilt the validation.*

*The honest R-squared fell to about 0.6. That was still useful with error bands, and I had to explain to the sponsors why the worse number was the better result. They trusted it more.*

The lesson is to split by place and time, not by row, and to treat a surprising score as a bug report until shown otherwise. I ask every team what shortcut their model could be taking before I ask how accurate it is.

**If they push:** *How did you catch it? Feature importance pointed at signals tied to irrigation.*

## S34. Detecting infection before symptoms 🟡

**Rationale:** Research depth and wearables, from your Tufts period. **Check the results against your publications; the figures are filled in.**

**Where to use:** Healthcare, wearables, research background. Verily-type rooms. Give the context first.

**30 seconds**

At Tufts in 2012 and 2013 I worked on an IARPA project to detect infection before symptoms using wearables. The key idea was personal baselines: *compare each person with their own normal temperature, heart rate and activity, not with a population average.* People differ too much for one threshold. That idea still applies to any physiological monitoring.

**2 minutes**

At Tufts, in 2012 and 2013, I worked on an IARPA project. The goal was to detect that someone was getting sick before they felt sick, using data from wearable sensors.

The obvious approach is a population threshold: flag anyone whose heart rate or temperature goes above a line. It doesn't work well, because people differ. One person's normal is another person's warning sign, so you either miss cases or raise constant false alarms.

*So we built a personal baseline for each participant from skin temperature, heart rate and activity, and scored how far they moved from their own history. Activity mattered, because a raised heart rate after climbing stairs means nothing.*

*The difficulty was noise. Sensors slip, people forget to wear them, and sleep and stress look a lot like early illness. Much of the work was deciding when the data was good enough to say anything.*

*In a controlled exposure study, the detector flagged a large share of infected participants hours to a day before they reported symptoms, with a false-alarm rate we could tune.*

The lesson is that for physiology the person is their own best control. And the false-alarm rate is a product decision: the right setting depends on what you ask someone to do when the alarm goes off.

**If they push:** *Don't quote figures you haven't checked.*

## S35. The CMO who started asking 🟡

**Rationale:** Earning trust from a clinical skeptic. The turnaround quote is documented.

**Where to use:** Clinician or expert trust, adoption, influence (D1, H-series). Verily, Optum healthcare depth. Don't pair with S1 in the same hour.

**30 seconds**

At Remedy a chief medical officer went from skeptic to asking "what does data science think?" at board meetings. *I stopped showing him scores and showed him cases, including the ones we missed, and asked his team to tell me where we were wrong.* Experts trust a model once they can see how it fails.

**2 minutes**

At Remedy I built patient-trajectory modeling over notes, labs and history. *Our chief medical officer doubted that clinical judgment could be modeled, and he said so in front of the board.*

*My first presentations made it worse. I showed accuracy figures. To a physician, a percentage says nothing about the patient in front of him, and it sounds like a claim to know his job.*

*So I changed what I brought. Instead of scores I brought cases: three patients the model had flagged early whom his team had also worried about, and two it had missed, with an explanation of why. Then I asked his team to tell me where else it was wrong, and we fixed those first.*

*That changed the relationship. His team was no longer being assessed by a model. They were correcting one, and their corrections visibly showed up in the next version.*

He started asking "what does data science think?" at board meetings. *Clinical leads began sending us cases to review.*

The lesson is that with experts you lead with the failures. Showing misses tells them you understand the limits, and it gives them a real role. I'd do the same with any expert group, whether it's doctors, underwriters or field engineers: cases first, then the statistics, and a clear way for them to change the system.

**If they push:** *What did it miss, and why? Have one real example ready.*

## S36. Quality gates for production agents 🟡

**Rationale:** The Optum requirement for certification, and the governance line that sets you apart. The human-approval control, replanning and audit trail are documented; **the four-gate process is a design I wrote for you.** If you didn't run it, say "here is how I'd do it".

**Where to use:** Quality gates, certification, release control, responsible AI (E4, G1, G2). Optum hiring manager.

**30 seconds**

Agents that change systems need more than a demo. At Aisera we had human approval on risky actions, replanning and an audit trail. *I ran four gates: design review, evaluation, security review and release readiness, and any change to model, prompt or tool sent an agent back through.* Match the gate to the consequence.

**2 minutes**

An agent that can change a system needs a different release process from a model that only suggests. At Aisera, Cisco IT needed confidence that an agent wouldn't act outside its permissions. We had human approval on risky actions, replanning when a fix failed, and an audit trail.

*I organized the release around four gates. The first was design review: who owns the decision, what the agent can touch, and what data it sees. The second was evaluation: a replay of about 2,000 historical tickets with pass marks set in advance, including zero unapproved production changes. The third was security review: least privilege for each tool, short-lived credentials and audit logging. The fourth was release readiness: monitoring, a one-command way back and a runbook.*

*Any change to model, prompt or tool sent the agent back through. Waivers were written down and expired.*

*It did cost something. The gate blocked a new action that restarted services on network devices until approval was added, and that delayed the launch about three weeks.*

*There were no unapproved production changes in the first six months.*

The principle I'd apply is to tier the gates by consequence. A read-only assistant should pass quickly, or teams will go around you. An agent that can change production gets the full set. And the paved path has to be the easiest one, so certification is something teams want to use.

**If they push:** Who set the pass mark? *Security and the customer, not engineering alone.* Does it scale to 100 teams? Tier by consequence and automate the evaluation.

## S37. Leaders first 🟡

**Rationale:** Your answer to the size gap. Say "no" to "have you led 100+?" first, then show the pattern.

**Where to use:** Leading 100+, org design, first-year hiring (B1, B2, B5). Optum (about 190 over time). Larger-org roles.

**30 seconds**

To scale, I hire the leaders first. At Remedy I took data science from 5 to over 40, *starting with three managers*. At Ancestry I led 60-plus, about 75 with contractors. I haven't led 190. For a team that size I'd build the leadership team in year one and grow headcount behind the work they can carry.

**2 minutes**

I haven't led 190 people, so let me say that first and then tell you how I'd get there.

The thing that limits a growing organization is not headcount. It is how many good decisions can be made without the top person in the room.

At Remedy I took data science from 5 to more than 40 in under two years. *I hired three managers before most of the senior engineers and gave each a clear charter.* At Ancestry I led 60-plus, about 75 with contractors, *across [number] hubs through directors and managers, with a monthly operating review and skip-level meetings every three to four months.*

For an organization growing toward 190, the new piece is a third layer and a hiring system. *In the first 90 days I'd agree what the organization must deliver, map the people already there, and name the gaps at the top. I'd aim to have the first two leaders in place by month three: one for the platform and control plane, one for the developer platform and certification. Then the next layer is hired by those leaders, against a shared bar, with HR as a real partner.*

*I'd also set the operating rhythm early, because it is much harder to install at 150 than at 40.*

So the plan is leaders first, headcount behind proven work, and a mechanism for deciding what not to staff. Remedy and Ancestry are the evidence that the pattern works.

**If they push:** *Attrition at Ancestry? Know the number before claiming it was low.*

## S38. Caxton: mortgage prepayment models 🟢 (new)

**Rationale:** Your only mortgage proof, and it is missing from your resume and cover letter. It also shows production modeling and a forecast miss. **It is investor-side and about 25 years old; never present it as current lending experience.**

**Where to use:** Mortgage, quant finance, forecasting, pricing. Equifax first; Global Payments and finance roles briefly.

**30 seconds**

In the early 2000s I was a quant at Caxton, where I built and deployed prepayment models for mortgage-backed securities: how fast borrowers refinance or pay off early. *They drove how we valued and hedged pools, and I re-estimated them when the 2003 refinance wave outran the forecast.* Borrower behavior is predictable until conditions change.

**2 minutes**

*In 2001* I was a quant at Caxton, working on mortgage-backed securities. The question was simple to ask and hard to answer: how fast would borrowers pay these loans off early? That speed decides what a mortgage pool is worth and how you hedge it.

I built and deployed the prepayment models. *We worked with agency pools, Fannie, Freddie and Ginnie, using monthly pool-level data: coupon, loan age, loan size, geography and rate history.*

*I separated two behaviors. Refinancing follows an S-shaped curve: little happens until rates fall far enough below the borrower's rate, then activity climbs quickly and levels off. Housing turnover, people moving for jobs or family, depends on loan age and season. I also modeled burnout: a pool that has already had a chance to refinance responds less the next time.*

*The model ran nightly and fed the valuation and hedge calculations. Each month I compared the forecast with what the pools did, and in quiet periods it was within about 2 points of annualized prepayment speed.*

*Then came 2003. It underpredicted the refinance wave. Publicity was heavy and refinancing had become easier, so borrowers moved faster than history said they would. I re-estimated the rate response and added a term for how far rates sat below recent lows.*

What I took from it is that borrower behavior is predictable until the conditions around it change, and you have to watch for that change and say so early.

**If they push:** *Agency only.* What's different now? Many borrowers hold rates far below today's, so prepayments are slow; rules and data have changed since 2008.

---

# Which stories for which room

These are rooms on file; I haven't rechecked which processes are still open.

| Room | Lead with | Back up with |
|---|---|---|
| Optum hiring manager (after New Year) | S8, S11, S29 | S36, S19, S2, S37 |
| Equifax screen | S38, S1, S17 | S16, S4, S19, S5 |
| Global Payments screen | S4, S25, S7 | S19, S38 |
| Knot CPO | S1, S16 | S22, S17 |
| Unum panels (January) | S19, S8 | S17, S23 |
| Monogram CTO | S18, S4 | S23 |
| hx president | S19, S20 | S24 and S15 only if made true |
| Salesforce AI Labs | S7, S19, S28 | S20, S23 |
| Slate Auto | S8, S19, S29 | S26 |
| Duck Creek CTO | S7, S19 | S2 |

---

# Confirm these first

1. **Invented events (S6, S13, S14, S15, S21, S24):** replace with real ones or drop. A believable false story is worse than a gap.
2. **Invented incident or process (S3 details, S25 incident, S36 gates, S31c specifics).**
3. **S4 against S6:** real-time or daily batch?
4. **S22:** is 8.6% the launch figure or the held figure?
5. **Headcounts (S7, S12, S37):** one answer each. Current 32; peak 50+; Ancestry 60+, about 75 with contractors.
6. **S1:** hosting cost, holdout size, the bridge from 7% to 4.6%.
7. **S11:** what the $1.5M against $20K covered.
8. **S16:** the channel decision. **S20:** revenue, headcount, who sold.
9. **S38:** years, pool types, the 2003 miss. Add the work to your resume.

---

# Appendix A. Interview log

| Date | Company and role | Stage | Signal | Lead stories |
|---|---|---|---|---|
| 2022-09 | Meta, DS director | Deep-dive and behavioral | Mixed on technical depth | S28–S31 |
| 2024-04-08 | Verily, Head of AI/ML | Recruiter | Positive | S4, S34, S35 |
| 2024-04-09 | Lacework, DS leader | Hiring manager | Advanced to loop | S2, S31 |
| 2024-04-19 | BlackLine, Director of AI | Recruiter | Passed | S29 |
| 2024-05-28 | AiDash, DS leadership | Round 3 | Likely pass | S33 |
| 2024-05-30 | RapidSOS, data leader | Hiring manager | Positive | S29, S33 |
| 2024-08-16 | SecurityScorecard, VP DS | Search firm | Not a fit (cyber depth) | S28 |
| 2024-08-28 | Preply | Debrief after hiring manager | Impressed; "long-winded" flag | all |
| 2026-04-27 | Duck Creek, VP AI | Recruiter | Positive | S7, S19 |
| 2026-05-11 and 05-19 | ATG, ML and data leadership | Recruiter, hiring manager | Advanced | S29, S2 |
| 2026-05-15 | Duck Creek, VP AI in software engineering | HR screen | Likely passed | S19 |
| 2026-06-12 | Philo, Head of Data | CTO | Kept alive, take-home next | S10, S11 |
| 2026-06-18 | SimpliSafe, Sr Dir AI for CX | Recruiter | Borderline | S8, S19 |
| 2026-10-20 | Salesforce AI Labs, Principal Architect | Recruiter | Next: hiring manager call | S7, S19, S28 |
| 2026-10-30 | Slate Auto, VP Distinguished Engineer GenAI | Recruiter | Next: Chief Technical and Digital Officer | S8, S19, S29 |
| 2026-12 | Global Payments, Head of DS and ML Engineering | Screen upcoming | Remote | S4, S25, S7 |
| 2026-12-21 | Optum Insight, VP AI/ML Engineering | Recruiter | Likely forwarded to hiring manager | S8, S36, S19, S2, S37 |

The 2025-08 Skyworks call was a customer call, not an interview. Earlier project files cover Unum, Monogram, Knot and hx.

# Appendix B. The numbers problem

| Telling of the census story | 1940 manual | 1950 pipeline | Share automated |
|---|---|---|---|
| Meta 2022 | about 6 months | 4.5 to 5 days, 5 to 10% of cost | none given |
| Verily 2024 | about 9 months, about $30M | about 7 days, about $2.5M | none given |
| BlackLine 2024 | about 9 months, about $17M | about 9 days, about $2M | about 40% |
| RapidSOS 2024 | about 8.5 months, about $27M | about 9 days, about $3.5M | about 70% |
| SecurityScorecard 2024 | about 9 months, about $27M | 8 days, about $3M | none given |
| Duck Creek 2026 | 9 months, 10,000 people | about a week | none given |
| Salesforce fact sheet | 9+ months by hand | 150M+ records in 9 days | none given |

**Use only:** Ancestry's April 9, 2022 release. Over 150 million searchable records in 9 days; the 2012 index of the 1940 census took over nine months of manual transcription; FamilySearch volunteers reviewed each state.

| Fact | Versions said | Use |
|---|---|---|
| Current team | 54, 45–50, about 67, a couple of dozen, about 32 | "Built to 50+, lead about 32" |
| Largest team | 500, 100+, about 60, 70, 57, 12 to 150+ | Ancestry 60+, about 75 with contractors. Drop "500" |
| Remedy team | 35, and 5 to 40+ | 5 to 40+ |
| Customers | about 50 enterprises; "a dozen or so" Fortune 500 | "About 50 enterprises, including Cisco and T-Mobile" |
| Years in the field | "20+" and "more than 25" | More than 25, since 1998 |
| Location | Florida, California, Bay Area, Burlington | One sentence per role (fact sheet) |
| Comp | moved within calls | Decide a floor |

# Appendix C. Hooks (one-liners)

| Hook | Use for |
|---|---|
| Ledger-reconciliation system for expert-witness work | Finance close |
| Legacy systems still in use (voicemail software, passport scanners) | Engineering credibility. **Confirm Comverse or Alcatel-Lucent** |
| Anomaly and intrusion detection for Ancestry security, plus fraud work | Security and data-trust roles |
| Kairo agent platform: 100+ agent actions, about 20% revenue effect after tiered routing | Agentic roles |
| Deployment from 3–4 months to about a week (Lacework); months to days (ATG) | Variants of S2; standard figure is 87% |
| LLM self-serve: grounding, an LLM judge, generated Python in a sandbox for numbers | Analytics and data roles |
| SharpEyes | You are Global CTO since September 10, 2026. **The old "advisory, one hour every two weeks" line is stale** |

# Appendix D. Questions these interviews asked

| Question (room) | Story or move |
|---|---|
| How hands-on are you (Slate) | No story. The JD's verb, one recent build, a split that sums to 100 |
| GenAI in engineering, manufacturing, go-to-market (Slate) | S8, S19, Kairo hook |
| Automotive or supply chain (Slate) | "No automotive," then Digimarc biometrics or S26 |
| Zero to one or co-founder (Salesforce) | S20, S19, S7 |
| Judge an acquisition technically (Salesforce) | S7, S23 |
| Intake and roadmap for finance and analytics (ATG) | S16, plus intake form, rubric, cadence, service levels |
| Delivery versus platform (ATG) | S3, S2 |
| Production readiness (ATG) | S25, S36, shadow or canary, rollback, latency targets |
| Underperformers and toxic high performers (Philo) | S10 |
| Cost judgment (Philo) | S11 |
| Data trust, drifting counts (Philo) | Anomaly hook, S25 |
| Contact-center automation (SimpliSafe) | S8. You have no documented deflection or CSAT figures |
| Alert feedback loop (Lacework) | Active learning, weak supervision, analyst-action feedback |
| Payments experience (Global Payments, expected) | S4 as healthcare bundled payments, S38, CFA. No card-acquiring claim |
| Why Optum, why now | S7, then S19 |
| Healthcare beyond Signify (Optum) | S4, S25, S35, S26, S34 |
| What should the hiring leader know (Optum) | One scale line (S37), one governance line (S36), then S28 |
| Crowning achievement, why leave, team size | S28, S7, Appendix B |
| "Move fast", "be open", "our contribution" (Meta) | S30, S31a, S31b |

# Appendix E. Rules from your interviews

1. Headline, one story, stop at about 90 seconds, ask "want me to go deeper?"
2. Answer the direct question first. A repeated question is a miss.
3. When they hand you their problem, play it back, give a 30/60/90, then one proof story.
4. Lead with the closest match to the role's top three requirements, not your career arc.
5. Never put down an employer, a role or a tool they chose.
6. Don't joke about comp or give a soft yes. Name a target and stop.
7. Every resume number needs a one-line before, action and after.
8. Don't claim what the resume can't back.
9. Put two results numbers in every answer.

*Sources: resume (November 22, 2026 version on Drive); the Unum, Monogram, Knot, hx and Optum transcripts and debriefs; the Equifax, Knot, Monogram and hx prep documents; the numbers cheat sheet and Optum interview kit; written reviews of 15 recorded interviews (2022 to 2026) from your other project; Ancestry's April 9, 2022 release on the 1950 census; Remedy's June 2019 release on its discharge study. Italic details are fill-ins, not sources.*
