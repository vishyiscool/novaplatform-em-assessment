# AI Working Journal

I used Claude to draft and revise the written pack, and I also used ChatGPT for a parallel draft that I compared against it. This journal records how I directed them, what I overrode, where they were wrong, and what is mine.

## 1. First draft

I uploaded the brief and asked Claude for a first draft of tasks 1 to 7, written in a plain voice rather than a polished one. It produced the pack, an assumptions table and a draft journal.

**What was wrong.** The draft contained numbers that sounded confident but had no basis in the brief: an estimated chance of hitting week 8, a three-day spike, a timing for the API steps and a time-to-pipeline. Claude flagged them as made up when it handed me the draft. I agreed, and they were removed or replaced as I reviewed the pack.

## 2. Direction I gave

- **The pipeline.** After reading the metrics section I told Claude I didn't understand it, and that I expected the plan to propose an automated build and release pipeline and a move away from manual releases. The section was rewritten as two stages: a manual baseline now, then the pipeline, which later records the metrics itself.
- **AI governance and cost.** I asked for a model-usage guide, usage monitoring tied to return on investment, a cap on usage with an approval step for increases, a monthly report to leadership on cost and governance, and reusable skills. All of this went into the AI section. Claude pointed out that publicly calling out individuals would feel like surveillance for a team that is mostly contractors, so we agreed on private conversations and squad-level reporting.

## 3. What came from my own experience

These parts are my work and were only worded with AI help:
- **The failed-release recovery story** in task 5. I was architect and engineering manager. The application was Tier 2 with a 24-hour RTO and RPO and stayed available, and the issue affected a subset of engagements in two smaller geographies, so it was not a platform-wide outage. Production Support detected it and raised it as a P2, with P1 considered on severity and impact. With one junior engineer I diagnosed the cause, assessed about 30,000 active and 7,000 archived engagements, led the root cause analysis and designed the permanent fix and its release plan. About 60 hours passed from the Production Support report to the data fix being delivered, and the affected engagements kept the problem until then. I prioritised active engagements because they were being harmed and handled archived ones on demand. The preventive test-data cases (carry-forward and multiple version combinations) were implemented.
- **The AI adoption and cost experience** in task 4: a GenAI engineering programme across about 1,654 engineers that I contributed to, Claude Code usage moving from 37% to 92%, work across GitHub Copilot, Claude Code and Cursor, the model-usage guidance I wrote, per-person caps with weekly monitoring, and removing overlapping licences. Linking usage to return is still work in progress, and the pack says so.
- **Agentic tools I've built.** A repository and pull-request health utility (used to review and rank 100+ hackathon repositories), a shift-left performance agent for sprint work items, and an ongoing production exception-analysis effort across microservices with architects reviewing every recommendation. In the pack these are labelled by status: created, ongoing and not fully deployed, or proposed for this team. I haven't claimed quantified outcomes for them.
- **Hack to Hire.** I proposed and ran it, wrote the playbook, and it was adopted across India and the US with Managing Director recognition. The 35-40% figure is the programme's reported improvement in quality-hiring effectiveness, and I've kept that wording. It's used in the hiring section.
- **Operating-model ideas** (decision records, protected architecture time, better documentation). I considered these and left them out of the final pack to keep it focused.
- **Coaching and interviewing.** I coach about ten lead engineers and architects and mentor interview panels on assessing AI-enabled readiness. In the pack this is reduced to the hiring note.
- **Boundaries.** I haven't used my employer's name, internal product names or change-ticket numbers. I also left out the programme's investment and return figures and a tool-adoption split, to keep commercially sensitive numbers out of an external assessment.

## 4. Where the AI was wrong, and how it was caught

### What I caught in my own review

I read the pack against what I know about this kind of role and panel, and challenged what didn't hold up:
- **Over-scoped.** Claude's first plan gave an action to 12 of the 14 roadmap items. I said the plan was targeting too much and that we should prioritise quality over quantity, and I asked where I would own work directly versus delegate. It became three focus areas and an ownership table.
- **The wrong audience.** Claude assumed AI policy questions go to Security and Legal. I told it the panel is Cyber and AI Centre of Excellence people, so the pack now refers to the CoE.
- **A broker term with no broker.** The design review said "dead-letter path", but the design has no message broker, only a database job table. I questioned it, and it now says a failed job is marked and alerted for review.
- **A contradiction in the priorities.** One sentence ranked the release problem first and then said to act on problem 2 first. I asked whether that was contradictory. It was, and it clashed with the release-first plan, so the wording now separates importance from urgency.
- **A weak link.** The exception-analysis work was tied to item 11, the legacy ETL. I asked how they were related, and the link was removed because the tools don't match.
- **Vague wording.** "Inspect the data" had no meaning, so it became a specific check: sample about 20 completed items and see whether the dates can be trusted. I also found the section 1 headings unclear and asked for plainer, more professional wording.
- **No outcome in weeks 1 to 10.** I pointed out that the AI plan produced no business result for ten weeks, and I thought four weeks of foundations was too long. The pilot was re-aimed at renewal-journey work and foundations were cut to two weeks.

### What the two-AI cross-check found

I asked Claude to act as an independent Engineering Director, review ChatGPT's draft against the brief and the rubric, and be rigorous about facts, including its own earlier work. I decided what to adopt.
- **ChatGPT's draft:** it said the case "does not establish" that the release caused the outage, but the brief says it did. It left Policy Admin out of the owners for renewals and invented named leadership roles. Its design diagram put the identity check after the queue. Its "three metrics" were about twelve.
- **Claude's own draft:** it said 8 roadmap items hadn't started (it is 9), told me to finish the iOS side of item 12 (iOS is done), and said a lot of work was in flight (only four items are). It also invented probabilities and timings.
- **Both drafts:** a "change failure rate" is almost meaningless with one release a month (three releases a quarter, so one incident swings it hugely), so the pack counts hotfixes and incident minutes per release. Claude raised this in its review, I asked it to explain the reasoning, and I decided to adopt the change.
- **In the final round,** ChatGPT's revised draft rewrote the task 5 team message to describe my own past incident, not the scenario's four-hour outage. Claude spotted this when comparing the drafts, and I decided to revert it. The draft also kept "global data fix" next to "two smaller geographies", so I had "global" removed, and my incident facts corrected how the 60 hours is measured.

## 4b. Adding my experience (a later round)

After the structure was settled I gave Claude a document summarising my professional experience (put together with ChatGPT's help) and asked it to choose the strongest examples for each task and not paste everything in. My direction was to include Hack to Hire, the repository health utility, the shift-left performance agent and the exception-analysis work, and keep completed, proposed and ongoing work clearly separate.
- **Sensitive figures.** The programme's investment and return figures may be commercially sensitive, so I decided to keep them out of an external assessment. The pack describes the programme's scale (about 1,654 engineers) and my part in it without dollar figures.
- **Internal names.** I agreed the exception-analysis work should be described generically and not by its internal platform name.
- **What it kept apart.** The scenario facts from the brief stay separate from my own examples, and the new material appears where it helps (tasks 1, 3, 4, 5 and 7) and not in every section.
- **Length.** The additions pushed the pack past 5,500 words, so I trimmed other sections to keep it from being overloaded.

## 4c. Later edits I directed

After reading the pack myself I gave Claude specific comments on the draft, and these changes came from my judgement, not from the AI:
- **Clearer wording in section 1.** I said the three problem headings didn't convey their meaning on a first read. They were rewritten in plain language, and similar abstract phrases elsewhere were simplified.
- **Fewer priorities.** I said the plan was targeting too much and that we should prioritise quality over quantity, and I asked where I'd have direct versus delegated ownership. The roadmap list was replaced with three focus areas and an ownership table. I chose to check in daily at first with delegated owners, moving to weekly once stable, and I asked for wording that shows delegation is about using my time well, not stepping back.
- **The audience.** I told Claude the panel is Cyber and AI Centre of Excellence people, not Security and Legal, so the AI policy checks now refer to the CoE.
- **GDPR approvals.** I asked who would help with GDPR approvals and prerequisites. Claude proposed the data protection officer or privacy office, Legal and the Cyber and AI CoE as approvers, plus four prerequisites to settle early. The brief names nobody, so these are written into the pack as assumptions to verify, not as facts.
- **Length and scope.** I asked Claude to be critical of my inputs and to keep the pack within what the brief asks for. Claude flagged that several of my additions were turning the assumptions table into a task list, and that AI use in week 1 conflicted with the plan to agree the AI policy first. We shortened the pack from about 6,400 to about 5,300 words by tightening the assumptions, merging overlapping sections and moving role-play and pushback answers into my private interview notes.
- **Challenges I made to the AI's suggestions.** I questioned the order of the three problems (importance versus urgency), the "lack of a root cause" risk, the wording of the focus areas, why the AI plan showed no business outcome in weeks 1 to 10, and whether the build pipeline counts as AI work. Each led to a change: the priority wording now separates importance from urgency, a root-cause risk was added, the AI pilot was re-aimed at renewal-journey work with a week-6 readout, and the foundations phase was shortened to weeks 1 to 2. In several cases Claude also pushed back on my idea before applying it (for example, it kept "human review of AI code" but added criteria for relaxing it, and it removed a weak link between the exception-analysis work and item 11).
- **Decisions I made.** I chose Policy Admin's renewal code for both the first pipeline slice and the AI pilot, with Platform & Integration building the pipeline. I removed the investment and return figures, and I decided to keep a short 30/60/90 view.

## 4d. Metrics: what I'd instrument first (task 3)

I used Claude's three metrics as a starting point and shaped them with my own questions and experience:
- **The pipeline.** I said the section should propose an automated build and release pipeline and a move away from manual releases. It became two stages: a manual baseline now, then the pipeline that records the numbers itself.
- **Vocabulary and labels.** I asked what "leading" and "lagging" mean, which led to lead time being relabelled "Flow (early signal)", because strictly it is measured after a change reaches customers. I also had the DORA name spelled out at first mention, since not every reader will know it.
- **The 60-minute build.** From my own experience of slow builds I suggested likely causes: large artifacts, scans and tests running in sequence. Claude pointed out that tests can't be the cause today because there are none, so the pack says to time each stage of the build and lists the candidates.
- **Where the measurement plan lives.** I asked whether it belonged in the assumptions table. Claude advised keeping it in task 3 and linking it to the data check in A9, and I agreed.
- **What we didn't keep.** Both drafts used a "change failure rate", but with one release a month it rests on three releases a quarter and swings on a single incident, so the pack counts hotfixes and incident minutes per release instead. ChatGPT's draft also listed about twelve measures where the brief asked for three, so I cut it to three.

## 5. What I took from ChatGPT and what I didn't

I took its point about not calling the delivery status green without evidence, separating facts from hypotheses in the incident review, treating GDPR as a distinct regulatory risk, the cautions on queues (not exactly-once) and the outbox pattern, not retrying errors that won't change, and the role-play preparation. I didn't take its "T+1/T+2" deadlines, because they aren't dates; its refusal to recommend a delivery option, because a Director expects a working recommendation; or its generic hiring paragraph.

## 6. Reflection on using AI for management writing

- **Where it helped.** It gave me a complete, structured draft quickly and a second opinion that caught things I'd have missed, including its own errors when I asked it to review.
- **Where it was weak.** It sounds most confident about things it can't know: probabilities, timings, who owns what, what the company has approved. It also drifts towards textbook answers, and the early drafts had no stories or voice of mine. Making the pack sound like me meant adding my real experience.
- **What I'd tell another manager.** Use AI to get a structure and to test your own thinking, check every number and fact against the source, and don't let it write stories you haven't lived. In stakeholder messages, the people matter, and the AI doesn't know them, so I'd always edit those myself.
