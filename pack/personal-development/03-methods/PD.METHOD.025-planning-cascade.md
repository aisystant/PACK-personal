---
id: PD.METHOD.025
name: Learner Planning Cascade
name_en: Learner Planning Cascade
type: method
status: active
sota: current
summary: 'The learner plans across five horizons, from the development program to the day
  (program → quarter → month → week → day). Each shorter horizon refines the one above
  without contradicting it. The week sets a growth hypothesis, and the day sets tactics
  for testing it without rebuilding the plan every morning. This method complements
  the main Strategizing cascade (PD.METHOD.008).'
catalog_code: LMS.M.009
created: 2026-05-04
last_updated: 2026-12-15
related:
  uses:
  - PD.FORM.080
  - PD.FORM.089
  - PD.WP.001
  - PD.WP.020
  produces:
  - PD.WP.001
  - PD.WP.020
  fails_with:
  - PD.FAIL.017
  - PD.FAIL.018
  supports:
  - PD.FORM.080
  - PD.FORM.089
  follows:
  - PD.METHOD.072
  precedes:
  - PD.METHOD.012
  see_also:
  - PD.METHOD.008
  - PD.SOTA.006
  - PD.METHOD.009
  - PD.METHOD.073
applies_to_steps:
- 2
- 3
- 4
- 5
tags:
- planning
- cascade
- hypothesis
- weekly
- daily
- horizons
---

# [PD.METHOD.025] Learner Planning Cascade

> The catalog of methods for living and working in the AI era lists Learner Planning Cascade as **related** to **LMS.M.009**. [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing is the primary description of LMS.M.009 and covers the cascade of day, week, and month stages. This description defines the learner's planning horizons within that cascade. The catalog itself records cadence, requirements, the dependency graph, and links to the program.

## Definition

**Learner Planning Cascade** is a method for planning across five horizons: the development program (1–2 years), the quarter, the month, the week, and the day. Each shorter horizon refines the one above without contradicting it. The week sets a **growth hypothesis**: what change the learner expects and how to check it. The day sets **tactics** for testing that hypothesis without rebuilding the plan every morning.

The main cascade ([PD.METHOD.008](PD.METHOD.008-strategizing.md)) describes the stages of work: signals, the weekly Session, the day, Week Close, and the month-end review. The output of each stage becomes the input to the next. Learner Planning Cascade instead describes what each planning horizon takes from the one above and how it uses that input. The weekly growth hypothesis feeds into the weekly Strategizing Session. Daily tactics feed into Day Open ([PD.METHOD.012](PD.METHOD.012-day-rhythm.md)).

## Purpose

Without links between horizons, the learner rebuilds the daily plan every morning. The plan drifts away from the month's topic, and the week yields no result the learner can check. The cascade sets one expected change for the week and lets the learner adapt each day to the calendar and their state without changing the weekly hypothesis.

## Method Components

### Horizons

| Horizon | Input from above | What it becomes | Review frequency | Record |
|---|---|---|---|---|
| **Program** | Confirmed Mastery stage and Profile (per [PD.FORM.089](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md)), and program stages ([PD.FORM.080](../02-domain-entities/formalizations/PD.FORM.080-stage-direction-normative-matrix.md)) | A 1–2-year program with five stages. The current route leads to the next stage. The transition from stage 4 to 5 requires three checks for admission ([PD.FORM.089 §5.2](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md)). A single metric does not change the route. | When a stage change is confirmed | Program map |
| **Quarter** | Stage assessment | A quarterly focus: one Skill to strengthen or one obstacle to the next stage, plus one supporting signal. Informational signals from the IWE Mastery axes can inform recommendations but cannot block progression. | Once a quarter, at the quarterly Review. The Diagnostician asks no more than five questions. | Profile with quarterly focus |
| **Month** | Quarterly focus, mindsets and Methods for the current stage | One to three monthly topics from the mindset catalog (PD.CAT.001, now part of the unified mindset catalog SA.CAT.001) and the Self-Development Practice Cards (PD.CAT.003), in program order. A topic can return after 3–4 weeks in a new context. | Once a month, at the month-end review | Monthly record |
| **Week** | Monthly topics and results from the previous week | A growth hypothesis and a plan for work slots: a focus, an expected change, 3–5 work items with time estimates, and a way to check the change. The allowed deviation is ±30%. | Once a week, at the weekly Strategizing Session | Weekly record |
| **Day** | Weekly hypothesis, calendar, and state ([PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md)) | Work items and time slots for the day, plus the reason for any significant deviation. | Every morning, in a brief tactical check | Daily record |

### Transitions Between Horizons

| Transition | What happens | Completion criterion |
|---|---|---|
| Assessment → quarter | Use the stage assessment to identify and confirm a quarterly focus: one Skill or one obstacle to moving to the next stage. | The learner confirms the recorded quarterly focus. |
| Quarter → month | Choose one to three monthly topics based on the quarterly focus. | The monthly topics are recorded. |
| Month → week | Use the monthly topics and the previous week's results to formulate a growth hypothesis: name the topic, the expected observable change, and how to check it at Week Close. Select 3–5 work items and estimate their duration. | The weekly record includes the hypothesis, expected change, check, and work items. |
| Week → day | In the morning, check the weekly hypothesis against the calendar and the learner's state. Choose the day's work items and slots. Use Planning ([PD.METHOD.009](PD.METHOD.009-planning.md)) to assign work to slots and balance the daily Time Budget. Record the reason for any deviation without changing the weekly hypothesis. | The daily record lists work items and slots, and gives a reason for any deviation. |
| Week Close | Check the growth hypothesis using the method recorded at the start of the week. | The outcome of the check is recorded. |

[PD.METHOD.008](PD.METHOD.008-strategizing.md) and [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) describe how to select the week's work and how to run Day Open and Day Close. This method covers only what passes between horizons.

**Rules for linking horizons.**

| Rule | Violation |
|---|---|
| Keep the weekly hypothesis until Week Close. | Rebuilding the work plan every day breaks the link between the day and the monthly topic. |
| One weak week does not change the quarterly focus. | The mood of the week drives a change to the quarterly plan. |
| State an observable change in the hypothesis. | “Do as much as possible” gives no result to check. |
| Tie the expected change to a Skill or observable behavior in the Profile. The plan itself does not change a Profile value. | The plan is treated as proof of a Mastery stage. |

### Who Does What

| Horizon | What the learner does | What the Role Performer for Navigator and Diagnostician does |
|---|---|---|
| Program | Confirms the route | Builds the route to the next stage |
| Quarter | Confirms the quarterly focus | Assesses the stage and proposes a focus |
| Month | Confirms the topics or chooses them independently at higher stages | Proposes monthly topics |
| Week | Formulates a growth hypothesis and chooses work items | Asks about the focus, the expected change, and how to check it |
| Day | Chooses work items and slots independently | — |

**Who performs the Navigator and Diagnostician Roles** (the author decided on 11 December 2026 for stages 1–2): on the mentored path, the Mentor performs both Roles. On the independent path, the AI Environment performs them. The AI Environment asks questions and records the answers. The learner confirms the quarterly focus, the monthly topics, and the weekly hypothesis.

### Horizons by Stage

| Stage | Active horizons | Who leads |
|---|---|---|
| 1 Sporadic | Week + day | The Mentor or AI Environment guides the learner step by step. The program and quarter become active after the first assessment. |
| 2 Practitioner | Week + day (independent) + month | The learner handles daily tactics independently for the first time. The Mentor or AI Environment checks in once a week. |
| 3 Systematic | All five | The quarter and program are active. The Navigator checks in once a month. |
| 4 Disciplined | All five + self-reflection | The Navigator checks in once a quarter. The learner formulates the hypothesis independently. |
| 5 Proactive | All five + guiding others | The learner can lead the cascade for others. |

Responsibility shifts gradually. At stages 1–2, the Navigator leads the horizons above the week. At stages 3–4, the learner takes over those horizons from shortest to longest. At stage 5, the learner guides others.

## When to Use

- The learner follows a development program, with a Mentor or independently, at any of stages 1–5. Use the active horizons in the table above.

## When Not to Use

- For a one-off project without a development program, there are no program or quarter horizons. Strategizing ([PD.METHOD.008](PD.METHOD.008-strategizing.md)) is enough.
- To select work for the week or schedule it, use the weekly Session ([PD.METHOD.008](PD.METHOD.008-strategizing.md)) and Planning ([PD.METHOD.009](PD.METHOD.009-planning.md)).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Confirmed stage | The result of a stage assessment ([PD.FORM.089](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md)). On the independent path without an assessment, the learner names one Skill as the quarterly focus. | Yes (for the program and quarter) |
| Quarterly focus | One Skill or one obstacle to moving to the next stage | Yes |
| Calendar and Time Budget | The actual constraints for the period | Yes |
| Results from the previous cycle | Observable results, not just intentions | Yes |

## Results and How to Check Them

| Output | Link | Description |
|---|---|---|
| Time Budget | [PD.WP.001](../04-work-products/PD.WP.001-time-budget.md) | Allocation of slots across the week |
| Personal Guide Documents by Time Horizon | [PD.WP.020](../04-work-products/PD.WP.020-horizon-documents.md) | The quarterly, monthly, and weekly structure of the learner's plan |

The weekly record contains the focus, the expected change, 3–5 work items with time estimates, and a way to check the change. The daily record contains the selected work items, their slots, and the reason for any significant deviation.

**Result check:** the weekly hypothesis names an observable change (for example, “study days: from 2 to 4”), and the learner records the outcome of the check at Week Close.

**Sign of first use.** The learner has a weekly record with a growth hypothesis and a way to check it.

## Related Methods

| Method | Relationship |
|---|---|
| [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing | Main cascade and primary description of LMS.M.009. Learner Planning Cascade describes the learner's planning horizons within it. |
| Stage assessment ([PD.FORM.089](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md) §6.1) | Comes before the cascade: provides the stage and quarterly focus. |
| [PD.METHOD.072](PD.METHOD.072-work-product-per-task.md) Work Product per Task | Supports the cascade: each work item for the week has an intended result and a completion criterion. |
| [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) Day Rhythm | Comes after the cascade: daily tactics feed into Day Open. |
| [PD.METHOD.009](PD.METHOD.009-planning.md) Planning | Related method: Planning schedules work. Learner Planning Cascade defines what each horizon takes from the one above. |
| [PD.METHOD.073](PD.METHOD.073-daily-development-slot-protection.md) Daily Development Slot Protection | Builds the horizons into the learner's rhythm. |

## Key Distinctions

- [D.157](../01-domain-contract/01B-distinctions.md#d157-systemic-self-development-project-vs-course): the cascade supports a recurring development project, not a course with a fixed end.
- [D.156](../01-domain-contract/01B-distinctions.md#d156-stage-as-behavior-mode): completing the plan does not confer a Mastery stage.
- Growth hypothesis ≠ to-do list: a hypothesis names the expected change and how to check it.

## Forces

| Force | Tension |
|---|---|
| Stability of the weekly hypothesis ↔ daily adjustment | Daily events can require adjustments, but those adjustments do not change the weekly hypothesis. Recording the reason for each deviation maintains the boundary. |
| ±30% tolerance ↔ ability to check the hypothesis | Too much leeway makes the result ambiguous at Week Close. |
| Quarterly stage review ↔ urge to review more often | The weekly Session can tempt the learner to change the program or quarterly focus at the first sign of a problem. |

## Distortions

| Distortion | Effect |
|---|---|
| In the morning, the learner focuses on how the day feels instead of consulting the weekly record. | The learner chooses work without first reviewing the weekly hypothesis, which should guide daily decisions. |
| The learner mixes up planning horizons. | When deciding what to change, the learner focuses on the most obvious horizon rather than the one where the decision belongs. |

## Typical Failures

| Failure | Sign | Correct approach |
|---|---|---|
| Rebuilding the plan daily | Each morning brings a new plan with no link to the weekly hypothesis. | Use daily tactics to carry out the weekly plan. |
| Hypothesis without a measure | “I will study this week.” | Name an observable change: “study days: from 2 to 4.” |
| Quarter without a focus | “This quarter is for general development.” | Choose one Skill or obstacle plus one supporting signal. |
| Month without topics | “Keep doing what we are doing.” | Choose one to three specific topics in program order. |
| Program without a stage | There is no assessment. | Assessment → stage → route → program. |
| Reassessing the stage too often | “Am I at stage 3 already?” every two weeks. | Review once a quarter using the records. |
| Blaming Everything on Planning | — | [PD.FAIL.017](../05-failure-modes/PD.FAIL.017-blaming-everything-on-planning.md) |
| Urgent work displaces the weekly hypothesis | — | [PD.FAIL.018](../05-failure-modes/PD.FAIL.018-urgent-displaces-important.md) Too Much Urgent Displacing Important |

## SoTA

**Status:** `current`.

**Basis:** the cascade connects the current program, month-end, weekly, and daily planning horizons with a testable weekly hypothesis. PD.FORM.089 defines the stage boundaries.

[PD.SOTA.006](../06-sota/PD.SOTA.006-adaptive-personalization.md) Adaptive Personalization in Learning summarizes findings from learning models for each horizon of the cascade. It covers knowledge tracing, adaptive testing, spaced repetition, and progressively harder learning tasks. It also explains why the method pairs a weekly hypothesis with daily tactics. The findings come from learning systems. Applying them to personal planning is a **hypothesis**.

**Review criterion:** change the horizons or review frequency if at least 12 weeks of observation show that one horizon does not affect the one below it, or that daily tactics repeatedly require changes to the weekly hypothesis.

## Status

> 11 December 2026 — The author classified this method as related to LMS.M.009 and kept PD.METHOD.008 as its primary description. The author assigned the Navigator and Diagnostician Roles to the Mentor or AI Environment and clarified the program horizon: 1–2 years, five stages, and a current route to the next stage. The revision made four points explicit: the Diagnostician asks no more than five questions, the transition from stage 4 to 5 requires three checks for admission, informational signals do not block progression, and the monthly topics come from the mindset catalog and Self-Development Practice Cards. The revision designated PD.FORM.089 as the source for the stage assessment and added transitions between horizons. The weekly Session has no fixed day, in line with [PD.METHOD.008](PD.METHOD.008-strategizing.md).

> 15 December 2026 — The author approved the text. Status: active.

