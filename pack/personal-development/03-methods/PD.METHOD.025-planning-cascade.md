---
id: PD.METHOD.025
name: Learner Planning Cascade
name_en: Learner Planning Cascade
type: method
status: active
sota: current
summary: 'Five learner planning horizons, from the development program to the day
  (program → quarter → month → week → day). Each shorter horizon refines the one
  above it without contradicting it. The week sets a growth hypothesis, and the
  day sets tactics to support it without rebuilding the plan each morning.
  Related to the main Strategizing cascade (PD.METHOD.008)'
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

> In the catalog of lifestyle and work methods for the AI era, Learner Planning Cascade is **related** to **LMS.M.009**. The main description of LMS.M.009 is [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing, which covers the day–week–month cascade. This description defines the learner's planning horizons within that cascade. The catalog itself records the cadence, requirement, dependency graph, and link to the program.

## Definition

**Learner Planning Cascade** organizes the learner's plan across five horizons: the development program (1–2 years), quarter, month, week, and day. Each shorter horizon refines the one above it without contradicting it. The week sets a **growth hypothesis**: what change to expect and how to check it. The day sets **tactics** to support that hypothesis without rebuilding the plan each morning.

The main cascade ([PD.METHOD.008](PD.METHOD.008-strategizing.md)) describes the stages of work: signals, the weekly session, the day, Week Close, and month close. Each stage's output becomes the next stage's input. Learner Planning Cascade describes what each horizon takes from the one above and how it turns that input into a plan. The weekly growth hypothesis feeds into the weekly strategizing session. Daily tactics feed into Day Open ([PD.METHOD.012](PD.METHOD.012-day-rhythm.md)).

## Purpose

When the horizons are not connected, the learner rebuilds the DayPlan every morning. It drifts from the month's theme, and the week yields no result the learner can check. The cascade sets one expected change for the week. The learner can adjust each day to the calendar and their current state without changing the weekly hypothesis.

## Method Components

### Horizons

| Horizon | Input from above | Output | Review frequency | Record |
|---|---|---|---|---|
| **Program** | Confirmed mastery stage and profile ([PD.FORM.089](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md)); program stages ([PD.FORM.080](../02-domain-entities/formalizations/PD.FORM.080-stage-direction-normative-matrix.md)) | A 1–2-year program with five stages. The current path leads to the next stage. The transition from stage 4 to stage 5 requires three approval criteria ([PD.FORM.089 §5.2](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md)). A local metric does not change the path | When a stage change is confirmed | Program map |
| **Quarter** | Stage assessment | A quarterly focus: one skill to strengthen or one barrier to advancing to the next stage, plus one supporting signal. Informational signals (IWE mastery axes) can inform recommendations, but they cannot block advancement | Once per quarter, at the quarterly review. The diagnostician asks no more than five questions | Profile with quarterly focus |
| **Month** | Quarterly focus, mindsets, and methods for the current phase | 1–3 monthly themes, drawn from the mindset catalog (PD.CAT.001, now part of the unified mindset catalog SA.CAT.001) and the mastery cards for self-development practices (PD.CAT.003). Follow the program sequence. A theme can return after 3–4 weeks in a new context | Once per month, at month close | Monthly record |
| **Week** | Monthly themes and the previous week's results | A growth hypothesis and a plan for work slots: focus, expected change, 3–5 work items with time estimates, and a way to check the change. The allowed deviation is ±30% | Once per week, at the weekly strategizing session | Weekly record |
| **Day** | Weekly hypothesis, calendar, and current state ([PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md)) | The day's work items and time slots, plus the reason for any significant deviation | Every morning, in a brief tactical check | Daily record |

### Transitions Between Horizons

| Transition | What to do | Completion criterion |
|---|---|---|
| Stage assessment → quarter | Use the stage assessment result to identify one skill or one barrier to advancement as the quarterly focus. Confirm the focus | The learner records and confirms the quarterly focus |
| Quarter → month | Choose 1–3 monthly themes based on the quarterly focus | The monthly themes are on record |
| Month → week | Use the monthly themes and the previous week's results to formulate a growth hypothesis. Name the theme, the expected observable change, and how to check it at Week Close. Choose 3–5 work items and estimate the time for each | The weekly record includes the hypothesis, the expected change, how to check it, and the work items |
| Week → day | In the morning, check the weekly hypothesis against the calendar and your current state. Choose the day's work items and time slots. Use Planning ([PD.METHOD.009](PD.METHOD.009-planning.md)) to assign work to slots and balance the day's time budget. If you deviate from the plan, record why. Keep the weekly hypothesis unchanged | The daily record lists work items and slots. It also gives a reason for any deviation |
| Week Close | Check the growth hypothesis using the approach recorded at the start of the week | The result of the check is on record |

[PD.METHOD.008](PD.METHOD.008-strategizing.md) and [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) describe how to select the week's work and how to open and close the day. This method covers only what passes from one horizon to another.

**Rules for connecting horizons.**

| Rule | Violation |
|---|---|
| Keep the weekly hypothesis unchanged until Week Close | Rebuilding the work plan daily puts the day out of sync with the month's theme |
| Do not change the quarterly focus after one weak week | The mood of the week drives changes to the quarterly plan |
| State an observable change in the hypothesis | "Do as much as possible" gives no result to check |
| Tie the expected change to a skill or observable behavior in the profile. The plan itself does not change any profile value | The plan passes for confirmation of a stage |

### Who Does What

| Horizon | What the learner does | What the role performer does as navigator and diagnostician |
|---|---|---|
| Program | Confirms the path | Maps the path to the next stage |
| Quarter | Confirms the quarterly focus | Assesses the stage and proposes a focus |
| Month | Confirms the themes. At later stages, chooses them independently | Proposes monthly themes |
| Week | Formulates the growth hypothesis and chooses the work items | Asks about the focus, the expected change, and how to check it |
| Day | Chooses work items and slots independently | — |

**Who performs the navigator and diagnostician roles:** On 11 December 2026, the author decided that at stages 1–2, the mentor performs these roles on the mentored path and the AI environment performs them on the independent path. The AI environment asks questions and records the answers. The learner confirms the quarterly focus, monthly themes, and weekly hypothesis.

### Horizons by Stage

| Stage | Active horizons | Who leads |
|---|---|---|
| 1 Sporadic | Week + day | The mentor or AI environment guides the learner step by step. The program and quarter enter the plan after the first stage assessment |
| 2 Practitioner | Week + day (independent) + month | The learner sets daily tactics independently for the first time. The mentor or AI environment checks in once a week |
| 3 Systematic | All five | The quarter and program are active. The navigator checks in once a month |
| 4 Disciplined | All five + self-reflection | The navigator checks in once a quarter. The learner formulates the hypothesis independently |
| 5 Proactive | All five + teaching others | The learner can guide others through the cascade |

Hand over responsibility gradually. At stages 1–2, the navigator leads the horizons above the week. At stages 3–4, the learner takes them over from shortest to longest. At stage 5, the learner guides others.

## When to Use

- The learner follows a development program with a mentor or independently at stages 1–5. Use the active horizons in the table above.

## When Not to Use

- For a one-off project without a development program, there are no program or quarterly horizons. Strategizing ([PD.METHOD.008](PD.METHOD.008-strategizing.md)) is enough.
- To choose the week's work or schedule it, use the weekly session ([PD.METHOD.008](PD.METHOD.008-strategizing.md)) and Planning ([PD.METHOD.009](PD.METHOD.009-planning.md)).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Confirmed stage | The result of the stage assessment ([PD.FORM.089](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md)). On the independent path, if there is no assessment, the learner names one skill as the quarterly focus | Yes (for the program and quarter) |
| Quarterly focus | One skill or one barrier to advancement | Yes |
| Calendar and time budget | The actual constraints for the period | Yes |
| Results of the previous cycle | Observable results, not just intentions | Yes |

## Results and How to Check Them

| Output | Link | Description |
|---|---|---|
| Time Budget | [PD.WP.001](../04-work-products/PD.WP.001-time-budget.md) | Allocation of time slots across the week |
| Personal Guide Planning Horizon Documents | [PD.WP.020](../04-work-products/PD.WP.020-horizon-documents.md) | The framework for the learner's quarterly, monthly, and weekly plans |

The weekly record contains the focus, the expected change, 3–5 work items with time estimates, and a way to check the change. The daily record contains the chosen work items, time slots, and the reason for any significant deviation.

**Result check:** The weekly hypothesis states an observable change (for example, "increase study days from 2 to 4"). At Week Close, record the result of the check.

**Sign of first use.** A weekly record contains a growth hypothesis and a way to check it.

## Related Methods

| Method | Relationship |
|---|---|
| [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing | Main cascade and primary description of LMS.M.009. Learner Planning Cascade defines the learner's planning horizons within it |
| Stage assessment ([PD.FORM.089](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md) §6.1) | Comes before: provides the stage and the quarterly focus |
| [PD.METHOD.072](PD.METHOD.072-work-product-per-task.md) Work Product per Task | Supports the cascade: each work item for the week has an intended result and a completion criterion |
| [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) Day Rhythm | Comes after: daily tactics feed into Day Open |
| [PD.METHOD.009](PD.METHOD.009-planning.md) Planning | Related method: schedules work. The cascade specifies what each horizon takes from the one above |
| [PD.METHOD.073](PD.METHOD.073-daily-development-slot-protection.md) Daily Development Slot Protection | Integrates the horizons into the learner's rhythm (replaces the reference to the withdrawn PD.METHOD.002) |

## Key Distinctions

- [D.157](../01-domain-contract/01B-distinctions.md#d157-systemic-self-development-project-vs-course): The cascade supports a recurring development project, not a course with a fixed end.
- [D.156](../01-domain-contract/01B-distinctions.md#d156-stage-as-behavior-mode): Completing the plan does not confer a stage.
- Growth hypothesis ≠ to-do list: A hypothesis names the expected change and how to check it.

## Forces

| Force | Tension |
|---|---|
| Keeping the weekly hypothesis stable ↔ adjusting the day | Events can require daily adjustments, but those adjustments do not change the weekly hypothesis. Record deviations and their reasons to keep that boundary clear |
| ±30% tolerance ↔ ability to check the hypothesis | Too much leeway makes the result at Week Close hard to interpret |
| Quarterly stage review ↔ desire to review it more often | The weekly session can tempt the learner to revise the program or quarterly plan at the first sign of change |

## Distortions

| Distortion | Effect |
|---|---|
| In the morning, the learner focuses on how the day feels rather than on the weekly record | The learner stops consulting the weekly hypothesis before choosing the day's work |
| The learner confuses the horizons | When discussing what to change, the learner focuses on the most noticeable horizon rather than the one where the decision belongs |

## Typical Failure Modes

| Failure mode | Sign | What to do instead |
|---|---|---|
| Rebuilding the plan every day | Each morning brings a new plan unrelated to the weekly hypothesis | Use daily tactics to carry out the weekly plan |
| Hypothesis without a measure | "I will study this week" | State an observable change: "increase study days from 2 to 4" |
| Quarter without a focus | "This quarter is for general development" | Choose one skill or one barrier and one supporting signal |
| Month without themes | "Keep doing what we are doing" | Choose 1–3 specific themes and follow the program sequence |
| Program without a stage | No stage assessment | Stage assessment → stage → path → program |
| Reassessing the stage too often | "Am I at stage 3 already?" every two weeks | Review the stage once per quarter using the records |
| Blaming Everything on Planning | — | [PD.FAIL.017](../05-failure-modes/PD.FAIL.017-blaming-everything-on-planning.md) |
| Urgent work displaces the weekly hypothesis | — | [PD.FAIL.018](../05-failure-modes/PD.FAIL.018-urgent-displaces-important.md) |

## SoTA

**Status:** `current`.

**Basis:** The cascade connects the current planning horizons, month close, Week Close, and Day Close with a weekly hypothesis that the learner can check. The boundaries align with PD.FORM.089.

[PD.SOTA.006](../06-sota/PD.SOTA.006-adaptive-personalization.md) relates findings from learning models to each horizon in the cascade. It covers knowledge tracing, adaptive testing, spaced repetition, and learning with increasing difficulty. It also explains why the cascade pairs a weekly hypothesis with daily tactics. The findings come from learning systems. Whether they transfer to personal planning is a **hypothesis**.

**Review criterion:** Change the horizons or their review frequency if at least 12 weeks of observation show that one horizon does not affect the one below it or that daily tactics routinely require changes to the weekly hypothesis.

## Status

> 11 December 2026 — The revision classified this method as related to LMS.M.009 and kept PD.METHOD.008 as the main description. It assigned the navigator and diagnostician roles to the mentor or AI environment. It corrected the program horizon to 1–2 years across five stages, with the current path leading to the next stage. It restored the five-question limit for the diagnostician, the three approval criteria for the transition from stage 4 to stage 5, the rule that informational signals do not block advancement, and the sources of the monthly themes (PD.CAT.001 and PD.CAT.003). It replaced PD.METHOD.074 with PD.FORM.089 as the source for determining the stage and added transitions between horizons. It removed file paths and profile codes and left the day of the weekly session open, in line with [PD.METHOD.008](PD.METHOD.008-strategizing.md).

> 15 December 2026 — The author confirmed the text. The status became `active`.

