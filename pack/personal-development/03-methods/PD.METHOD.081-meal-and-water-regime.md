---
id: PD.METHOD.081
type: method
domain: personal-development
status: active
trust: provisional
epistemic_stage: hypothesis
created: 2026-11-27
last_updated: 2026-12-16
valid_from: 2026-10-13
name: Meal Regime Keeping
name_en: Meal Regime Keeping
aliases:
- Meal and Hydration Regime Keeping
summary: The daily routine lists meals (usually three) and includes a cue to remember
  to drink water. Each day, the person marks each meal as "eaten" or "skipped" and
  records the reason for any skipped meal. Three or more meals skipped because of
  work in a week with a normal workload trigger a change to the routine. Physical
  Condition Check (PD.METHOD.088) counts all skipped meals when checking for a weekly
  decline in meal regularity. The method addresses regularity, not diet quality, and
  does not draw medical conclusions.
catalog_code: LMS.M.002
source: PD.FORM.138 §2
related:
  follows: []
  precedes:
  - PD.METHOD.088
  produces:
  - PD.WP.014
  see_also:
  - PD.FORM.138
  - PD.METHOD.022
  - PD.METHOD.009
  - PD.METHOD.080
  - PD.METHOD.088
  uses:
  - D.191
  - D.203
tags:
- nutrition
- water
- regularity
- regime
- Daily Routine
---

# PD.METHOD.081 — Meal Regime Keeping

> Code in the catalog of lifestyle and work methods for the AI era: **LMS.M.002**, "Meal and Hydration Regime Keeping" (the same method; the pack author renamed it on 16 December 2026).

## What is Meal Regime Keeping?

Meal Regime Keeping is a method for listing meals in the daily routine, marking each meal as "eaten" or "skipped" each day, and adjusting the routine if work crowds out meals. Three or more meals skipped because of work in a week with a normal workload signal that the routine needs to change.

The author's guides do not present a separate method for keeping a meal regime. They treat regular meals as a cultural norm and an anchor for the daily routine, not as something to teach: "One common method is to eat three meals a day" (*Systemic Self-Development*, section 2, "Culture"); "Set aside time for this practice, just as you do for a meal. Your brain is used to you eating at a particular time" (*Self-Development Methods*, section 3, "Principles of Systematic Slow Reading Practice"). The author treats meal timing as something to adjust based on a person's state: "Distinguishing between states lets you anticipate drops in productivity and adjust your sleep, meal, and physical activity routines" (*Systemic Self-Development*, section 4, "Human States").

The method does not set a water intake target or track water intake. It puts a cue to drink water in the daily routine. The author gives a glass of water as an example of a daily checklist item that can become a habit: "For example, add drinking a glass of water before a meal to this checklist. Unlike the tasks in a work plan, these items do not necessarily require time accounting" (*Self-Development Methods*, section 9, "Work Products of Planning Practice"); "In the same way, you can make morning exercise, drinking a glass of water on an empty stomach, or using time crumbs automatic. Until these actions become automatic, it is best to include them in your plan every day" (ibid., "Principles of Planning Practice").

This method does not measure gaps between meals: it does not record actual meal times. The threshold of "no gaps without food longer than six hours during active hours" remains in the physical condition description ([PD.FORM.138](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md), section 2).

The method addresses meal regularity, not diet quality. Do not use it to draw medical conclusions.

Details such as cadence, requirements, and dependencies belong in the catalog and its dependency graph, not in this card.

## Purpose

The compiler expects meals to be the first thing to fall out of the day when work gets busy, leaving people working without noticing they are hungry. This expectation comes from row A4 of the leisure practice catalog and has not been tested with participants. By keeping meals in the daily routine, the person notices skipped meals that day rather than discovering them when they feel tired that evening.

## When to use it

- In phase S0, week 2, "Keep the Rhythm" (sleep and meals), alongside [Sleep Regime Keeping](PD.METHOD.080-sleep-regime-keeping.md) (PD.METHOD.080).
- When work regularly crowds out meals.
- Mark meals each day and review the totals once a week.

## When not to use it

- If you need to decide what to eat, choose a diet, or address a medical question, consult a qualified professional, such as a physician or dietitian.
- If you need to know whether meal regularity declined this week and what to do tomorrow, use [Physical Condition Check](PD.METHOD.088-physical-layer-check.md) (PD.METHOD.088). Three or more skipped meals in a week, regardless of cause, trigger a recovery action the next day.
- If you need to decide what work to take on today, use the morning assessment in [State Management](PD.METHOD.022-state-management.md) (PD.METHOD.022).
- If you use "a glass of water before a meal" to practice acting deliberately, treat it as a small-action exercise, not a water intake target. The exercise is not the goal of this method.

## Steps

| Step | What the person does | How to tell the step is complete |
|---|---|---|
| 1. Put meals in the routine | In the [Daily Routine](../04-work-products/PD.WP.014-daily-routine.md) (PD.WP.014), record approximate times for meals (usually three). Add a cue to remember to drink water, such as a daily checklist item to drink a glass before a meal or on an empty stomach, until it becomes a habit. | The daily routine lists meal times and a cue to drink water. |
| 2. Mark each meal | Each day, mark each meal in the routine as "eaten" or "skipped." For each skipped meal, record the reason (work or something else). | Each day has a mark for every scheduled meal. |
| 3. Review the week | Once a week, count the meals skipped because of work and note whether the workload was normal or above normal. If work displaced three or more meals in a week with a normal workload, adjust the routine: reschedule a meal, protect its time, or change what crowds it out. Do not adjust the routine based on this signal in an above-normal workload week. [Physical Condition Check](PD.METHOD.088-physical-layer-check.md) (PD.METHOD.088) counts all skipped meals and handles any decline in regularity. | The weekly summary includes the number of meals skipped because of work and the workload. If the threshold is met, the routine includes an adjustment. |

**Boundary with Physical Condition Check.** PD.METHOD.088 flags a weekly decline when the person skips three or more meals for any reason. The response comes the next day: follow the scheduled meal times before prioritizing the daily development slot. With Meal Regime Keeping, the person adjusts the routine itself when work, rather than an isolated event, crowds out meals. The same marks support two different actions: recovery tomorrow and a routine change for future weeks.

## Inputs

| Input | Description | Required? |
|---|---|---|
| Daily Routine | A template for the day ([PD.WP.014](../04-work-products/PD.WP.014-daily-routine.md)) | Yes |

## Results and how to check them

| Output | Description |
|---|---|
| Meals in the routine | Approximate meal times and a cue to drink water in [PD.WP.014](../04-work-products/PD.WP.014-daily-routine.md) |
| Daily marks | Each meal marked as "eaten" or "skipped," with a reason for every skipped meal, each day |
| Weekly summary | Number of meals skipped because of work, the week's workload, and an adjustment to the routine if the threshold is met |

**Where to keep records.** Keep the marks with the rest of your records: in a notebook, spreadsheet, or AI environment. Keep meal times and the cue to drink water in the daily routine.

**How to check the result:** Check that there are marks for each day of the week, a count of meals skipped because of work, and a note on the week's workload. If work displaced three or more meals in a week with a normal workload, check that the routine changed.

**Sign of first use.** Today, every meal in the routine has an "eaten" or "skipped" mark, and each skipped meal has a reason.

## The person and the AI environment

Only the person marks meals. The AI environment can ask about the marks at Day Close, store them, count meals skipped because of work over the week, and remind the person to mark meals. It does not recommend what to eat, interpret skipped meals as signs of illness, or draw medical conclusions. The person can use a notebook or spreadsheet instead of an AI environment. The method does not require a mentor.

## Place in the program

The [learner](../02-domain-entities/roles/PD.ROLE.001-learner.md) (PD.ROLE.001) uses this method in phase S0, week 2, "Keep the Rhythm" (sleep and meals), alongside [Sleep Regime Keeping](PD.METHOD.080-sleep-regime-keeping.md) (PD.METHOD.080). At this point, the learner lists meals in the routine and marks them each day, without establishing a baseline or using signals for a decline. Starting in phase S2, topic 5, "Workload and Recovery," [Physical Condition Check](PD.METHOD.088-physical-layer-check.md) (PD.METHOD.088) uses these marks.

The learner adds meals to the routine and keeps daily marks. They learn to notice skipped meals on the same day and adjust the routine instead of putting up with missed meals. The AI environment stores the marks. The environment improves through a routine that includes meals and a record of them. The learner improves by noticing skipped meals on the same day. The method does not produce a work product and does not require a mentor.

## Related methods

| Method | Relation |
|---|---|
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping (LMS.M.001) | Use alongside it in phase S0, week 2, "Keep the Rhythm." Both methods use the daily routine. |
| [PD.METHOD.088](PD.METHOD.088-physical-layer-check.md) Physical Condition Check | Uses the daily marks to count all skipped meals over the week, compares the total with the overall threshold, and identifies a recovery action for the next day if regularity declines. |
| [PD.METHOD.009](PD.METHOD.009-planning.md) Planning | Use alongside it: planning is how the person creates and adjusts the daily routine that lists meals. |
| [PD.METHOD.022](PD.METHOD.022-state-management.md) State Management | Use the morning assessment instead when deciding what work to take on today. |
| [PD.FORM.138](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md) | Related description: the physical condition description sets the overall meal regularity threshold, including gaps between meals. |

## Key distinctions

- [D.191](../01-domain-contract/01B-distinctions.md) Small-action exercise ≠ state indicator: in the programs, "a glass of water before a meal" is an exercise and a checklist item. This method uses daily meal marks to indicate regularity.
- [D.203](../01-domain-contract/01B-distinctions.md) Regularity rule ≠ specific practice: "three meals a day" is a rule; marking each meal is a practice.
- Meal regularity ≠ diet quality.

## Forces

| Force | Tension |
|---|---|
| Work ↔ meals | The flow of work encourages the person to put off meals. A set time brings them back into the day. |
| Tracking ↔ effort | Marking meals makes skipped meals visible, but it should not turn into calorie counting. |

## Distortions

| Distortion | What goes wrong |
|---|---|
| Intake targets instead of regularity | The person counts liters and calories but does not notice which meals work crowds out. |
| Exercise as the goal | The person treats a small exercise from the program as a dietary requirement. |
| Putting up with it instead of adjusting | The person records meals skipped because of work week after week but never changes the routine. |

## Common failures

- The person fills in the marks from memory in the evening and forgets to record some skipped meals.

## Support from the framework

The 27 November 2026 review found no direct support in FPF for this meal regime or its thresholds, including three meals.

| Pattern | What it supports | Boundary |
|---|---|---|
| HCD.3:0, :4.2 | The focus on regularity rather than diet, the boundary with medical questions, and assigning responsibility for the cause of a skipped meal, such as workload or the routine | Supports only the separation of responsibilities. |

## Evidence and status

**Status:** `hypothesis`.

**Evidence:**
- *Systemic Self-Development* (LMS version): section 2, "Culture" (three meals a day as a common cultural method), and section 4, "Human States" (adjusting sleep, meals, and physical activity).
- *Self-Development Methods* (LMS version): section 9, "Work Products of Planning Practice" (a glass of water before a meal as a daily checklist item) and "Principles of Planning Practice" (drinking a glass of water on an empty stomach stays in the daily plan until it becomes automatic); section 3, "Principles of Systematic Slow Reading Practice" (eating at a particular time).
- Catalog entry LMS.M.002 (source: *Method Ladder*, July 2025 post), row A4 of the leisure practice catalog, and [PD.FORM.138](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md) (author's decision of 31 May 2026).
- On 16 December 2026, the author kept the method but narrowed it. The author removed daily water tracking and kept a cue to drink water in the routine. The six-hour rule no longer applies in this method; it remains in PD.FORM.138. The signal for adjusting the routine is meals skipped because of work under a normal workload. PD.METHOD.088 checks for declines across all skipped meals. The author named the method "Meal Regime Keeping."

**Differences from the guides:** The author's guides do not present a separate method for keeping a meal regime. On 16 December 2026, the author approved the daily "eaten / skipped" marks, the weekly signal of three or more meals skipped because of work, and the condition that the week have a normal workload. The three-meal threshold comes from PD.FORM.138 and the leisure practice catalog. The method and its thresholds have not been tested with anyone other than the author.

**Revisit criterion:** Review 28 days of marks. If, after adjusting the routine, the person still skips three or more meals because of work in the final seven days under a normal workload, revisit the method. Do not use a seven-day period with an above-normal workload to draw this conclusion. If no meals are skipped, there is nothing further to reduce.

---

> 16 December 2026 — Added [Physical Condition Check](PD.METHOD.088-physical-layer-check.md) (PD.METHOD.088) to the related methods and updated the reference to the physical condition description (PD.FORM.138).
> 16 December 2026 — The author confirmed the links to PD.METHOD.088, the sleep record, and the weekly count.
> 16 December 2026 — Narrowed the method to scheduling meals, marking each meal "eaten" or "skipped" each day, and adjusting the routine when work displaces meals. Replaced daily water tracking with a cue in the routine. Removed the six-hour rule from this method; the threshold remains in PD.FORM.138. Aligned the definition and the weekly review with the normal-workload condition, and clarified that PD.METHOD.088 counts skipped meals regardless of cause. Renamed the method "Meal Regime Keeping" and kept the former name in `aliases`. Added the steps, the guidance on the person and the AI environment, the place in the program, the sign of first use, where to keep records, and the evidence and status section. Updated the name of PD.METHOD.022 to "State Management" and added a link to PD.METHOD.073.
> 16 December 2026 — The author approved the text and set `status: active`.

