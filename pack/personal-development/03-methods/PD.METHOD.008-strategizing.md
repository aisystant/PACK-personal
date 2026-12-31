---
id: PD.METHOD.008
name: Strategizing
name_en: Strategizing
type: method
status: active
summary: 'A sequence of submethods in a seven-stage cascade that covers signal capture,
  weekly sessions, the workday, week close, and monthly sessions. Each stage feeds
  the next. The person chooses which projects to pursue and which weekly tasks
  advance them, then tests their strategy hypotheses through action.'
catalog_code:
- LMS.M.009
- LMS.M.012
- LMS.M.026
- LMS.M.052
sota: current
created: 2026-02-11
last_updated: 2026-12-28
related:
  produces:
  - PD.WP.005
  - PD.WP.006
  - PD.WP.007
  - PD.WP.041
  - PD.WP.042
  - PD.WP.045
  - PD.WP.046
  uses:
  - PD.D.017
  - PD.D.016
  - PD.FORM.078
  - PD.CHR.007
  - PD.METHOD.012
  - PD.METHOD.019
  - DP.METHOD.053
  - PD.METHOD.049
  - PD.METHOD.086
  - PD.METHOD.093
  - PD.METHOD.105
  - PD.FORM.090
  fails_with:
  - PD.FAIL.010
  requires_role:
  - PD.ROLE.001
  precedes:
  - PD.METHOD.009
  - PD.METHOD.003
  follows:
  - PD.METHOD.072
  - PD.METHOD.004
  see_also:
  - PD.METHOD.018
  - PD.METHOD.025
  - PD.METHOD.086
  - PD.METHOD.001
  - PD.METHOD.073
  - PD.METHOD.104
  - PD.METHOD.106
tags:
- strategy
- planning
- projects
- dissatisfactions
- priorities
- cascade
---

# [PD.METHOD.008] Strategizing

> This page covers four methods in the catalog of AI-era lifestyle and work methods: **LMS.M.009** Learner Planning Cascade (the full seven-stage cascade is its main description); **LMS.M.012** Weekly Strategizing (the Weekly Session submethod is its main description); **LMS.M.026** DEP Extraction Method (linked here; see DP.METHOD.053 for the main description); and **LMS.M.052** Note-Taking (linked here; see PD.METHOD.019 for the main description). The catalog, not this page, records the cadence, requirement, dependency graph, and program mapping.

## Definition

**Strategizing** is a method for developing, testing, and carrying out a personal strategy. The person identifies dissatisfactions, develops hypotheses about how to resolve them, selects priority projects, and tests the hypotheses through action: weekly tasks tied to monthly outcomes.

**Method type: a sequence of submethods.** The method uses a seven-stage cascade with different cadences: continuous, daily, weekly, and monthly. The output of each stage feeds the next. Unfinished items carry over to the next iteration at the same level. Two stages, the weekly session and the monthly session, are submethods described here in full, including their parts. Stages and parts with their own descriptions, such as opening and closing the day, DEP Extraction Method, note review, and Caliber Lens, appear as links rather than repeated instructions.

**Continuity.** Strategizing is a recurring cycle, not a one-off session or a document. The Strategy (Document) is a snapshot of the hypotheses at the time of the session. One action keeps the cycle going between sessions: record each signal when it arises (stage 1) and review it at the next session.

**Method versus execution.** This description sets out a repeatable way of working, not a specific operating system. The person carries out strategizing and can involve an AI environment, a mentor, or both. A session is an instance of applying the method. Its agenda, plan, and record describe the session or capture its results; they are not the session itself. The person decides their own priorities.

Strategizing is NOT:
- planning (Planning schedules tasks — [PD.METHOD.009](PD.METHOD.009-planning.md); Strategizing determines which projects to pursue and which tasks advance them);
- just goal setting (it includes testing hypotheses and changing course, not just stating goals);
- a one-off session (the method runs as a recurring cycle);
- thinking without writing (record every result using Thinking in Writing — [PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md)).

## Purpose

| Function | What it provides |
|---|---|
| **Focus on what matters** | Explicit priorities protect attention from urgent but minor tasks |
| **A link from task to goal** | Each weekly task names a monthly outcome, and each outcome names a project. Tasks without that link stand out immediately |
| **A week free of recurring strategy questions** | The session answers what to pursue and why, so those questions do not interrupt work every day. The pack author describes the session as “the most important meeting with yourself”: talk candidly through dissatisfactions → projects → methods → weekly work products. Then start the week knowing what to do and why. Without the session, these questions compete with work every day, like arriving for a practice session without a plan and not knowing where to start |
| **Hypothesis testing** | Task results test the strategy instead of leaving it as a statement of intent |
| **Strategic mastery** | The person improves their ability to make and revisit strategic decisions |

The claims that working through dissatisfactions reduces worry and that forecasting reduces unpleasant surprises are **the pack author's hypotheses**. Other people's applications have not tested them. “Either you strategize or others plan for you” expresses the pack author's position, not a conclusion from data.

## Method structure

### Cascade: seven stages

Stage numbers stay fixed because other descriptions refer to them, for example, “stage 7 — month close.”

| No. | Stage | Cadence | Input | Action | Output | Where described |
|---|---|---|---|---|---|---|
| 1 | **Signal Capture** | continuously | 1. Life, work, reading, conversations<br>2. Conversations with AI, reflection<br>3. Work completed during the day *(stage 4 output)* | Notice a signal as it arises (“this catches my attention,” “I do not like this,” or “this remains unresolved”). Write a fleeting note. Do not analyze it immediately | Fleeting Notes | Here; use Thinking in Writing to record notes ([PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md)) |
| 2 | **Weekly Session** | once a week, at the start of the week, on a fixed day and at a fixed time | 1. Last week's WeekPlan with results *(stage 6 output)*<br>2. Updated master task list *(stage 6 output)*<br>3. Active task list with completed items removed *(stage 6 output)*<br>4. Records of last week's completed work *(stage 4 output)*<br>5. Accumulated Fleeting Notes *(stage 1 output)*<br>6. Strategy (Document) with the current monthly focus *(previous stage 2 output, or stage 7 output for the first session of the month)*<br>7. If this is the first session of the month, last month's strategy archive *(stage 7 output)*: read it before reviewing the focus<br>8. Project List *(stable; stage 7 updates it)*<br>9. Dissatisfaction List *(stable; this session updates it)*<br>10. Session agenda *(stable template)*<br>11. For a full session at stage 4 and above, Caliber Lens inputs *(see [PD.METHOD.086](PD.METHOD.086-calibre-lens.md))*<br>12. If you plan across the learner's planning horizons, the week's growth hypothesis *(see [PD.METHOD.025](PD.METHOD.025-planning-cascade.md))*<br>13. For a full session from learner stage 3 onward, [My Roles List](../04-work-products/PD.WP.041-my-roles-list.md) *(stable; parts 3b and 3c update it; use [PD.METHOD.093](PD.METHOD.093-personal-roles-identification-choice.md) to create the first list)* | Weekly Session submethod (below) | New WeekPlan; updated Dissatisfaction List; Strategy (Document) with revised monthly focus; rewritten active task list; Strategizing Session Record; after part 3b, updated My Roles List, Project List, and Stop List | Submethod on this page |
| 3 | **Day Open** | every workday, in the morning | 1. Yesterday's closed day record *(stage 5 output)*<br>2. New Fleeting Notes *(stage 1 output)*<br>3. Active task list with yesterday's statuses *(stage 5 output)*<br>4. WeekPlan *(stage 2 output)*<br>5. Meeting calendar *(external)* | Open the day using [PD.METHOD.012](PD.METHOD.012-day-rhythm.md). Review new notes using [PD.METHOD.019](PD.METHOD.019-creative-pipeline.md) | DayPlan; active task list with statuses; notes marked as reviewed | [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) |
| 4 | **Execution** | during the day, between Day Open and Day Close | 1. DayPlan *(stage 3 output)*<br>2. Task records: phases, decisions, and obstacles *(carried over from previous iterations of stage 4)*<br>3. New signals that arise during work *(external)* | Work on the planned tasks. Give each task a result with a completion criterion ([PD.METHOD.072](PD.METHOD.072-work-product-per-task.md)). For each new signal, decide whether to act now or defer it. Capture deferred signals in Fleeting Notes. Record what you learn at a work milestone | Task results (documents, drafts, code); task records; recorded knowledge; new notes | Here |
| 5 | **Day Close** | every workday, in the evening | 1. Work completed during the day *(stage 4 output)*<br>2. Recorded knowledge *(stage 4 output)*<br>3. New notes from the day *(stage 1 output)*<br>4. Time Accounting for the day *(external)*<br>5. DayPlan for comparison *(stage 3 output)* | Close the day using [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) | Closed day record with results and tomorrow's first task; active task statuses | [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) |
| 6 | **Week Close** | once a week, before the weekly session | 1. Records of work completed during the week *(stage 4 output)*<br>2. Closed day records for the week *(stage 5 output)*<br>3. Active task list with statuses *(stage 5 output)*<br>4. Knowledge recorded during the week *(stage 4 output)*<br>5. Time Accounting for the week *(external)*<br>6. WeekPlan for comparison *(stage 2 output)*<br>7. Dissatisfaction List *(stable)* | Summarize what you completed and how many hours you spent. Calculate the multiplier by comparing budgeted and actual hours ([PD.METHOD.049](PD.METHOD.049-iwe-multiplier-calculation.md)). Review completed and carried-over tasks. Move completed tasks from the active list to the master task list. Check tasks against dissatisfactions. Remove or merge resolved dissatisfactions. Write a “Results” section with recommended changes to the Dissatisfaction List and Strategy (Document) | WeekPlan with a “Results” section; updated Dissatisfaction List; cleaned-up active task list; updated master task list; archive of plans and completed task records | Here; for the learner's short form, see “Short form of Week Close” below |
| 7 | **Month Close (Monthly Session)** | in the final days of the month you are closing, or at the first session of the new month if you have not already closed it | 1. WeekPlans with results for the month *(stage 6 output)*<br>2. Master task list for the month *(stage 6 output)*<br>3. Archive of completed task records for the month *(stage 6 output)*<br>4. Records of work completed during the month *(stage 4 output)*<br>5. Project List *(stable)*<br>6. Dissatisfaction List *(stable)*<br>7. Strategy (Document) with the current monthly focus, for comparison *(output of the previous stage 7 or this month's stage 2 sessions)*<br>8. From learner stage 3 onward, My Roles List *(stable; parts 3b and 3c update it)* | Monthly Session submethod (below) | Strategy (Document) with a new focus; reviewed Project List with priority projects marked; checked Dissatisfaction List; strategy archive snapshot; Strategizing Session Record; after part 3c, updated My Roles List | Submethod on this page |

**Input order.** For closing stages (5, 6, 7), start with results from earlier stages: completed work, updates, and new notes. Follow with external facts such as Time Accounting. Put the plan you use for comparison last. For opening stages (2, 3), start with outputs from the previous stage at the same level, such as the plan with results and the task list with statuses. Follow with accumulated signals and stable documents. Put supporting materials, such as the agenda and calendar, last.

**Inputs and outputs.** Each stage takes outputs from earlier stages, stable documents, and the plan for comparison. If an input has no producing stage, either a stage is missing or the input is external. Mark external inputs explicitly as *(external)*.

**Carry-over.** At each level (day, week, month), carry unfinished items from the previous iteration's output into the new iteration's input.

**Failure signal.** If you cannot link a task to a monthly outcome and that outcome to a project at stage 2 or 7, the cascade has broken. Do not invent a placeholder. Stop and reconsider: either the item is unnecessary, or you need to state a new outcome or project explicitly.

**The person makes the decisions.** Only stages 2 and 7 produce the Strategy (Document), and both require the person's participation. An AI environment, program, or schedule can prepare facts for these stages without the person, but it cannot produce their outputs. Only a session changes the monthly focus and outcomes. Treat any document presented as stage 2 or 7 output without the person's participation as draft input, not as evidence that the stage took place.

### Submethod: Weekly Session (stage 2)

**Session format.** A full session covers all parts. A short session covers parts 1, 1b, 2, and 3–7, except part 3b. It skips the DEP Extraction Method (part 0), Caliber Lens (part 2b), and Cross-Scope Activity Alignment (part 3b). Run a full session for the first session of the calendar month or whenever you choose. If a short session uncovers dissatisfaction signals in the notes, add them to the WeekPlan as candidates for the next full session.

**First sessions and missed sessions.** Timebox the first few sessions to 1–2 Pomodoros and use an agenda of 3–4 questions. Choose which parts of the table below to cover. This description treats recording the plan (part 7) and, from the second session onward, reviewing last week's results (part 1) as required. If you do not get through everything, that is fine: “At first, consistency matters more” (*Self-Development Methods*, section 8, “Strategy Session Agenda”). If you miss a session, find at least 15 minutes for it the next day (same section, “Additional Materials”).

| Part | What happens | Completion criterion |
|---|---|---|
| 0. DEP Extraction Method *(full session)* | Add new dissatisfactions, update emotions, and check priorities using [DP.METHOD.053](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/03-methods/DP.METHOD.053-nep-extraction.md) | The Dissatisfaction List is up to date. Each new entry names a problem, a dissatisfaction, and an emotion |
| 1. Last week's results | Use the WeekPlan with results (stage 6 output) to review the share of completed tasks, actual results against the plan, and the multiplier | The Strategizing Session Record includes last week's results |
| 1b. Review accumulated notes | Use [PD.METHOD.019](PD.METHOD.019-creative-pipeline.md). Sort notes into seven categories ([PD.FORM.083](../02-domain-entities/formalizations/PD.FORM.083-note-categories.md)). Route each note to the Dissatisfaction List, WeekPlan, recorded knowledge, or drafts | No unreviewed notes remain |
| 2. Review the monthly focus | If this is the first session of the month, read last month's strategy archive first. Update the monthly outcomes table, check the Monthly Constraint, and review the strategic position state. Revisit the strategy hypotheses in light of the previous period's results | The Strategy (Document) shows the strategic position state and the status of each monthly outcome |
| 2b. Caliber Lens *(full session, learner stage 4 and above)* | Use [PD.METHOD.086](PD.METHOD.086-calibre-lens.md) | See [PD.METHOD.086](PD.METHOD.086-calibre-lens.md) |
| 3. Stop List and reverse check | Decide whether to continue or take each active task out of play. Then run the reverse check below | Each active task has a decision: “continue” or “not taking on,” with a review date for the latter |
| 3b. Cross-Scope Activity Alignment *(full session, learner stage 3 and above)* | Use the submethod below. Check projects and commitments against My Roles List, identify conflicts and where activities reinforce one another, decide what to do with the roles involved, and update the plan | See the submethod below |
| 4. Select priority projects and weekly tasks | Apply your Selection Criteria (see “Criteria for selecting priority projects” below). Select or confirm 1–7 priority projects linked to monthly outcomes (see the rule after the monthly session table), then select the weekly tasks that advance them. For each task of 3 hours or more, name the monthly outcome and project it advances. If a project is above your current caliber, identify what is missing (skills, resources, or allies) rather than rejecting the project. Use Caliber Lens ([PD.METHOD.086](PD.METHOD.086-calibre-lens.md)) to calculate caliber from learner stage 4 onward. Do not calculate it before then. For each priority project, compare the current phase description (work product, deadline, hours) with actual progress and replan if needed. See “Describing the First Project Phase” in [PD.METHOD.009](PD.METHOD.009-planning.md). Choose one main task for the week: the one whose result matters most this week. Name that result. Choose the task in advance, not after you finish it | Each planned task names a monthly outcome, and each outcome names a project. The phase description for each priority project is confirmed or revised with a reason. The plan names one main task for the week and states its result |
| 5. Time Budget | Set a hard limit in hours for each task rather than estimating how long it will take. Use Planning ([PD.METHOD.009](PD.METHOD.009-planning.md)) to balance the Time Budget and schedule tasks across days | Each planned task has a budget in hours |
| 6. Weekly Constraint | Name the Monthly Constraint that receives the week's focus | The plan records the Weekly Constraint |
| 7. Weekly Request and written record | Formulate the Weekly Request. Write the WeekPlan and the Strategizing Session Record: what you decided, what options you rejected, and what carries over. Write down the week's commitments as a Weekly Contract: which topics to review, how many notes to write, and which practical assignment to complete. Do not attach rewards or consequences. The Daily development slot stays outside the contract and follows its own rule (073) | The WeekPlan and Strategizing Session Record are saved. The WeekPlan records the week's commitments and lists the main task first |

**Stop List criteria.** Check each active task for the six signs below. If any sign applies, decide what to do with the task during the same session. The person makes the decision.

| Sign | How to spot it | What to do |
|---|---|---|
| The budget is exhausted | You have spent more than one and a half times the budgeted hours, with no visible progress | Stop and identify what is wrong: the budget or the approach itself |
| The task has stalled for more than two weeks | An external obstacle remains in place | Pause the task and give the hours to another one |
| The hypothesis did not hold up | The assumption behind the task turned out to be wrong | Close the task or reframe it |
| The priority has fallen | The dissatisfaction that prompted the task no longer concerns you | Defer or close the task |
| You got the result another way | Another task or an external event resolved the problem | Close the task and note what resolved the problem |
| The task is far beyond your current capabilities | You clearly cannot take on the task and have no plan to build the capability. From learner stage 4 onward, if you calculate caliber using [PD.METHOD.086](PD.METHOD.086-calibre-lens.md), the task is at least two levels above your caliber | Break the task into manageable parts or find an ally |

Do not use “I have already put too much into this to stop” as a reason to continue. Decide based on what the task can deliver from here, not what you have already spent. The criteria come from the pack author's weekly practice in IWE. The guides do not contain this list.

**Reverse check after the Stop List.** After reviewing the Stop List, check the monthly slate: every monthly outcome must still have at least one active task.
- If you remove all the main tasks for an outcome, you are no longer on track to achieve it by month-end. Make an explicit decision in the same session: (a) take on at least one task for the outcome, or (b) move the outcome to next month. Do not silently leave it on the slate.
- Do not delete tasks you take out of play. Move them to “not taking on” and give them a review date, usually the next session. This keeps them from disappearing without a record.

**Check category shares (the pack author's practice in IWE).** If the strategy sets allocation rules, such as the share of weekly hours one task category can take, calculate the draft plan's shares before recording the plan. Compare them with the rules. If you deviate from a rule, decide explicitly in the same session and record the limit. Do not carry over last week's allocation without checking it.

**Overarching Goal (parts 2 and 4).** If you have not recorded your overarching goals, write them in the Strategy (Document) alongside the Project List during a full session. At each session after that, read them, revise them if needed, and check that at least one priority project advances them. This description adds the link check. The pack author writes that “you need to read and adjust your overarching goals at every strategizing session” (*Systemic Self-Development*, section 9, “Overarching Goals and Great Ideas”).
- An overarching goal is “something that matters enormously to you and that you badly want to achieve, even though it seems impossible.” It is not one goal for life: “it is more like an ongoing succession of overarching goals” (same section).
- Move from an overarching goal to a project in manageable steps. “Raise the difficulty in stages” so you do not “overestimate your current mastery and make a fatal mistake” (*Self-Development Methods*, section 8, “Principles of Strategizing Practice,” item 17).

**Project List (part 4).**
- If you have more than seven priority projects, group them or defer the extras (*Self-Development Methods*, section 8, “Principles of Strategizing Practice,” item 16). Compare how soon you can get the first results if you work on projects in parallel or one at a time. As the pack author notes, “working on projects one at a time will probably get you to the first results sooner” (same section, item 9).
- Name the main method and final work product in the project title (same section, item 13; see also “Modeling 8.5”).

**Criteria for selecting priority projects (part 4).**
The choice of priority projects is itself a hypothesis: “We cannot carry out all our projects at once and resolve all our dissatisfactions, so we need to choose where to start” (*Self-Development Methods*, section 8, “What a Person Who Has Mastered Strategizing Does”). Use [PD.METHOD.105](PD.METHOD.105-priority-selection-by-criteria-scale.md) Choosing Priorities With Criteria and a Rating Scale. It explains how to choose with your own criteria, using ratings from “Excellent” to “Unsatisfactory” without numerical weights. It also asks you to list what you will not pursue and describe the first phase of the selected project.

### Submethod: Cross-Scope Activity Alignment (weekly session part 3b and monthly session part 3c)

The Project List does not show everything a person does. Some roles, such as parent, neighbor, or mentor, have no project but still take time and create commitments. Before you choose priority projects, check them against My Roles List across all scopes of activity (see [PD.FORM.090](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).

**Why ask both questions in one session?** The hypothesis is that expanding your activities without keeping them aligned can disrupt your life, while keeping everything aligned without expanding your scope can lead to comfortable stagnation. Check both alignment (step 2) and room for growth (step 3) in the same session.

**Input:** My Roles List ([PD.METHOD.093](PD.METHOD.093-personal-roles-identification-choice.md)), Project List, Dissatisfaction List, commitments you have already recorded, and the previous period's Time Budget.

| Step | What the person does | Completion criterion |
|---|---|---|
| 1. Check for gaps in attention | Review My Roles List by scope of activity and note only what you missed: a role or scope you stopped paying attention to, a commitment you stopped keeping, or a dissatisfaction you have learned to ignore. Include roles without projects. If role commitments are not yet recorded, add them to My Roles List first | Every role has commitments or an explicit “none.” The record lists at least one omission or states “list checked; no omissions” |
| 2. Check alignment | Ask which projects and roles compete for the same time, money, or energy. Where does improving one make another worse? What reinforces what, and can one change resolve several dissatisfactions? | The record names the conflict, the parties involved, their commitments, and the resource they compete for. If there is no conflict, the record states that and names the roles and hours you checked |
| 3. Identify growth opportunities | Ask what scope you mainly operate at now and what scope of problems you can already handle. For each role affected by conflict or growth, decide whether to continue, take it on, hand it over to another person, or stop. The pack author decided on 28 December 2026 that an AI agent can take on some tasks, but the person keeps the role, commitments, and responsibility for the result. Check whether a new role is manageable using submethod 2 of [PD.METHOD.093](PD.METHOD.093-personal-roles-identification-choice.md). From learner stage 4 onward, use Caliber Lens ([PD.METHOD.086](PD.METHOD.086-calibre-lens.md)); do not calculate caliber before then | The Strategizing Session Record names the scope you operate at and the scope you can handle. For each role affected by conflict or growth, record the decision and the hours it frees up or takes. If there is neither conflict nor growth, record that you reviewed the roles and made no changes |
| 4. Update work products | Record decisions in the Strategy (Document), My Roles List, and [Project List](../04-work-products/PD.WP.042-projects-list.md). Put tasks you stop in the [Stop List](../04-work-products/PD.WP.046-stop-list.md). Do not write a separate alignment report | Each decision appears in the document it changes: the plan, deadline, person responsible, or scope changes. If nothing needs to change, say so in the Strategizing Session Record |

**If you find no conflict.** Do not invent one. Record which roles and hours you checked. This completes the submethod. To count as evidence of alignment at learner stage 3, however, a session must name a conflict and change the plan because of it.

**Check the decision.** At the next full session, check whether you kept the commitments involved in the conflict and whether you had enough time, money, or energy for them. Record the conclusion in the [Strategizing Session Record](../04-work-products/PD.WP.045-strategizing-session-record.md).

**Boundary with related methods.** Use [PD.METHOD.093](PD.METHOD.093-personal-roles-identification-choice.md) to create My Roles List. Use and revise it here. Choose projects in part 4 using [PD.METHOD.105](PD.METHOD.105-priority-selection-by-criteria-scale.md). This submethod identifies conflicts and mutually reinforcing activities to inform that choice. Lifework documents ([PD.METHOD.018](PD.METHOD.018-lifework-pack-composition.md)) capture established principles. Do not transfer a decision from a single session into them.

### Short form of Week Close: Review of Plan and Actuals (stage 6)

A learner who does not yet use the full cascade can close the week by writing a comparison of the plan and actual results. In the LMS version of *Systemic Self-Development*, this is the first homework item in sections 1–9: “Write a few words about how well you managed to study every day throughout the week and meet the plan of 5 hours per week. … Review what went wrong and develop hypotheses for next week” (sections 1–2; sections 3–9 use the same exercise with different hour targets, rising to 8 hours). The weekly routine is a hypothesis: “This is your hypothesis. You will test it later and revise it if necessary” (*Self-Development Methods*, titled *Self-Development Practices* in the course text, assignment 1.1). In the full cascade, these steps go in the stage 6 “Results” section. The short form of Week Close is not the short weekly session: it shortens stage 6, while the short weekly session shortens stage 2.

| Step | What the person does | Completion criterion |
|---|---|---|
| 1. Actuals against the plan | Record whether you studied every day and met the weekly target in hours. If you planned a change for the week, report on it too. The homework in sections 1–3 specifically asks: “Did you manage to move 1 hour from the evening to the morning so you could study for at least 30 minutes in the morning?” Take the hours from Time Accounting ([PD.METHOD.001](PD.METHOD.001-time-accounting.md)) and the days from the Daily development slot records ([PD.METHOD.073](PD.METHOD.073-daily-development-slot-protection.md)). Report separately on the main task of the week: did it reach its intended result, and where can you see that result? | The record gives the number of days you studied, whether you met the hours target, and whether you achieved the result of the main task |
| 2. Build on what worked | If you met the plan, write down “how you can sustain your success if you managed to set aside more than 5 hours during the week.” Think of a reward “if you managed to invest time every day and meet your overall target for the week” (*Self-Development Methods*, section 1, homework, item 3) | The record states what to keep doing next week |
| 3. Review what went wrong | Identify “which plans you did not carry out and the main reasons you could not do more during the week.” “It is important to write candidly” (*Self-Development Methods*, section 4, “Additional Materials,” five-paragraph template, paragraph 4) | Each unfinished item has a reason |
| 4. Develop hypotheses for next week | “Use Thinking in Writing to look for ways to solve the problems. You will test the hypotheses you write down next week” (same template, paragraph 5). In the first week, test the schedule hypothesis from the introductory assignment: “After a week, return to this initial hypothesis and write a revision” (*Systemic Self-Development*, “Assignments: Preparing to Learn”). Use step 5 of [PD.METHOD.073](PD.METHOD.073-daily-development-slot-protection.md) to adjust future slots | The record contains at least one hypothesis or one revision to the schedule hypothesis |
| 5. Check last week's hypotheses *(an explicit step added here)* | Start the next review by checking whether last week's hypotheses held up. The guide says to “test them next week,” but does not specify a separate review step | Each hypothesis from last week is marked “held up” or “did not hold up” |

Steps 3–4 use paragraphs 4–5 of [PD.METHOD.104](PD.METHOD.104-five-paragraph-draft-template.md) Drafting With a Five-Paragraph Template. If you use that method, those paragraphs complete both steps. Once you have several weeks of records, the pack author recommends grouping the reasons: “You can identify the main types of reasons that hold back your development” (template, paragraph 4). The guide does not specify how many hypotheses to write, which day to review them, or how to format the record.

### Submethod: Monthly Session (stage 7)

| Part | What happens | Completion criterion |
|---|---|---|
| 1. Retrospective | Compare intended monthly outcomes with what happened: achieved, carried over, or failed | The record gives the status of each monthly outcome |
| 2. Archive the focus | Save a snapshot of the current monthly focus in the strategy archive | The strategy archive contains the snapshot |
| 3. Strategic position state | State the current position: Growth, Chaos, Ceiling, or Pivot ([PD.FORM.078](../02-domain-entities/formalizations/PD.FORM.078-strategic-position-playbooks.md)) | The record names the state and the signs that support it |
| 3b. Review fields and recalculate caliber *(learner stage 4 and above)* | Follow the monthly part of [PD.METHOD.086](PD.METHOD.086-calibre-lens.md) | See [PD.METHOD.086](PD.METHOD.086-calibre-lens.md) |
| 3c. Cross-Scope Activity Alignment *(learner stage 3 and above)* | Follow the submethod above. If the monthly session and a full weekly session run back to back, use the submethod only once, in the monthly session | See the submethod above |
| 4. Project review | Review active, frozen, and new projects. Select 1–7 priority projects for the strategy horizon | The updated Project List marks the priority projects |
| 5. Check dissatisfactions against outcomes | Identify which dissatisfactions the monthly outcomes resolved and which remain | You have checked the Dissatisfaction List against the outcomes |
| 6. Monthly Constraint | Name 1–2 constraints for the new month | The record names the constraints |
| 7. Hypothesis | State what will unblock progress | The record states the hypothesis |
| 8. Monthly outcomes | Define the monthly outcomes, with completion criteria and budgets | Each outcome has a completion criterion and a budget |
| 9. Tasks → outcomes | Map tasks to monthly outcomes | Every outcome has at least one task, and every task has an outcome |
| 10. Alignment with the year | Check whether each monthly outcome supports something you want to achieve this year | Each outcome names what it advances for the year |

**Who selects priority projects.** On 11 December 2026, the pack author decided that either session can select the 1–7 priority projects: the weekly session (part 4) or the monthly session (part 4, “Project review”).

### Who does what

| Person | AI environment |
|---|---|
| Record signals. In sessions, decide what goes on the Stop List, which tasks to take on, what the monthly focus is, which projects have priority, and what the strategic position state is. Confirm each decision as recorded | Prepare the facts for the session: weekly and monthly results, the multiplier, and tasks with their statuses. Remind the person to read last month's archive. Ask questions for each part of the session. Record decisions in the person's words. Keep any suggested project or task as a candidate until the person decides |

A mentor is optional. The person can follow the sequence alone or with an AI environment. Caliber Lens is for learner stage 4 and above (see [PD.METHOD.086](PD.METHOD.086-calibre-lens.md)).

## When to use

- Several dissatisfactions compete for attention.
- The development direction is unclear.
- Time and money are limited and need to be allocated.
- At the end of each week (stages 6 and 2) and each month (stage 7).

## When not to use

- You need to complete one clear task, not make a strategic choice. Instead, name its result and completion criterion ([PD.METHOD.072](PD.METHOD.072-work-product-per-task.md)).
- You have already chosen projects and tasks and need to schedule them. Use Planning ([PD.METHOD.009](PD.METHOD.009-planning.md)).
- You need to break down a learner's plan across horizons from the program to the day. Use Learner Planning Cascade ([PD.METHOD.025](PD.METHOD.025-planning-cascade.md)).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Dissatisfactions | Problems, opportunities, emotions, and a sense of the gap between current and desired conditions | Yes |
| Fleeting Notes | Signals you collect between sessions | Yes |
| Previous strategizing materials | Previous lists of dissatisfactions and projects, and criteria to revisit | No |
| My Roles List | The person's roles by scope of activity, including roles without a project ([PD.METHOD.093](PD.METHOD.093-personal-roles-identification-choice.md)) | From learner stage 3 onward, for full weekly and monthly sessions |
| Time Accounting | How you currently spend your time ([PD.METHOD.001](PD.METHOD.001-time-accounting.md)) | No |

See the cascade table for the inputs to each stage.

## Results and how to check them

| Output | Link | Description |
|---|---|---|
| Dissatisfaction List | [PD.WP.005](../04-work-products/PD.WP.005-dissatisfaction-list.md) | Problems, dissatisfactions, and emotions |
| Strategy (Document) | [PD.WP.006](../04-work-products/PD.WP.006-strategy.md) | Hypotheses about projects and methods; monthly focus with outcomes, completion criteria, and budgets |
| Priority Projects List | [PD.WP.007](../04-work-products/PD.WP.007-priority-projects-list.md) | 1–7 projects for the strategy horizon |
| Project List | [PD.WP.042](../04-work-products/PD.WP.042-projects-list.md) | All projects with their statuses. Priority projects are selected entries in the same list |
| Stop List | [PD.WP.046](../04-work-products/PD.WP.046-stop-list.md) | Tasks taken out of play, with a reason and a review date |
| WeekPlan | — | Budgeted tasks for the week, each linked to a monthly outcome |
| Strategizing Session Record | [PD.WP.045](../04-work-products/PD.WP.045-strategizing-session-record.md) | What you decided, what you rejected, and what carries over |

Additional outputs: a list of methods (practices), Selection Criteria, and a Draft List.

A suggested project or task stays a candidate until the person decides. Listing an option, recording a commitment, and adding a task to the plan are distinct states. An option in the session materials does not by itself mean the person takes it on.

**Result check:** the Strategizing Session Record and WeekPlan show that each task names a monthly outcome, each outcome names a project, and each monthly outcome either has at least one active task or explicitly carries over.

**Evidence of first use (LMS.M.012, LMS.M.009).** A written WeekPlan names the monthly outcome that each task advances.

## Related methods

| Method | Relationship |
|---|---|
| [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) Day Rhythm | Submethod in the sequence: stages 3 and 5 |
| [DP.METHOD.053](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/03-methods/DP.METHOD.053-nep-extraction.md) DEP Extraction Method | Submethod in the sequence: part 0 of the weekly session (main description of LMS.M.026) |
| [PD.METHOD.019](PD.METHOD.019-creative-pipeline.md) Creative Pipeline | Submethod in the sequence: note review in part 1b of the weekly session and stage 3 (main description of LMS.M.052) |
| [PD.METHOD.086](PD.METHOD.086-calibre-lens.md) Caliber Lens | Full-session submethod from learner stage 4 onward: part 2b of the weekly session and part 3b of the monthly session |
| [PD.METHOD.105](PD.METHOD.105-priority-selection-by-criteria-scale.md) Choosing Priorities With Criteria and a Rating Scale | Submethod in the sequence: how to select priority projects in part 4 of the weekly session |
| [PD.METHOD.093](PD.METHOD.093-personal-roles-identification-choice.md) Identifying and Choosing Personal Roles | Provides My Roles List as input to parts 3b and 3c. Use its submethod 2 to check whether a new role is manageable |
| [PD.METHOD.018](PD.METHOD.018-lifework-pack-composition.md) Composing a Scope-Level Document | Related method: records established principles. Cross-Scope Activity Alignment changes the Strategy (Document) and plans, not these documents |
| [PD.METHOD.106](PD.METHOD.106-goal-as-target-system.md) Defining a Goal as a System of Interest | Supplies a list of possible future systems for the project review that selects priority projects |
| [PD.METHOD.049](PD.METHOD.049-iwe-multiplier-calculation.md) IWE Multiplier Calculation Method | Provides the calculation for stage 6 |
| [PD.METHOD.025](PD.METHOD.025-planning-cascade.md) Learner Planning Cascade | Related method: organizes learner planning horizons from the program to the day within this cascade |
| [PD.METHOD.009](PD.METHOD.009-planning.md) Planning | Follows this method: schedules selected tasks |
| [PD.METHOD.072](PD.METHOD.072-work-product-per-task.md) Work Product per Task | Supports this method by defining a result with a completion criterion. Use it instead when you have one clear task |
| [PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md) Thinking in Writing | Supports this method: record all strategizing results |
| [PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md) Systematic Slow Reading | Follows this method: select reading materials based on strategy priorities |
| [PD.METHOD.001](PD.METHOD.001-time-accounting.md) Time Accounting | Provides data for allocating the Time Budget |

## Key distinctions

| Distinction | Link | Why it matters |
|---|---|---|
| Strategizing ≠ Planning | [D.017](../01-domain-contract/01B-distinctions.md#d017-strategizing-vs-planning) | Strategizing determines WHAT to pursue. Planning determines WHEN and HOW to do it |
| Strategy (Document) ≠ strategy (method) | — | The document is a snapshot of hypotheses. The method is a way to achieve goals |
| Problem ≠ dissatisfaction ≠ emotion | [DP.METHOD.053](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/03-methods/DP.METHOD.053-nep-extraction.md) | A problem is a gap in the world. A dissatisfaction is a person's state. An emotion expresses that state |
| Project ≠ priority project ≠ weekly task | — | A project is a direction that can span years. A priority project is one of the 1–7 projects that receive time during the strategy horizon. A weekly task is a work product that advances a monthly outcome |
| Caliber as a lens ≠ caliber as a filter | [PD.CHR.007](../02-domain-entities/characteristics/PD.CHR.007-personality-caliber.md) | A project above your current caliber prompts you to name what is missing, not to reject it. See [PD.METHOD.086](PD.METHOD.086-calibre-lens.md) |

## Key concepts

| Concept | Definition | What it is NOT |
|---|---|---|
| **Strategy** | A direction for development that you choose based on values and dissatisfactions | ≠ plan, ≠ goal |
| **Intention** | A direction for action that follows from values | ≠ goal, ≠ desire |
| **Dissatisfaction** | A three-part record: a problem in the world, a dissatisfaction (a state), and an emotion. The emotion is required because it signals priority and urgency. Without it, the entry tends to fall to low priority. An entry with no objective problem is a complaint, not a dissatisfaction: you cannot verify it or turn it into a project. See [DP.METHOD.053](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/03-methods/DP.METHOD.053-nep-extraction.md) for how to review it | ≠ shortcoming, ≠ problem |
| **Project** | A direction for development that can span years. A project joins the Priority Projects List for the strategy horizon | ≠ weekly task |
| **Monthly Outcome** | A change to achieve by the end of the month, with a completion criterion and a budget, linked to a project | ≠ task, ≠ project |
| **Weekly task (work product)** | A result with a completion criterion that advances a monthly outcome | ≠ project |
| **Constraint** | The bottleneck that limits progress for the whole system this month or week | ≠ problem, ≠ weakness |
| **Stalling** | Lack of progress despite effort | ≠ procrastination, ≠ burnout |
| **Time multiplier** | A comparison of the budgeted hours for completed tasks with the hours actually spent ([PD.METHOD.049](PD.METHOD.049-iwe-multiplier-calculation.md)) | ≠ productivity, ≠ efficiency |

### Structure of a dissatisfaction

**Dissatisfaction level.** Mark each dissatisfaction as personal, team, societal, or global (*Systemic Self-Development*, section 4, “Dissatisfaction”). The pack author recommends starting with simpler dissatisfactions. At first, “the emphasis will be on the first, or personal, level.” Add entries at the other levels as you gain experience (*Self-Development Methods*, “Modeling 8.5,” which uses three levels: personal, my surroundings, and society and humanity).

The pack author describes the causal chain as follows: **a problem in the world → an agent becomes aware of it → dissatisfaction within the agent → emotion as a conscious signal**. The problem is objective and the dissatisfaction is subjective. The emotion connects them and signals priority. Follow [DP.METHOD.053](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/03-methods/DP.METHOD.053-nep-extraction.md) for the review procedure. This page supplies the causal chain and example.

| Component | Example |
|---|---|
| Problem | “Family income has not risen in two years, while expenses have gone up” |
| Dissatisfaction | “For two years I have not been able to maintain my family's previous standard of living, and I feel like I am losing control of where we are headed financially” |
| Emotion | Frustration, anxiety, or enthusiasm |

### Strategic position states

A person is in one of four states at any given time. [PD.FORM.078](../02-domain-entities/formalizations/PD.FORM.078-strategic-position-playbooks.md) lists signs, actions, traps, and conditions for moving out of each state.

| State | Signal | Action |
|---|---|---|
| **Growth** | The share of completed tasks is rising and projects are advancing | Continue the current strategy and improve execution |
| **Chaos** | The share of completed tasks has dropped sharply, urgent tasks pile up, and focus is missing | Cut scope sharply and stabilize 1–3 projects |
| **Ceiling** | The share of completed tasks is high, but there is no growth | Change the strategy and look for new leverage: a method, tool, or partner |
| **Pivot** | The main assumption no longer holds | Rethink the dissatisfactions. You may need a new strategy altogether |

State the position in the monthly session and review it in the weekly session.

### Monthly Constraint and Weekly Constraint

Each month, 1–2 constraints limit progress for the whole system. According to the Theory of Constraints, focusing on the constraint helps more than improving everything else. The monthly cycle is: find the constraint → focus resources on it → measure progress → review. Each week, choose which constraint gets attention. Link the constraint to monthly outcomes and tasks. It answers the question “What is blocking everything else?”

### Method records

Each record has a producer (a stage) and at least one consumer.

1. **Fleeting note and note list** — a short record of a signal and one place to keep the notes. Stage 1 produces them; stages 2 and 3 read them.
2. **Dissatisfaction List** — a stable document. Part 0 of the weekly session updates it. Stages 2 and 7 read it.
3. **Strategy (Document)** — what you want to achieve this year and the current monthly focus: monthly outcomes with completion criteria and budgets. Stages 2 and 7 produce it (revised and new focus, respectively) and both read it.
4. **Project List** — projects that can span years, with priority projects marked for the strategy horizon. You rarely revise the full list, typically when reviewing your mission. Either session can mark priority projects: stage 2 or 7. Both stages read it.
5. **WeekPlan** — weekly tasks with priorities, budgets, and completion criteria. Stage 2 produces it; stages 3, 4, and 6 read it.
6. **DayPlan** — 3–5 tasks from the WeekPlan plus calendar events. Stage 3 produces it; stage 4 reads it.
7. **Task (work product), master task list, active task list, and task records** — a result with a completion criterion; a list of all tasks over time; current statuses of active tasks; and the phases, decisions, and obstacles for a specific task. Nearly every stage produces or reads these records.
8. **Closed Day Record** — the DayPlan with actual results and tomorrow's first task. Stage 5 produces it; stage 3 reads it.
9. **WeekPlan with results** — the WeekPlan with the multiplier and a summary of results. Stage 6 produces it; stage 2 reads it.
10. **Strategizing Session Record** — what you decided, what you rejected, and what carries over. Stages 2 and 7 produce it.
11. **Recorded knowledge** — a rule, domain knowledge, decision, or conclusion you capture at a work milestone. Stages 4 and 5 produce it.
12. **Archives** — past WeekPlans, snapshots of the Strategy (Document), and completed task records. Stages 6 and 7 produce them.

For Caliber Lens records, see [PD.METHOD.086](PD.METHOD.086-calibre-lens.md). The Strategizing Session Record captures three fields, the caliber, and one recommendation. The lens checks the Lifework document set.

## Forces

| Force | Tension |
|---|---|
| Continuous practice ↔ discrete sessions | Strategizing is a recurring cycle, but you make decisions once a week. Recording signals between sessions is what keeps the cycle continuous |
| Many dissatisfactions ↔ a limit on projects | Dissatisfactions can accumulate without limit. Beginners take on 1–3 priority projects, and the overall maximum is 7. Many dissatisfactions will not get a project |
| Session coverage ↔ session cost | A full session with the DEP Extraction Method and Caliber Lens takes more time and effort. A short weekly session costs less, but it defers a review of the underlying assumptions until the first session of the month |

## Distortions

| Distortion | Effect |
|---|---|
| Urgent tasks displace priority tasks | Attention shifts to minor urgent tasks that are easier to finish than tasks linked to monthly outcomes |
| The multiplier gets too much weight | People treat the visible number as a measure of strategy and give too little weight to the harder-to-measure strategic position state: Growth, Chaos, Ceiling, or Pivot |

## Common failures

| Failure | Description |
|---|---|
| Strategizing without writing | Without written results, key ideas get lost and decision quality drops |
| Multitasking | More than seven priority projects spread attention too thin, and none gets finished |
| No regular session | People forget decisions and fall back on intuition |
| Drowning in dissatisfactions | Too many unreviewed dissatisfactions prevent action |
| No hypothesis testing | You choose a strategy but do not test it through tasks |
| No limit on acceptable harm | Selection Criteria omit the maximum acceptable harm. One mistake can undo years of work |
| Negative utility of work | You prefer current comfort to future benefit because you lack confidence in the priority |
| Silent loss of a monthly outcome | The Stop List removes every task for an outcome, but the outcome remains on the monthly slate. The reverse check catches this |

Conditions for use: keep the session regular. Treat it “like a meeting with your boss: cancel only if you are ill,” as the pack author puts it. At learner stages 2–3, the session is mandatory. Beginners take on 1–3 priority projects; the maximum is 7. Invest 50–500 hours in a priority project over a 3–6 month horizon. Record all results.

Related failure mode: [PD.FAIL.010](../05-failure-modes/PD.FAIL.010-high-accounting-without-leisure.md) High Time Accounting Without Echeloned Leisure.

## Basis in the principles

The catalog links Learner Planning Cascade (LMS.M.009) to pattern STR.11 through rule 2 of the work culture, and DEP Extraction Method (LMS.M.026) to STR.3. The weekly session (LMS.M.012) inherits the cascade's link; it has no separate check. This description has not undergone a full review against the principles.

## SoTA

**Status:** `current`.

**Basis:** personal strategizing draws on corporate strategy practice (Eisenhower, Mintzberg). The dissatisfaction-driven model and hypothesis-testing cycle come from the Aisystant methodology. Applying findings about organizations to one person is a **hypothesis**. This description does not justify the transfer. The link to Active Inference and reduced anxiety is the pack author's hypothesis.

The method combines five approaches. See [PD.SOTA.007](../06-sota/PD.SOTA.007-strategy-hierarchy.md) Strategy Hierarchy for a comparison. Each transfer to the personal domain is a hypothesis.

| Approach | What the method takes from it |
|---|---|
| **RBM** (results-based management) | Impact → outcomes → outputs → activities: what you want to achieve this year (stage 7) → monthly outcomes (stage 7 → stage 2) → weekly tasks (stage 2) → daily work (stage 4). Set priorities by contribution to the outcome, not by volume of activity |
| **OKR** | Distinguish direction, measurable result, and work: a project is a direction, a monthly outcome is a measurable result, and a task is work |
| **Theory of Constraints** | One constraint per level: Monthly Constraint (stage 7) and Weekly Constraint (stage 2) |
| **Shape Up** | Budget in hours → bet (monthly outcome) → scope (tasks). Use a hard time limit rather than task estimates in stages 2 and 3 |
| **JTBD** | Dissatisfactions act as jobs to be done. They provide goals from outside the planning hierarchy and feed into stages 2 and 7 |

**Review criterion:** revisit the method if evidence shows that intuitive decisions yield the same life outcomes as systematic strategizing, or that AI-assisted optimization makes personal strategy unnecessary.

## Status

**Implementation in IWE:** the strategy session and Month Close skills guide sessions. Their scripts point to this description, not the other way around.

> In October 2026, the pack author decided to use two session formats: short and full.

> On 11 December 2026, the pack author decided to structure the method as a sequence of submethods. The two views of the cascade became one stage table. Caliber Lens moved to PD.METHOD.086. The description no longer includes LMS.M.027. The three options for an unfinished task at Day Close moved to PD.METHOD.012. The dissatisfaction example and causal chain stayed here. The pack author also decided that either the weekly or the monthly session can select the 1–7 priority projects.

> On 13 December 2026, the pack author removed the “Vector → Domain → Milestone” cascade and its three concepts because they are not part of the method.

> On 16 December 2026, the criteria for selecting priority projects replaced the reference to PD.METHOD.017 Work Product Selection. The weekly session also gained a check of category shares.

> On 17 December 2026, the pack author added the short form of Week Close, “Review of Plan and Actuals” (stage 6), based on the LMS versions of *Systemic Self-Development* and *Self-Development Methods*. The pack author confirmed the addition on 18 December 2026.

> On 18 December 2026, [PD.METHOD.105](PD.METHOD.105-priority-selection-by-criteria-scale.md) Choosing Priorities With Criteria and a Rating Scale became the submethod for selection criteria in part 4 of the weekly session. [PD.METHOD.106](PD.METHOD.106-goal-as-target-system.md) Defining a Goal as a System of Interest became a related method.

> On 24 December 2026, the pack author directed that part 4 of the weekly session include a review of the current project phase and replanning if needed.

> On 26 December 2026, the pack author directed that the person name one main task in advance and specify its result. The pack author confirmed the addition on 28 December 2026. It applies to parts 4 and 7 of the weekly session and step 1 of the short form of Week Close.

> On 26 December 2026, the pack author confirmed the Stop List criteria, guidance on overarching goals and the Project List, guidance on first and missed sessions, and the levels of dissatisfaction. The description distinguishes its own interpretation of the required parts in early sessions from the source guidance and does not prescribe a number of overarching goals.

> On 28 December 2026, the pack author confirmed the Cross-Scope Activity Alignment submethod. The confirmed version adds unrecorded role commitments in step 1, records the scope of activity in step 3, uses the Stop List in step 4, and records the follow-up check of the decision.

