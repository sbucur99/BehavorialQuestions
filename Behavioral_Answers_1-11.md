# Behavioral and Situational

---

## 1. Tell me about a time when you had a conflict with a team member. How did you approach the situation, and what was the outcome?

"At JPMorgan, our BI developer and I disagreed on where some business logic should live. He had a dashboard deadline and wanted to build the exception rules right in Power BI, because it was faster for him. I wanted them in the gold layer.

I started with his concern, the deadline, then explained mine: if the rules lived in the report, the dashboard could show different numbers than the Synapse tables finance and audit used, and in a SOX environment that's a real problem. I showed him an example where his version would've counted pending payments as exceptions.

So we split it. I added the logic to gold that same sprint, so he didn't lose time, and he kept full ownership of the report. Totals tied before release, and we made it a standard: business logic in gold, presentation in the report. [We worked really well together after that.]"

**Closing statement:** In short, I always handle situations professionally instead of emotionally… numbers talk for themselves…

**Extra closer (optional):** "For me, the goal is never to win the argument. It's to land on the right answer and still have a good working relationship afterward. In this case he kept his report, the numbers stayed consistent, and we actually worked better together after that."

### Second conflict: between team members

"Two of my engineers disagreed on how to dedupe payments. One wanted a full-row hash, the other wanted to key on payment ID with a sequence column, and it was stalling in PR comments.

I got them on a quick call to hear both sides, then made the risk concrete: a hash only catches exact copies, so a resend with an updated status slips through and gets counted twice. Keying on the ID keeps only the latest version. We tested both on a sample day, and the keyed approach clearly won.

The engineer who'd wanted the hash wrote the tests for it, so they owned part of the result, and I added the reasoning to our standards so the next debate starts there."

**Closing statement:** "As a lead, I see my job in a disagreement as helping the team reach a good decision, not making every call myself. Giving them a fair way to settle it, with a test and real data, builds the kind of trust where they can work through the next one without me."

> **If they ask about the hash:** They thought their way was the right one because it was simple. "And for a feed without a reliable unique ID, a hash is even riskier, because two real payments with the same account, amount and date would merge into one."

---

## 2. Tell me about a significant mistake you made at work. How did you take responsibility, resolve the issue, and ensure it didn't happen again?

"At Lilly, every source wrote a manifest file last, and that manifest kicked off our run. I assumed 'last' meant 'after the extract succeeded,' but I never made that an explicit rule in the source contracts. That was my miss. Then one night an ERP job failed halfway through and still wrote its manifest.

Our gate caught the row-count and checksum mismatch, so nothing partial reached Redshift, but every dependent load was held, so that morning's data was late. I owned it with the team and QA, got the ERP team to rerun the extract, and replayed our run safely, because the loads were idempotent.

To stop it happening again, the ERP job now writes its manifest only after success, I added an alert before cutoff if a manifest is missing, and 'manifest only after success' went into every source contract. Lesson: put the failure rules in the contract before go-live, not after the first incident."

**Extra closer (optional):** "I'd rather catch a gap like that in a design review than at three in the morning. So these days, whenever I design something, I ask, 'What happens if this half-fails?' It's a simple question, but it would have caught this one."

> **If they ask "If the gate caught it, why was it a mistake?":** "Because the gate only stopped bad data. It didn't stop the delay. The real fix was making sure a manifest could never appear before the extract finished."

---

## 3. Describe a situation where you had to manage multiple competing priorities. How did you organize your time and ensure timely delivery?

"We had a cutover at JPMorgan where the parallel-run reconciliation landed in the same week as my PR reviews and an on-call rotation, and finance needed sign-off by Friday to switch over. So I ranked everything by what that Friday deadline actually depended on.

The reconciliation came first, so I blocked my mornings for it, no meetings. I swapped my on-call shift with a teammate, handed two PR reviews to my mid-level engineer with clear notes, and on Monday I agreed with the product owner to move a lower-priority enhancement to the next sprint. We got the Friday sign-off, and the switch went through without anything breaking.

That's pretty much how I handle it: figure out what the real deadline depends on, protect that, hand things off with context, and reset expectations early instead of late."

**Extra closer (optional):** "What I've learned is that most deadline problems are really communication problems. If I can tell people on Monday what's going to move, there's no drama on Friday, and people trust the dates I give them."

---

## 4. In your previous roles, how did you interact with stakeholders? Did you communicate directly with them or primarily through your manager?

"Mostly directly. At JPMorgan, the product owner introduced me at kickoff to finance, risk and the source-system teams, and after that it was me working with them. I ran the data contract sessions before we built anything, things like keys, timing, tolerances and the business date, and I had a weekly sync with finance and risk on match rules and exceptions. I kept it in their language, so 'pending until close,' not pipeline terms, and I'd follow up in writing so decisions were on record.

The PO and architect stayed in the loop on decisions, and anything that changed scope or priorities went through the PO. But day to day, people came to me.

It was similar at Lilly and Allstate, just as a senior engineer. At Lilly I worked directly with QA and compliance, and at Allstate with actuaries and product managers on KPI definitions and report sign-off."

**Closing statement:** "Building that direct relationship early pays off later. When something breaks at seven in the morning, finance already knows me and trusts me, so it's a quick conversation instead of a tense one."

---

## 5. Tell me about a time when you failed to achieve an expected outcome. What did you learn, and how did it influence your approach going forward?

"At Allstate, during the report migration, I put full data contracts and reconciliation rules on the priority claims feeds first, because I wanted to keep the migration on schedule. That worked for those feeds. But the smaller partner and vendor feeds ended up causing most of our late surprises, timing and key issues that showed up in parallel testing instead of up front. So testing ran longer than planned, and a few cutovers slipped. Long story short, I went back and added contracts and rules for every feed, even the small ones.

What I learned is that the contract is the cheapest place to catch a problem. Skipping it to save a week costs you more later. When I started at JPMorgan, I did it from day one: no feed goes live without a contract. It's the first thing I set up on any project now."

**Extra closer (optional):** "These days, when I'm tempted to skip a step to save time, I ask myself whether I'd be comfortable explaining that choice later if it goes wrong. Usually the answer is no, so I don't skip it."

---

## 6. Describe a situation where you took the initiative beyond your assigned responsibilities. What motivated you, and what impact did it have?

"At Lilly, feeds were being onboarded with one-off legacy scripts, so every feed did things a little differently: different logging, different audit columns, different release steps. Nobody asked me to fix it, but in a GMP environment, that kind of inconsistency is a compliance risk, not just extra work. My thinking was simple: make the right way the easy way.

So alongside my normal feed work, I built reusable Python and Spark ingestion templates, with config-driven file handling, standard audit columns, structured logging, and the same CI/CD and release-evidence pattern for every feed. I took it to the architect, and then we moved about a dozen feeds onto it.

After that, onboarding a new feed was mostly configuration instead of new code, and every feed produced the same audit trail, so QA's release reviews had a lot less back-and-forth."

**Closing statement:** "I try to fix the pattern, not just the instance. If I'm going to touch the same problem in ten places, it's worth spending the time once to make it go away for everyone."

> **If they ask how long onboarding took before and after:** "It went from writing and testing a new script to adding a config entry and running the standard tests. Days of work became mostly configuration."

---

## 7. Tell me about a time when you demonstrated leadership skills to motivate your team during a challenging situation.

"At JPMorgan, we had a lot of feeds to onboard before the finance go-live, and two of my junior engineers were stuck just following runbooks. They felt disconnected from what they were building, and with the timeline we had, I couldn't keep doing the hard parts for them.

So I set up a path: run the runbook, then onboard a feed with my review, then own a feed end to end, on-call fixes included. I paired with each of them on their first onboarding, then had them do the next one on their own.

I also named their work in our weekly finance sync, so the business knew who'd built it. Within about two months, each of them owned their own feeds, you could see the difference in stand-up, and it freed me up for the reconciliation work right when we needed it. We hit the go-live date. People just care more about work that's visibly theirs."

**Extra closer (optional):** "It looked like it would slow us down at first, pairing instead of just doing it myself, but it's actually what got us to the date. Two people owning feeds beats one person doing everything."

---

## 8. Describe a situation where you were assigned a task outside your area of expertise. How did you approach it and ensure successful delivery?

"At Lilly, the company went through a big ERP modernization. I didn't run that program, but I was responsible for keeping our data platform correct through it, and I'd never done ERP migration work before. So first I sat with the migration team and learned what was actually changing: key formats, merged records, new codes. Then I tried to turn all that uncertainty into something I could measure.

I built a versioned crosswalk, basically a translation table from old keys to new keys, with a check that blocked any release if a legacy key wasn't mapped. And we ran the old and new extracts side by side for several cycles, reconciling counts and totals before the business signed off. History stayed continuous through the cutover, and reports that spanned it needed no rework.

When I'm unsure about something, I don't guess. I find the person who knows, and I build a check that proves the answer."

**Extra closer (optional):** "It's actually become one of my favorite kinds of work, coming into something unfamiliar and making it safe. Most of the skill carries over; it's mostly new vocabulary."

> **If they ask what was hardest:** "Merged records: two old material numbers becoming one new one. The crosswalk had to handle many-to-one, and history had to roll up correctly."

---

## 9. Share an example of a professional goal you set for yourself. What steps did you take to achieve it?

"My goal was to go from senior hands-on engineer to a lead role, and I was pretty deliberate about it. In each role, I asked to take on one more piece of leadership. At Volkswagen, I started mentoring offshore and junior engineers. At Allstate, I owned the cutovers for 25-plus reports, with actuarial sign-off. At Lilly, I set the ingestion and release standards the team built on, and ran the ERP validation with stakeholders. So each step added something, even without the title: mentoring, ownership, standards and stakeholders.

That's what let me step into the lead role at JPMorgan, leading four engineers while still building the core pieces myself. My next goal is going deeper into platform architecture."

**Extra closer (optional):** "What I like about leading is that I still get to build. I don't want to move fully into management; I want to be the person who designs the platform and helps the team deliver it."

---

## 10. Tell me about a difficult professional decision you had to make. What factors did you consider, and what was the outcome?

"At JPMorgan, the business wanted reconciliation in real time, and there was a lot of pressure to just say yes. I looked at three things. First, correctness: postings can legitimately show up hours later, so you can't call a payment missing until the business date closes. Second, the analysts: real-time matching would've buried them in false exceptions. And third, where real time would actually help.

So I recommended keeping reconciliation batch, and I backed it up with real examples, payments that looked missing at 3 p.m. and matched by close. Then I suggested putting real time where it actually adds value, a separate streaming lane for the fraud investigators. Finance and the product owner agreed.

Finance kept a clean exception queue, fraud got activity in near real time, and the decision stuck. Honestly, the hard part wasn't the tech. It was saying no with evidence and offering something better."

**Extra closer (optional):** "I'm not against real time, I just think it should be used where it actually matters. In this case that was fraud, not reconciliation, and both teams ended up better off."

> **If they ask what if they'd insisted:** "I'd have made the trade-off visible: real-time status, but with 'pending' as the default label until close, so analysts aren't chasing false exceptions. But the evidence made that unnecessary."

---

## 11. Walk me through your problem-solving approach when dealing with a complex or unfamiliar issue at work.

"I usually go through five steps. First, reproduce it and figure out the impact: who's affected and by when. Second, narrow it down with data: which feed, which business date, which step. Third, find the actual root cause, not just the symptom. Fourth, fix it safely. Our reruns are idempotent, so I can reload a day without double-counting. And fifth, make sure it doesn't come back: add a check and update the runbook. If it's unfamiliar, I add a step up front: find whoever knows that system, and build a small test to prove what's going on before I change anything.

For example, one morning exceptions spiked. The impact was finance's queue, so the gate held the publish. I narrowed it to late-evening postings, all one day off. The root cause was an upstream change to the GL cutoff. I reloaded that business date once the extract was fixed, then added a business-date check at landing, so now it's caught before reconciliation runs."

**Closing statement:** "For me, a fix isn't really done until there's a check that catches it next time. Otherwise you're just waiting for the same problem to come back."

---

# Career Goals and Motivation

---

## 12. What is motivating you to explore new career opportunities at this stage of your career?

"The program I've been leading at JPMorgan has reached its goals. The reconciliation platform is live, finance is using it every day, and I'm wrapping up knowledge transfer and documentation now, so the timing works out well. I can start from early January, Monday the 4th.

For my next contract, I'm looking for the same kind of work I do best: building Azure Databricks platforms, ideally somewhere regulated where data quality really matters and people depend on the numbers."

**Closing statement:** "I like finishing a project properly and handing it over clean, and then taking what I learned to a new problem."

> **If they ask why contract work:** "Contracts let me go deep on one platform, deliver it, and move to the next challenge. Over the last few years that's given me experience across Azure, AWS and GCP that I wouldn't have gotten in one place."

---

## 13. What aspects of your work do you find most exciting and rewarding?

"Making numbers people can actually trust. My favorite moment on a project is when a team stops checking spreadsheets by hand because the pipeline proves the answer for them, and every number traces back to where it came from. At JPMorgan, that was finance going from matching three systems manually to just working the real exceptions each morning.

The other part I really enjoy is watching people grow. Seeing the junior engineers on my team go from following runbooks to owning their own feeds was as rewarding as any technical work."

**Closing statement:** "So it's really two things: data people can rely on, and a team that can run without me."

---

## 14. What interests you most about this particular role, and how does it align with your career aspirations?

"It's really close to what I do best: [Azure Databricks, medallion pipelines, CI/CD]. And [one specific thing from the job description: the migration, the streaming work, building the platform from scratch] is exactly the kind of problem I like to own.

It also lines up with where I'm heading. I want to keep designing and leading data platforms, but stay hands-on, and this role looks like it has both."

**Closing statement:** "Honestly, it reads like the next logical step from what I've been doing at JPMorgan."

> **Before the interview:** fill in the brackets from the job description. Pick one thing they'll actually care about, not a list.

---

## 15. Tell me about a time when you missed a deadline. What contributed to it, how did you communicate it, and what did you do differently afterward?

"At Lilly, I was building a new set of quality reporting models for one of the plant teams, and we missed the date by about a week. What happened was that I needed access to a new source system, and in a GMP environment, access to validated systems goes through a formal approval. I requested it, but I assumed it would take a few days, and it took closer to two weeks.

As soon as it was clear it wouldn't land in time, I told the team lead and the plant stakeholders, gave them a new date, and in the meantime built and tested everything I could against sample data, so once access came through it was mostly just pointing it at the real source.

Since then, access requests are the very first thing I do on any new feed, before design even starts, because that's the part you can't speed up later."

**Closing statement:** "I'd much rather have that conversation two weeks out than two days out, and starting the slow parts first means I rarely have to."

---

## 16. Where do you see yourself professionally in the next five years, and what are you doing to get there?

"Deeper into data platform architecture: designing and leading lakehouse platforms, probably still in regulated industries like finance and pharma, because that's where getting the data right matters most.

For the next couple of years, though, I want to stay hands-on through contract work, where I'm actually building and delivering. To keep growing, I'm staying current with the Databricks platform, things like liquid clustering and the Lakeflow tools, and I'm building a portfolio project on Azure that covers streaming and data quality end to end."

**Closing statement:** "I don't want to move away from the code. I want to be the person who designs the platform and still helps build it."

---

## 17. When was the last time you took a significant professional risk? What influenced your decision, and what was the outcome?

"At JPMorgan, I pushed for a different design for the reconciliation table than the team expected. The simpler option was a daily snapshot. I proposed one row per payment that fills in as the posting and ledger entry arrive. What drove it was that timing differences were causing most of our false exceptions, and a daily snapshot would have flagged the same pending payment again every single day.

It meant more design work up front and a review with the architect, so if it hadn't worked, we'd have lost time early in the project. But it paid off. It handled timing differences naturally, cut down the false exceptions, and it's still the core of the platform."

**Closing statement:** "I'm comfortable taking a risk like that when I can back it up. I tested the idea on real data before asking anyone to commit to it."

---

# Communication and Collaboration

---

## 18. How do you deliver constructive feedback to your colleagues, and how do you respond when someone provides critical feedback about your work?

"When I'm giving it, I keep it private and specific, and I always explain the why with an example. For instance, if someone used an append where we needed a MERGE, I'll walk through what happens on a rerun, so it sticks as a pattern and not just a correction. In code reviews I focus on correctness first, not style, so the feedback is about things that actually matter.

When I'm getting it, I try to just listen first, ask for an example so I understand it, and say thanks. If they're right, I change it and say so openly, even in front of the team."

**Closing statement:** "If people see me take feedback well, they're a lot more comfortable giving it, and that makes the whole team better."

---

## 19. Can you share an example of collaborating with colleagues from diverse cultural, professional, or technical backgrounds to achieve a common goal?

"At JPMorgan it was a real mix. I had onshore and offshore engineers, plus finance analysts, risk SMEs and the source-system teams. Everyone had different priorities, different vocabulary and different time zones.

What helped most was the data contract. It became our shared language: keys, timing, tolerances and the business date, written down so everyone meant the same thing. Written handoff notes covered the time zones, so the offshore team never waited overnight for an answer. And with finance, I'd translate technical issues into their terms, like 'pending until close' instead of pipeline jargon. That's how we got to an automated reconciliation that finance actually signed off on."

**Closing statement:** "Most collaboration problems come down to people using the same words to mean different things, so I try to get that written down early."

---

## 20. How do you establish trust and build rapport with team members when joining a new organization?

"Honestly, I listen first. In the first few weeks, I'll meet people one-on-one, learn how things work and why they work that way, and I try not to change anything before I understand it. Coming in as a contractor especially, people want to know you respect what they've already built.

Then I build trust with small, reliable wins: fix something that's been bugging the team, do what I say I'll do, and give people credit publicly. After that it's the everyday stuff, like keeping stand-ups short, pairing on hard problems, and leaving good handoff notes so nobody's waiting on me."

**Closing statement:** "Trust mostly comes from being consistent. If I say something will be done Thursday, it's done Thursday."

---

## 21. How do you actively contribute to maintaining a positive, collaborative, and productive team environment?

"A few things. When something breaks, we do blameless reviews, so we fix the process, not the person. I keep our standards written down, so nobody has to guess what 'done' means. And I ask questions openly myself, even basic ones, so others feel comfortable doing the same.

I also make sure good work gets seen. When someone on the team builds something, I mention it by name in front of stakeholders. And I try to protect the team's focus time by keeping meetings short and only inviting people who actually need to be there."

**Closing statement:** "People do their best work when they're not worried about being blamed, so I try to make it safe to raise problems early."

---

## 22. How would you handle a situation where a developer on your team consistently underperforms despite receiving guidance and support?

"First I'd want to really understand why. Is it a skill gap, unclear expectations, or something going on personally? The fix is different for each.

If guidance hasn't worked, I'd put clear expectations in writing, with specific goals and a timeline, break their work into smaller pieces with check-ins, and pair with them on the next task so I can see where they're getting stuck. I'd also check whether our runbooks or specs are part of the problem, because sometimes the gap is in the documentation, not the person.

If it still doesn't improve, I'd bring in the manager, and on a contract, the vendor or partner too, so it's handled fairly and documented."

**Closing statement:** "I want to give someone a real chance to improve, but I also owe it to the rest of the team not to let it drag on."

---

# Project-Based Questions

Question 23 asks about each experience: roles, challenges, impact, team, day to day, hands-on vs leadership, and ownership. Question 24 challenges your technical decisions; the "why this over that" answers are in Followups_and_Tradeoffs.txt.

---

## JPMorgan Chase: Lead Data Engineer (Azure, Jul 2024 – present)

**Roles and responsibilities**

"I'm the lead on the reconciliation data platform. I own it end to end, from the first conversation with a source team all the way to production support, within the architect's guardrails. That covers the data contracts, the architecture, the reconciliation engine, Spark and Delta tuning, Unity Catalog governance, CI/CD and cutovers. And I lead four data engineers. The underlying Azure infrastructure, things like networking and the Databricks workspace, was owned by our platform engineers."

**Architecture in one breath**

"It's a medallion lakehouse on Azure. ADF lands the data in ADLS, Databricks with Delta Live Tables builds bronze and silver, my reconciliation engine and the gold marts run as notebook tasks, and gold is published to Synapse for Power BI. There's also a separate Event Hubs streaming lane for fraud investigators. Batch gives finance the certified numbers, and streaming gives investigators near real-time activity."

**Key challenges**

"Three, really. It was brownfield, so finance relied on the old numbers every morning, and we had to run old and new in parallel and only switch after sign-off. Then correctness: most mismatches weren't real errors, they were timing, like business dates and late or split postings, so getting pending versus unmatched right mattered a lot. And it's regulated, SOX and PCI, so every step had to be rerunnable and provable."

**Complex problem and business impact**

"The reconciliation engine and the performance tuning, which were both my own builds. Analysts went from matching three systems by hand to working only the real exceptions, and each one traces back to source. And the main batch went from four and a half hours to under two and a half, with about 30 percent less compute, so it fits inside finance's morning window with room for a rerun."

**Team size and structure**

"About nine. Me as the lead, four data engineers, two on-shore and two offshore, with a mid-level and a junior on each side. Then a BI developer, a QA analyst, a product owner and an architect."

**Day to day and stakeholders**

"First thing, I check that last night's run published: feed arrivals, any gate holds, the Synapse load and exception volume. Then a quick stand-up, and most of the day is design, PR reviews and my own coding. I wrap up with handoff notes for offshore. Weekly, there's a sync with finance and risk on match rules and exceptions, sprint planning with the product owner and architect, and a release-readiness review before anything goes to production."

**Hands-on versus leadership**

"About 60 percent hands-on and 40 percent leading."

**Ownership and decision-making**

"I decide how things get built and lead the team building them. The product owner decides priorities, and the architect sets the enterprise guardrails and signs off on major designs. I built the reconciliation engine and the tuning myself, I designed the DLT pattern and built the core pipelines, and the engineers onboarded feeds on it. I contributed to the Fabric POC, the RAG data prep and the AKS setup, but I didn't own those."

**Closing statement:** "It's the project where I grew the most, both technically and as a lead, because I owned the outcome, not just the code."

---

## Eli Lilly: Senior AWS Data Engineer (Jan 2022 – Jun 2024)

**Roles and responsibilities**

"I was a senior hands-on engineer on the AWS lakehouse behind manufacturing, supply and quality reporting, under GMP and Part 11. I built manifest-gated ingestion with Step Functions, Glue and EMR writing Iceberg tables, and dbt models on Redshift. I also owned getting the platform ready for the company's ERP modernization."

**Architecture in one breath**

"An Iceberg lakehouse on S3 with Redshift as the warehouse. Sources dropped files plus a manifest, the manifest triggered Step Functions, Glue handled most jobs and EMR the heavy ones, silver lived in Iceberg with full history, and dbt built the curated models in Redshift for QuickSight. It was batch only, on purpose, because release decisions needed complete data by 6 a.m., not speed."

**Key challenges**

"Late or partial feeds breaking everything downstream, and keeping history continuous while the ERP keys were changing underneath us."

**Complex problem and business impact**

"The manifest gate and the ERP crosswalk. Release-review prep went from about two days of spreadsheet work to ready by 6 a.m., and the platform ran about 35 percent faster at about 20 percent lower cost."

**Team size and structure**

"About eight. Four data engineers including me, a data scientist, a QA and validation analyst, a product owner and an architect."

**Day to day and stakeholders**

"Ops dashboards first thing, then stand-up, then building and reviewing PRs, and I was on call for P1 issues. Weekly, I'd sync with stakeholders on contracts and keys, sit in on ERP cutover reviews, and do release approvals with QA."

**Hands-on versus leadership**

"About 80 percent hands-on, and 20 percent design, standards and stakeholder work. No people management there."

**Ownership and decision-making**

"I owned the ingestion and release standards, the reusable ingestion templates and the ERP readiness work, and I gave design input within the architect's standards. I didn't run the ERP program itself, just the data platform's side of it."

**Closing statement:** "Lilly is where I learned how much discipline regulated data needs, and that carried straight into JPMorgan."

---

## Allstate: Senior Data Engineer (GCP, Oct 2019 – Dec 2021)

**Roles and responsibilities**

"Claims, policy and billing analytics on GCP. I built Dataproc PySpark jobs for claim history and the MDM golden keys, BigQuery marts feeding Tableau, Composer for orchestration, and a Pub/Sub and Dataflow lane for claim intake. And I owned the migration of 25-plus legacy claims reports."

**Architecture in one breath**

"A medallion setup on GCP, but lake plus warehouse, not a lakehouse. Partner files came through an existing AWS exchange, raw files landed in Cloud Storage, Dataproc cleaned and matched them, and BigQuery held the curated and gold layers for Tableau. A Pub/Sub and Dataflow lane gave claim intake near real-time visibility, and the nightly batch reconciled it into the official claim record."

**Key challenges**

"Migrating those reports without breaking numbers the actuaries relied on, and the same policyholder showing up as several different customers across systems."

**Complex problem and business impact**

"The MDM match-and-merge gave every customer one golden key, so claims and billing finally lined up. And the BigQuery layout work, partitioning, clustering and aggregates, took recurring queries from about 18 seconds to under 6."

**Team size and structure**

"About seven. Four data engineers including me, a BI or Tableau developer, a QA analyst and a product manager."

**Day to day and stakeholders**

"Stand-up, triaging any failures, PR reviews, and during the migration, a lot of side-by-side validation sessions with the claims and actuarial teams."

**Hands-on versus leadership**

"About 85 percent hands-on, and 15 percent owning the migration cutovers and agreeing KPIs with the actuaries."

**Ownership and decision-making**

"I owned the migration and cutovers for the 25-plus reports, and I set the landing and quality-rule standards the other engineers followed. Platform architecture and team leadership weren't mine there."

**Closing statement:** "Allstate taught me that a migration isn't done when the new system works. It's done when the business trusts it more than the old one."

---

## Volkswagen: Data Engineer (Azure, Jul 2017 – Sep 2019)

"Azure data engineering for plant and quality reporting. ADF pipelines, Databricks jobs and dimensional models in Azure SQL Data Warehouse, with Azure DevOps for CI/CD. It was a lake plus warehouse setup, mostly batch. I got the morning plant batch down from three and a half hours to under two, and that's where I started mentoring offshore and junior engineers. It was a team of about six, and I was mostly hands-on."

**Closing statement:** "It's where I got my Azure foundation, which made JPMorgan feel familiar later."

---

## JetBlue: ETL / Big Data Engineer (on-prem Hadoop, Dec 2015 – Jun 2017)

"That was the on-prem Hadoop era: HDFS and Hive as the lake, Teradata as the warehouse, and Informatica for ETL. My job was keeping the daily and hourly loads complete before reporting, catching missing partitions and late files first. It was a small team of about five, fully hands-on, and all batch."

**Closing statement:** "It's where I learned the fundamentals I still use everywhere: incremental loads, partitioning and reconciliation."

---

## 24. Challenging your technical decisions

Use Followups_and_Tradeoffs.txt. The shape of every answer is: what you chose, the main reason, and when the other option would win.

**Quick lines for the most common challenges:**

> **Why DLT for bronze and silver but notebooks for gold?** "Bronze and silver are the same job for every feed, so declaring it once gives consistency and built-in quality checks. Reconciliation is procedural business logic with precise writes, so it needed the control of notebooks."

> **Why batch reconciliation and not real time?** "A payment can't be called missing until the business date closes, so real time would have flooded analysts with false exceptions. Real time went where it actually helped, the fraud lane."

> **Why Synapse and not Databricks SQL?** "Synapse was already the reporting layer, with finance's security model and Power BI on it. Moving mid-program meant re-validating SOX controls. Databricks SQL is the natural next step."

> **Why Iceberg at Lilly?** "Glue, EMR and Athena all read it, and it gave us history and schema evolution without rewrites. Lilly didn't run Databricks, so Delta wasn't the natural fit."

> **Why Glue and EMR both?** "Glue for the many short, event-driven jobs, because it starts fast and bills per second. EMR for the heavy backfills, where we needed control over the cluster and spot pricing."

> **Would you make the same decisions today?** "Mostly yes. The main things I'd revisit are liquid clustering instead of Z-ORDER for new tables, and serving gold straight from the lake with Databricks SQL instead of copying to Synapse."

---

# Agile

---

## 25. Walk me through the Agile process followed in your most recent project.

"At JPMorgan we ran Scrum in two-week sprints. I run the daily stand-up, about 15 minutes, with blockers first, then SLAs and the offshore handoff. At sprint planning I work with the product owner and architect to break epics into stories, and mid-sprint we refine and size the next batch.

At the end of the sprint we demo to finance and risk, then do a retro, and I turn the action items into team standards so they actually stick. And before anything goes to production, I run a release-readiness review: tests passed, approval recorded and rollback notes ready. In a SOX environment, that's our audit evidence."

**Closing statement:** "The process itself is pretty standard. What made it work for us was keeping it tied to the business, so finance saw progress every two weeks instead of waiting for a big reveal."

---

## 26. What Agile ceremonies did you participate in, and what was your contribution to each?

"Pretty much all of them, and I had a different role in each. Stand-up, I run. Sprint planning, I do with the product owner and architect, mostly breaking epics into stories the team can actually deliver. In refinement, I help size and split stories and write the acceptance criteria.

In the sprint review, I demo new feeds and exception dashboards to finance and risk, together with our BI developer. In retros, I make sure the action items turn into real changes, not just notes. And release readiness before anything ships is basically my gate."

**Closing statement:** "For me, the retro matters most. If the same problem comes up twice, it should already be a standard by the third sprint."

---

## 27. How long were your sprints, and how did your team determine sprint capacity?

"Two weeks. For capacity, we'd look at how many days each person actually had that sprint, minus time off and on-call, and then sanity-check it against our recent velocity. If someone was going to be on call that sprint, we planned them lighter, because production support always eats into the week."

**Closing statement:** "I'd rather commit to a bit less and deliver it than overcommit and carry stories over every sprint."

---

## 28. How did your team estimate user stories? Did you use story points or hours?

"Story points, on a Fibonacci scale. We'd estimate together as a team by comparing with stories we'd done before, so a new feed onboarding might be similar to the last one. Data work has a lot of hidden risk, like surprises in the source data, so if a story involved a source we didn't know well, we'd do a short spike first to explore it, then estimate."

**Closing statement:** "The spike is what kept our estimates honest. It's a lot easier to size something once you've actually looked at the data."

---

## 29. How did you collaborate with the Product Owner, Scrum Master, and other stakeholders?

"The product owner set the priorities, and I worked closely with them and the architect on breaking epics into stories and writing acceptance criteria. Finance and risk came to sprint reviews, and I also met with them weekly on match rules and exceptions, so there were no surprises at the demo."

**Closing statement:** "Each role had a clear job. The product owner decided what, the architect set the guardrails, and I owned how it got built."

> **If there was no dedicated Scrum Master:** "We didn't have a dedicated Scrum Master, so the product owner and I split that role between us. I ran stand-up and retros, and they ran planning and the backlog."

---

## 30. What was your team's Definition of Ready and Definition of Done?

"For Ready, a story needed clear acceptance criteria, the data contract or source access sorted out, dependencies known, and a size. If we didn't have access to the source yet, it wasn't ready, no matter how simple it looked.

For Done, the PR had to be reviewed by someone other than the author, tests passing, data-quality checks in place, deployed through test with smoke checks, and the runbook updated."

**Closing statement:** "The runbook being part of Done made a big difference. Nobody gets paged at 2 a.m. for something that was never documented."

---

## 31. How frequently did your team release features to production?

"It depended a bit on the type of change. A new feed, a bug fix and a hotfix all moved a little differently. But normal feature work usually went out at the end of each two-week sprint, after a release-readiness review and a recorded approval. Urgent fixes went through the same gates, just faster, so nothing reached production without that approval trail."

**Closing statement:** "In a regulated environment, a steady, predictable rhythm is worth more than speed. Finance knew when changes were coming, and audit could see every one."

---

## 32. How did you communicate blockers and manage dependencies across teams?

"Inside the team, blockers came up in stand-up the same day, and if something was blocking offshore, I'd make sure it was answered before their day started. For dependencies on other teams, like a source system change, I'd reach out to that team's lead early, track it as a linked Jira item, and give the product owner a heads-up if it was going to put the sprint at risk."

**Closing statement:** "The earlier a dependency is visible, the cheaper it is to deal with. Most of my job there is just not letting things sit quietly."

---

# Tricky Questions

---

## 33. Your strongest developer consistently delivers results but negatively impacts team morale. How would you handle it?

"I'd talk to them one-on-one and be specific, not vague. Their results really matter, and I'd say that, but how they work with people is part of the job too. I'd give real examples of the impact, like people avoiding them in reviews, set clear expectations, and follow up in a couple of weeks to see if it's changed. If it doesn't improve, it becomes a performance conversation like any other."

**Closing statement:** "Great output doesn't make it okay to bring the team down, because in the long run one person can't carry what a whole team delivers."

---

## 34. You discover a critical issue just before production release, but fixing it would delay an important business commitment. What would you do?

"I wouldn't ship something I know is critically broken, especially with financial data. I'd go to the stakeholders right away with the impact and the options: push the date, release without the affected piece, or use a safe workaround if there is one. They make the business call, but with the full picture in front of them."

**Closing statement:** "A delay is uncomfortable for a day. Wrong numbers in production can cost trust for months, so I'd rather have the hard conversation now."

---

## 35. Your team performs exceptionally well when you are present but struggles whenever you are unavailable. What does this tell you about your leadership?

"Honestly, it tells me I've become a bottleneck. I'd fix it with better runbooks, spreading ownership of feeds around the team, and letting people make more of the day-to-day decisions themselves. That's actually what I did at JPMorgan with the junior engineers, moving them from following runbooks to owning feeds end to end."

**Closing statement:** "A good lead should become less necessary over time, not more. If the team can't run without me, I haven't done my job."

---

## 36. You inherit a team that has lost confidence in leadership. How would you rebuild trust?

"I'd start by listening, one-on-one, to find out what actually went wrong, without getting defensive about it. Then I'd just be consistent: do what I say I'll do, explain why I'm making decisions, give credit publicly, and fix a few small things quickly so people can see things are actually changing."

**Closing statement:** "Trust comes back slowly, through small promises kept, not through one big speech."

---

## 37. A high-performing developer refuses to mentor junior team members, arguing that it affects their productivity. How would you handle it?

"I'd take the concern seriously, because they're right that it costs time. But I'd explain that helping others grow is part of being senior, and then make it manageable: short, time-boxed pairing sessions, counting mentoring in their goals and workload, and giving them credit for it. And I'd point out it helps them too, because once the juniors can own feeds, that's work off their plate."

**Closing statement:** "Mentoring feels slower at first, but it's what lets a team scale beyond one strong person."

---

## 39. A client repeatedly changes requirements but refuses to adjust the delivery timeline. How would you manage the situation?

"I'd make the trade-off visible. Every change gets assessed for impact on scope, time and testing, and if the date really can't move, something else has to come out. The client gets to choose what matters most, but it's written down, so expectations stay realistic and nobody's surprised at delivery."

**Closing statement:** "I'm not trying to say no to changes. I just want everyone to see what each change costs before we agree to it."

---

## 40. You discover a production issue caused by code you approved during a review. How would you take responsibility?

"I'd own it. I approved it, so part of that miss is mine, and I'd say so. I'd fix the issue first, then run a blameless review on how it got through, and improve the process, maybe a test or a review checklist item that would have caught it."

**Closing statement:** "If the reviewer doesn't own their part, reviews turn into a rubber stamp, so I hold myself to that first."

---

## 41. Your team fails to deliver because of an external dependency. Would you still consider yourself accountable?

"Yes, for how we handled it. Did we spot the risk early? Did we have a fallback? Did we tell people in time? Even if the other team caused the delay, those parts were ours. Next time, I'd track that dependency earlier and have a backup plan ready."

**Closing statement:** "I can't control another team, but I can control how early we see the risk and how well we communicate it."

---

## 42. A colleague asks you to approve a pull request without reviewing it because of an urgent deadline. How would you respond?

"I wouldn't just approve it, especially somewhere regulated, where my approval is literally audit evidence. But I wouldn't block them either. I'd offer to do a quick, focused review of the risky parts right then, so they can make the deadline and the review still means something."

**Closing statement:** "I want to help them hit the deadline. I just won't put my name on something I haven't looked at."

---

## 43. Tell me about a time when you had to unlearn something to become more effective.

"Doing everything myself. As a senior engineer, if something broke, I just fixed it, and that was part of why I was good at the job. When I became a lead at JPMorgan, I had to step back and coach instead, so the team could own their feeds instead of depending on me. It felt slower at first, but the team actually got faster once I stopped being the fix for everything."

**Closing statement:** "The hardest part was letting someone else take longer on something I could do quickly, but that's how people grow."

---

## 44. What is a professional weakness that has previously benefited you but could become a problem in a leadership role?

"I'm very hands-on. That's helped me solve a lot of hard technical problems, but as a lead it can turn me into a bottleneck if I'm not careful. So I'm deliberate about delegating, and I keep my own coding to the pieces where I add the most, like the reconciliation engine and the performance tuning at JPMorgan."

**Closing statement:** "I still love building. I've just learned to pick the pieces where my time matters most."

---

## 45. Management asks you to reduce testing efforts to meet a release deadline. Where would you draw the line?

"I'm okay cutting scope or pushing back some non-critical tests, like cosmetic checks. But not the ones that protect correctness: reconciliation checks, regression tests on the financial logic, and the quality gates. I'd explain the risk in plain business terms, what could go wrong and who would see it, and offer to cut features instead of those tests."

**Closing statement:** "I'd rather ship less that's right than more that might be wrong, especially when people make decisions on those numbers."

---

# Basic Tools and Software Engineering

---

## REST APIs, HTTP methods, status codes and authentication

"REST APIs are how systems exchange data over HTTP. GET reads, POST creates, PUT or PATCH updates, and DELETE removes. The status code tells you what happened: 200s are success, 400s mean the request was wrong, like 401 for auth or 404 for not found, and 500s mean the server failed. For auth, it's usually OAuth tokens, API keys, or managed identity in Azure. When I pull from an API, I page through the results, back off if I get rate limited with a 429, save the raw JSON first, and load it incrementally."

**Closing statement:** "I always land the raw response before transforming it, so if something looks off later, I can see exactly what the API sent."

---

## API testing and debugging with Postman

"I use Postman to send requests and see what comes back. I keep requests in collections, with environment variables for dev, test and prod, and add simple checks on the status code and key fields. When something's off, I check the request, headers, auth token and response body, and then the service logs."

**Closing statement:** "Most API issues turn out to be auth or a bad parameter, so I check those first."

---

## Git: branching, merging and conflict resolution

"Feature branch off main, open a pull request, get it reviewed with the automated checks passing, then merge. If there's a conflict, I pull the latest main, sort out the conflicting lines, rerun the tests and push. And pretty much everything lives in Git: notebooks, pipeline definitions, ADF JSON, config and SQL."

**Closing statement:** "Small, frequent PRs make conflicts rare and reviews actually useful."

---

## AI coding assistants: usage and validating generated code

"I use them for boilerplate, tests and quick explanations, and they save real time. But I treat what they give me like code from a junior engineer: I read it, test it, check it against our standards and the data contract, and it goes through a PR like anything else. I never merge it unreviewed, and I don't paste sensitive data into it."

**Closing statement:** "AI writes code fast, but I still own what goes into production."

---

## SDLC

"Planning, requirements, design, development, testing, deployment and maintenance. In practice we ran it in two-week sprints: data contracts and requirements up front, design reviewed with the architect, code through PRs and CI, testing in lower environments, deployment with recorded approvals, and then production support with runbooks."

**Closing statement:** "The phases are the same everywhere. What changes is how fast you cycle through them, and for us that was every two weeks."

---

## CI/CD pipelines and deployment

"Everything's in Git. A pull request needs a reviewer other than the author, and the unit and regression tests run automatically. Then it deploys through dev, test and prod with environment parameters, we run smoke checks on a sample business date, and production needs a recorded approval, which is our SOX evidence. Every release has rollback notes too."

**Closing statement:** "If deploying is scary, something's wrong with the process. A good pipeline makes releases boring."

---

## Debugging, troubleshooting, logging and monitoring

"First I reproduce it and figure out who's affected. Then I go through the logs, the job history and the Spark UI, narrow down which step failed and what data caused it, and fix the actual cause. After that, I add a check or an alert so we catch it sooner next time. For monitoring, pipeline health comes from job and SLA alerts, and data health from a data-quality dashboard I check every morning."

**Closing statement:** "The goal is to know something's broken before finance does."

---

## Unit testing, integration testing and code coverage

"Unit tests check one piece of logic on a small set of handmade data, and they run in CI with pytest and PySpark. Integration tests run the pieces together in a test environment, like a sample feed all the way from landing through to gold, and check counts, totals and edge cases like late postings. For coverage, I focus on what matters: reconciliation labeling, dedupe and the SCD2 history logic get tested on every branch."

**Closing statement:** "I'd rather have strong coverage on the logic that moves money than chase a percentage on glue code."

---

## Code review practices and coding standards

"Every change goes through a PR, someone other than the author reviews it, and the automated checks run first. When I review, I look at correctness first, so keys, joins, rerun safety and nulls, then readability, then style. And I explain the why with an example. Our standards were written down: naming, audit columns, idempotent writes, no secrets in code, tests for business logic and a runbook update. Linters handle the style side automatically."

**Closing statement:** "A good code review teaches something. A great one prevents the next incident."

---

## Basic software security principles

"Least privilege everywhere: access through groups, a separate service principal for each production job, and no personal access in prod. No secrets in code or Git, so managed identities and Key Vault. Sensitive data gets masked or tokenized, everything's encrypted in transit and at rest, and access is logged. I also validate inputs at the boundary, like schema checks on incoming files, and keep libraries patched."

**Closing statement:** "Give every job exactly the access it needs and nothing more, so one bug can't touch everything."

---

## Design patterns and software engineering principles

"In data engineering, the ones I use most are idempotent writes, so running something twice gives the same result; config over code, so a new feed is just a config entry; separation of concerns, where bronze, silver and gold each have one job; and fail fast, so a missing parameter or a broken schema stops the run early. More generally, DRY, so you fix something once and every feed gets the fix, and KISS, keep it simple. Plus patterns like strategy, where each load type gets its own method, like the Switch on load type in our ADF pipeline."

**Closing statement:** "Simple, rerunnable and well-documented beats clever every time, especially when someone else has to support it."
