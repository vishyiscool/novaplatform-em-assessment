# Engineering Manager Take-Home: NovaPlatform Financial, Policy Servicing Platform

Written pack for tasks 1 to 7. The AI Working Journal (task 8) is in `AI_WORKING_JOURNAL.md`.

## Assumptions and how I'd verify them in the first two weeks

| # | Assumption | Check in weeks 1-2 |
|---|---|---|
| A1 | We are around week 3 of a 12-week quarter. The GDPR deadline (12 weeks) therefore lands at about the end of the quarter, and week 8 is roughly five weeks away. | Get the exact dates from the Director. Get the GDPR deadline confirmed in writing by Compliance and the Data Protection Officer (DPO). |
| A2 | All 16 engineers are fully allocated, with no spare capacity for new work. | Sit with each squad, map who is on what, compare with the ticket board. |
| A3 | Last month's incident review was not completed properly, so there is no agreed root cause. | Ask for the review. If it doesn't exist, I run one this week (task 5). |
| A4 | The next monthly release is close, probably within days. | Look at the release calendar on day one. If it is close, that release comes first (see task 5). |
| A5 | Knowledge is concentrated in the six permanent engineers (two per squad). Ten of the 16 are contractors or from the outsourcing partner. | Ask each squad who understands the release steps, the ETL and the gateway configs, and check contract end dates. Once the Cyber and AI CoE has approved a tool, use it on code and documents only to draft a knowledge map. Each squad signs off its own part, because commit history shows who touched the code, not who understands it. |
| A6 | The identity provider has a sandbox and documentation, but nobody has used them. | Get the contract, sandbox access and SLA. Have one engineer make a real test call in week 1, using synthetic test data (a normal renewal, a locked account, several policies, a failed login) and never real customer data. |
| A7 | Squads have a senior engineer or lead who can own a dependency. The brief doesn't say. | Ask the Director who owns what, and for a primary and a secondary owner for each critical item. Until I know, I write roles, not invented names. |
| A8 | Customers can still renew through the existing channel, so a slip costs effort and experience, not the ability to renew. | Ask Product how renewals work today (channel, manual effort, volumes, peak dates, lapse rate) and what a workaround would cost if the journey is late, such as assisted renewals or a grace period. |
| A9 | Teams track work with timestamps (status history, sprints). Nobody has agreed what "productivity" means. | Sample about 20 recently completed items in the tracker and check that start and finish dates exist and are trustworthy. If they aren't, fall back to source-control and release history. Agree a definition of the 25% with the Director before promising anything. |
| A10 | The company has no clear AI policy covering contractors and the outsourcing partner. | Ask the Cyber and AI Centre of Excellence (CoE) what is approved. Read the contractor and partner agreements for data and IP clauses. |
| A11 | GDPR approvals sit with the DPO or privacy office and Legal, with the Cyber and AI CoE reviewing data handling. The brief doesn't name anyone. | Ask the Director and Compliance who signs off, and in what order, in week 1. Settle the prerequisites too: the exact scope and response time required, where personal data sits (including the legacy ETL), how we verify requesters, and what an audit needs. |

---

## 1. Situation read: the three biggest problems

The facts I'm working from: 14 roadmap items, of which 1 is done, 4 are in flight and 9 haven't started. 16 engineers in three squads, of whom 6 are permanent, 7 are contractors and 3 are from the outsourcing partner.

**Problem 1: our releases are manual, untested and risky.**
We release once a month, by hand, with no pipeline and no automated tests. The brief says a failed release caused last month's four-hour outage; I'd confirm the technical cause rather than assume it. One detail bothers me: the build takes 60 minutes with no tests to run, so something else is slow, and adding tests will make it slower. I'd time each stage of the build to see what the hour is spent on (for example dependency downloads, a full rebuild every time, large artifacts, scans or manual steps) before designing the pipeline. This is the biggest problem because it makes every other problem harder to fix.

**Problem 2: we have promised more than the team can deliver, and two deadlines fall at the same time.**
The renewal journey is promised for week 8 but depends on an identity provider integration nobody has started. The GDPR access-request work has a legal deadline at about the end of the quarter and hasn't started either. Endorsements wait for Legal, Android waits for design, and the CFO wants a cost review. A miss on week 8 risks lost renewals, and a miss on GDPR risks regulatory trouble, so I need a scope conversation with Product in the next week or two, not in week 7.

**Problem 3: morale is low, and most of the team isn't permanent.**
People are shaken after the outage. Ten of the 16 engineers are contractors or partner staff and each squad has only two permanent people, so if one leaves, their knowledge leaves too. The 25% AI target adds pressure when people don't feel safe.

**Why this order, and what could go wrong.** I rank by importance: the release problem is first because it makes the others worse. Problem 2 is the most urgent because it has dates. I'd start both in week 1, since they don't compete for the same time: problem 2 needs a scope decision with Product by Friday, and problem 1 starts with a plan for the next release. Four risks I'd name to the Director:
- If we push for speed with no safety net, we are likely to have a second outage, and that would cost more than a late feature.
- If we add AI-written code before we have tests, we increase the risk. So every AI-assisted change gets a human review until tests and pipeline checks have earned our trust, judged by rework and defect rates over time, and changes to identity, payments and personal data always keep a human reviewer.
- If I narrow scope without agreeing the trade-offs openly with Product and the CFO, they surface late as missed commitments and erode trust in Engineering.
- If last month's outage has no agreed root cause (A3), we could repeat it in the next release without knowing why it failed, so the cause has to be settled before that release goes out.

**Where I'd focus, and who owns what.** I can't give 14 items my attention, so I'd concentrate on three and keep the rest on a clear plan.

1. **Renewal journey (item 1).** I own the scope decision and the conversations with Product and the Director. A named senior engineer in Policy Admin owns the technical build.
2. **Release safety (a first pipeline, plus a thin slice of regression tests from item 13 on the renewal and payment paths).** I own the plan, the release checklist and the next release. Platform & Integration builds the pipeline for Policy Admin's renewal code, and I protect their time: I take other requests off them for the first few weeks and tell the Director what we stop doing to make room.
3. **GDPR access-request work (item 6).** I delegate delivery to a named owner working with Compliance, with the check-ins in the table below, and I step in if a milestone slips or something blocks them. Approvals and prerequisites are in A11.

Everything else gets a decision, not my time:
- **Carries on by itself:** item 2 (about 70% done). **One escalation, then left alone:** item 5 (waiting for Legal) and Android in item 12 (waiting for design; iOS is done).
- **Paused, with a date given to the requester:** items 4, 7, 8, 9 and 14. For the CFO's cost review (14) I'd offer a light first pass. For item 9 I'd do a time-boxed baseline of search response times myself, once a test environment with synthetic data exists.
- **Next, once the first pipeline slice runs:** item 10 (tracing), because it speeds up every later incident, then item 11 (legacy ETL, three recurring incidents).

| | I own it directly | Delegated, with check-ins (daily at first, weekly once stable) |
|---|---|---|
| Decisions and messages | Week-8 scope, what we pause, messages to Product, the CFO and the Director | |
| Release safety | The plan, checklist, rollback and the next release | Building the pipeline and tests |
| Renewal journey | The stakeholder conversation | The technical build |
| GDPR | Clearing blockers | Delivery |
| Team | 1:1s, incident review, morale | Day-to-day work inside each squad |

The rule I'm applying: I hold what is cross-squad, political or about trust, and delegate what a named engineer can own end to end. I step in if a milestone slips by a week or an owner is blocked. Each focus area gets a primary and a secondary owner, ideally a permanent engineer, because ten of the 16 aren't. Delegating is about using my time where it counts, not stepping back: I'd review the renewal design myself, attend the next release and read the real pipeline and test output, and stay hands-on where the risk is high, as I did in the failed release I led (task 5).

---

## 2. Delivery risk: the renewal journey

Two messages, because the readers need different things: Product needs impact and a decision, the Director needs the cause, the options and what I need. I'm assuming I write on the Monday of week 3.

Dates used in both: **Wednesday of week 3** for the dependency facts, **Friday of week 3** for the decision with Product, **Monday of week 4** for the published re-plan. If the provider hasn't answered by Wednesday, we still decide on Friday, using what we know and the more cautious option.

### To the Head of Product

**Subject: Renewal journey: week 8 is at risk. Here is the plan, and I need a scope decision with you on Friday**

Hi [Name],

Here is where the renewal journey stands and what I'm doing about it. The journey is committed for week 8, and it depends on an identity provider integration that hasn't started. That puts week 8 at risk, and I'd like us to decide how to handle it together while we still have good options.

**What is not at risk.** My understanding is that customers can keep renewing through the current route, so nobody loses the ability to renew. A delay would cost us self-service and some extra support effort. I'd like your view of what that costs: renewal volumes, peak dates, and which customers matter most.

**What is already moving.** An engineer is testing the provider's sandbox this week with synthetic test customers and policies that mirror real renewal cases (never real customer data). Tell me which renewal types matter most and we'll build the tests around them. I'll bring you facts on Wednesday, including what we still don't know, and won't give a confidence level until I have them.

**Options for Friday.**
1. **Hold week 8 with the full journey.** Only sensible if Wednesday's facts show the integration is quick.
2. **Week 8 with a smaller first release,** for example one renewal type or customer group behind a feature flag. This is my working recommendation, and I'll confirm or change it on Friday.
3. **Move the date for the full journey.** Safest technically, later for you.

I won't recommend meeting week 8 by cutting testing or release safeguards. After last month, that would trade a date for a second outage. If we can meet before Friday, I'd welcome it.

Thanks,  
Viswanath

### To the Director of Engineering

**Subject: Renewal journey: risk to week 8, cause, and what is already in motion**

Hi [Name],

Sending this alongside my note to Product, with the engineering detail.

**Cause of the risk.** The identity provider integration is the step everything else waits on, and it hasn't started. As far as I can see it hasn't been scoped either, so the week-8 commitment rests on an estimate we haven't tested: we don't know the sandbox quality, rate limits, error behaviour or the provider's lead times.

Two things add to the risk, and both are within our control:
- **The current design proposal** puts everything into one synchronous call, which would tie the whole journey to the provider's uptime (I'm reviewing it separately).
- **No pipeline or automated tests,** so late changes get tested by hand under pressure, which is how we got the last outage.

**What is already in motion.** A Policy Admin engineer is testing the provider's sandbox with synthetic test data (a normal renewal, a locked account, several policies, a failed login), never real customer data. I'll confirm the data rules with the Cyber and AI CoE, and the same data seeds the first regression tests on the renewal path (item 13). This is a cross-squad dependency, so I'll agree a primary owner and a backup by Tuesday, and I own the recovery plan and the message to Product.

**Options.** (1) Hold week 8 with the full journey, (2) week 8 with a smaller first release, which is my working recommendation, or (3) move the date for the full journey. From an engineering view, option 2 works only if we add a small set of automated tests on the renewal path, and I wouldn't drop that to hold the date.

**What I need from you.** (1) The provider's technical contact and sandbox access by Wednesday of week 3. (2) Your backing for Friday's scope conversation. (3) Agreement that I can protect a small group of engineers from other work for three weeks, and that I'll tell you what gives.

Dates: facts Wednesday, decision with Product Friday, re-plan Monday of week 4. If you see this differently, I'd like to hear it today.

Thanks,  
Viswanath

---

## 3. Metrics: what I'd instrument first

The plan is to move us to an automated build and release pipeline and away from manual releases. These three measures show whether that is working, and they show where the pain is before the pipeline exists. I'd keep them at team level, never per person, because contractors and partner engineers would otherwise read them as surveillance.

| Metric | In plain words | Type |
|---|---|---|
| **Lead time at pull-request level**, split into time in review, build time and waiting for the release | How long a finished change takes to reach customers, and where the time goes | Flow (early signal) |
| **Build and test feedback time** | How long a developer waits to learn whether a change works | Leading |
| **Release stability**: hotfixes and incidents per release, and minutes of customer impact | Whether a release leaves things worse, and for how long | Lagging |

**How this relates to DORA.** These cover the same ground as the standard DORA (DevOps Research and Assessment) measures (lead time, change failure rate, time to restore), but with one release a month a failure *rate* rests on a handful of releases (three in a quarter), so it swings from 0% to 100% on a single incident, and deployment frequency is already known. So I count hotfixes and incident minutes per release and measure lead time per pull request. DORA becomes a proper benchmark once releases are frequent.

**How I'd measure it.**
- *Weeks 1-2, by hand.* Once A9 has shown which dates can be trusted, pull pull-request and release dates from source control and the tracker into a spreadsheet. List the last six months of incidents from the on-call log with start, end and cause. Record each release as it happens. Time each stage of the build.
- *The real fix, in two steps.* Within the first 30 days, an automated build and test pipeline for Policy Admin's renewal code (built by Platform & Integration), so the renewal tests run on every change. By day 60, an automated deployment with a rollback step and a smoke test. The pipeline then records these numbers itself and I retire the spreadsheet.

**How I'd use them.** The first month is baseline only, with no targets. Then I'd bring them to the retro and ask what the team makes of them. I'd also use the lead-time breakdown to test the 25% target (task 4).

---

## 4. AI-enabled engineering: the 25% target

**What I've done before.** I'm a senior manager working on engineering architecture and AI-enabled engineering transformation. I contributed to a GenAI engineering programme across about 1,654 engineers. My part was enablement, adoption, governance and cost, working with GitHub Copilot, Claude Code and Cursor. Three lessons apply here.

First, adoption isn't productivity: Claude Code usage went from 37% to 92%, but that was only the precondition, and lead time, rework and change failure mattered next. Second, cost needs managing from the start: I wrote guidance on effective model use, which helped lower model cost, and we capped usage per person, monitored it weekly and revoked overlapping Copilot and Claude licences. Third, linking usage to return is the hard part, and my work on it is still in progress.

**This team is much smaller (16 engineers, 10 of them contractors or partner staff), so I'd run it lighter:** one primary tool agreed with the Cyber and AI CoE, a pilot in Policy Admin, and clear data rules for contractors and the partner.

**My position on 25%.** It's a target to measure, not an assumed result. I'd define it with the Director (shorter end-to-end lead time and more roadmap items completed per quarter, against the baseline from task 3) and bring a range with evidence by about week 6. Much of the early gain will come from removing waiting and rework through the pipeline and tests, not faster typing, so I'd report AI's share separately.

**Status of what I'd draw on** (the delivered work is described above):

| Capability | Status | How I'd use it here |
|---|---|---|
| Usage tied to return on investment | In progress | Built gradually, and I'd say so |
| Repository and pull-request health utility: an agentic tool that ranks repositories on secure-coding practice, clean code and test coverage | Created. I've used it to review and rank 100+ hackathon repositories | **Proposed here:** a baseline read of the squads' repositories in weeks 1-2, as a triage signal and not a verdict |
| Shift-left performance agent, embedded in sprint work items to check relevant transactions while a feature is built | Created. I'm not claiming a quantified outcome | **Proposed here:** for item 9 (policy search under 500ms), once the pipeline exists |
| Production exception analysis across microservices, separating false positives from real issues, with architects reviewing every recommendation | **Ongoing, not fully deployed** | **Proposed direction** for item 10 (tracing), once it gives us the signals. Humans stay in the loop |

**Sequence**
- *Weeks 1-2, foundations (enabling work, no outcome claimed).* Agree the AI policy with the Cyber and AI CoE (approved tool, what must never go in, how contractors and the partner are covered). Begin building the first automated build-and-test pipeline, for the renewal code only. This isn't AI work. It is the safety net that AI-written code needs. Take the baseline. Write the first version of the model guide.
- *Weeks 3-10, pilot on the renewal journey, starting once the CoE has approved a tool* (Policy Admin, working on that same renewal code, 3-4 volunteers, paused items staying paused). I'd point it at work that has to happen anyway, so the outcome is delivery and not training:
  - Tests that record what the legacy renewal and payment code does today (characterisation tests, item 13), in place before the week-8 release. Outcome: a safer release.
  - Draft tests and boilerplate for the new renewal API (retries, idempotency, status checks), always human-reviewed. Outcome: less effort on the week-8 build.
  - Documentation of the legacy renewal code, signed off by the squad (as in A5), and pull-request descriptions.
  - I'd measure tests on the renewal path, pull-request-to-merge time against the baseline, and rework, with a first readout in week 6.
- *Quarter 2, widen carefully.* Roll out to other squads only where lead time and rework improved without more incidents. The other candidates in the table come only after the pilot has earned them, and their findings are signals, not verdicts.

**Keeping cost and use under control**
- **Model guide (wiki):** small, fast models for routine work, mid-range for everyday coding and tests, the most capable only for hard problems, with a list of what must never go in.
- **Caps and approval:** a budget per squad, a soft cap per person, an alert at 80%, and increases approved by me up to a limit and by the Director above it, within one working day.
- **Monitoring and reporting:** weekly review with the squads, and one page monthly for leadership (spend against budget, cost per delivered item, lead time and stability trends, data-policy near misses).
- **Return on investment, built gradually:** tag usage by task type and compare it with time saved. If someone keeps using an expensive model for basic work, I'd have a private conversation first. No league tables.
- **Reusable skills:** a shared, versioned folder of prompts and templates, each with an owner.

**Where it adds noise.** Boilerplate it gets subtly wrong, confident wrong answers about our own legacy code, and more code for reviewers to read. If review time rises, that's a warning sign and I'd track it.

**What I would not do**
- Mandate usage, or measure productivity by prompts, lines of code, tokens or "% AI-written code".
- Promise 25% before we have a baseline, or treat it as a headcount reduction.
- Let AI-written code skip review, tests or security checks, especially on the identity integration, payments or personal data.
- Put customer or policy data into AI tools (use synthetic or masked data), or allow tools the Cyber and AI CoE hasn't approved.
- Run overlapping tools or duplicate licences, or default every task to the most expensive model.
- Roll out to all three squads at once, or let autonomous agents write to production.

---

## 5. Post-incident leadership: this week

I don't yet know what this team needs, so I'd start by listening. Whatever else they tell me, they need to see someone take responsibility, that blame isn't coming, and that something concrete changes.

**I've been here before.** I led recovery from a failed release as architect and engineering manager on a risk-assessment platform. The application stayed available (Tier 2, 24-hour RTO and RPO), so this was not a platform-wide outage, but a subset of engagements in two smaller geographies was broken until we fixed the data. Production Support raised it as a P2. The release had moved content types to a new cache that was missing two of them. With one junior engineer, I diagnosed the cause, assessed the impact (about 30,000 active and 7,000 archived engagements) and led the root cause analysis. I prioritised by harm: only active engagements were hurt, so we corrected those first, ran repeat corrections every two to three days until the permanent fix was ready, and handled archived ones on demand. About 60 hours passed from the Production Support report to the data fix. I then designed the permanent fix and its release plan, and we added test-data cases for the gap that caused it. What I'd bring here: prioritise by harm, be honest about scope, close the loop with regression tests, and tell the team that a failure like this calls for a stronger safety net, not for finding who missed it.

**This week**
- **Monday, check the release calendar (A4).** If the next release is days away, it comes first: agree with the Director and Product what goes in and what is held back, add a written checklist with a rollback step, and attend it myself. If there is no agreed root cause (A3), I'd run a short session first so the checklist covers what actually failed. If the release isn't close, I'd rehearse the rollback.
- **Monday-Tuesday, listen.** 1:1s with each squad lead or senior engineer, the people closest to the failed release, and at least one contractor and one partner engineer. I'd ask what they saw and what they'd change, and say up front that I'm not looking for blame. I'd also check on the person who ran the release, because they're likely carrying the most.
- **Wednesday, a proper blameless review** if one hasn't happened (A3). Facts and hypotheses written separately, focused on what the system allowed: no tests, no rehearsal, no rollback plan, no visibility.
- **Take the accountability upward.** I tell the Director that I own the plan from here, and that I don't want individuals named in any report.
- **Thursday, one small fix we can finish in days,** chosen with the team. A release checklist with rollback, a smoke test after each release, or a rule against Friday releases.
- **Friday, a 30-minute meeting for all three squads, contractors and partner included.** What I heard (anonymised), what the review found, what we've already fixed, what's next, and what I don't know. I'd also say what I won't do: add heavy process or ask for overtime to catch up.

**The cost.** Reliability work comes out of the same 16 people as week 8 and GDPR. I'd name a small, fixed slice of capacity, say so to Product and the Director, and tell them what we'll stop doing to make room.

**A message to the team, in my own words:** "Last month's outage hit customers and it hit this team. I want us to understand what actually happened, including what made it hard to spot and fix. This isn't about who. It's about what we change. This week we'll fix one small thing, and I'll tell you what comes next and what I still don't know. If you see a risk, tell me early."

**How I'd know it's working.** People speak up in the retro, the person who ran the release can talk about it freely, and nobody has quietly started job hunting. I'd check in 1:1 at two and four weeks.

---

## 6. Design review: renewal journey API (Appendix C)

### Feedback to the engineer

Thanks for writing this down. Wanting the simplest approach is a good instinct on a team with no pipeline and no tests, and I don't want to lose that. My concern is that the endpoint ties the customer's request to five things that can each fail: the identity call, the policy lookup, the premium calculation, document generation and the email. If any one is slow or down, the customer waits or sees an error, and we may not know what happened. Did the renewal go through? Did they get the email? What if they click again?

**Specific issues**
1. **No timeouts or retries.** A slow provider ties up our threads, and under load that can take the portal down.
2. **No circuit breaker** on the identity provider, so we can't fail fast with a clear message.
3. **Document generation and email in the request path.** The customer doesn't need the PDF to finish renewing, and a down email service shouldn't fail a renewal.
4. **No idempotency.** A double-click or a dropped connection could renew twice.
5. **No visibility.** With no tracing we couldn't tell which step failed. At minimum, a correlation ID and one log line per step.

### What I'd suggest

Split it into a quick part the customer waits for and slower parts that happen behind it, all inside the existing service (no new microservices). The key move is to separate *quote* from *commit*:

- **Quote (fast, read-only, safe to retry).** Confirm the customer is who they say they are (this stays synchronous at the front door, with a short timeout and a circuit breaker). Load the policy and calculate the premium. Show the customer the price.
- **Commit (state-changing).** Save a renewal record with a `PENDING` status and an idempotency key, then return `202 Accepted` with a renewal ID. Record the premium as quoted, so the price doesn't change underneath them.
- **In the background.** A worker (a background process in the same codebase that picks up queued jobs) generates the document and updates the status. A separate step sends the email from an outbox table, with limited retries.
- **Customer side.** The portal shows "Your renewal is being confirmed" and checks `GET /renewals/{id}` for status.

**Design points to be clear about**
- A queue alone doesn't give exactly-once processing, so handlers must be idempotent and state durable. The outbox pattern helps where a database change and an event must stay in step, but it isn't needed everywhere.
- Don't retry errors that won't change, such as a rejected credential. Retry transient ones with limits, then mark the job failed and raise an alert so someone can review and replay it.
- Don't build a microservice maze. A modular service with clear module boundaries and a database-backed job table may be enough, and we can split it or move to a bigger queue later if we need to.

| Failure | What the customer sees |
|---|---|
| Identity provider down | A clear "try again shortly" message, quickly |
| Document generation fails | Renewal confirmed, document arrives later, we get alerted |
| Email service down | Renewal confirmed, email retries automatically |
| Customer double-clicks | The same renewal is returned, no duplicate |

### Questions I'd ask
What are the real timings for each step today? Does renewal take payment (item 3 is done, so the pieces may exist)? What if the policy changes between quote and confirmation? And because the identity piece probably involves Platform & Integration, I'd like us to review this together with them rather than alone.

---

## 7. Hiring: Backend Developer role brief

**Backend Developer (Permanent), Platform & Integration.** We're looking for a backend developer who has built and run production services and cares about shipping them safely. You'll join a squad of five that owns our API gateway, third-party integrations, a legacy batch ETL and observability. In your first months you'll help build the build pipeline and automated test foundations from the ground up, and work on the identity provider integration for our renewal journey. We need someone comfortable with third-party APIs and authentication standards (OAuth/OIDC), who thinks about timeouts, retries, idempotency and failure modes without being asked, and who writes tests as a matter of habit. You'll be one of two permanent engineers in a squad that also includes contractors and partner colleagues, so part of the job is documenting what you learn, mentoring and being someone others can rely on. Financial services or insurance experience is useful but not required; judgement and curiosity matter more. We'd also like you to use AI coding tools sensibly to speed up routine work, while still owning and understanding every line you ship. You'll report to the Engineering Manager.

*Note for the panel, not part of the advert. Why this squad:* it carries the ETL (three recurring incidents), the gateway sprawl, observability and the identity integration, and it has the same low permanent headcount as the others. I'd confirm this with the squads in week 1. The brief gives no tech stack, so I've kept it generic.


*How I'd assess candidates.* At my current employer I proposed and ran Hack to Hire: hands-on hackathons where candidates show coding and AI-assisted problem solving in a realistic setting, with a playbook for format, tooling and evaluation. It was adopted across India and the US, and the programme reported a 35-40% improvement in quality-hiring effectiveness. For this role I'd use a two-hour exercise on a small service with no timeouts or tests, where the candidate may use AI tools but must explain what they accepted and rejected.

---

## Supporting material: first 30 / 60 / 90 days

**30 days, understand and stabilise.** Listen in every squad, run the incident review, agree the renewal and GDPR paths, take the baseline, start the first pipeline on the renewal code, and agree the AI policy.

**60 days, improve flow.** Tests widened to the riskiest journeys, build and feedback time cut where we measured the biggest delays, pilot reviewed, pause list revisited.

**90 days, show control.** Trends in lead time and release stability, a repeatable release and rollback routine, and an honest update on the 25% target.
