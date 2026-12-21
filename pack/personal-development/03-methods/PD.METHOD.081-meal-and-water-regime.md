---
aliases: []
catalog_code: LMS.M.002
created: 2026-11-27
domain: personal-development
epistemic_stage: hypothesis
id: PD.METHOD.081
last_updated: 2026-12-16
name: Meal Regime Keeping
name_en: Meal Regime Keeping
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
source: PD.FORM.138 §2
status: active
summary: Record meals in the Daily Routine (usually three), along with a reminder
  to drink water. Each day, mark each meal as “eaten” or “skipped” and record the
  reason for each skip. If work displaces three or more meals in a week with a normal
  workload, adjust the Daily Routine. Physical Condition Check (PD.METHOD.088) counts
  skipped meals regardless of cause when checking whether meal regularity has declined
  that week. The method focuses on regularity, not diet quality, and draws no medical
  conclusions.
tags: []
trust: provisional
type: method
valid_from: 2026-10-13
---

# PD.METHOD.081 — Meal Regime Keeping

> Code in the catalog of AI-era lifestyle and work methods: **LMS.M.002**, “Meal and Water Regime Keeping.” This is the same method. The author decided to rename it in the pack on 16 December 2026.

## What Meal Regime Keeping is

Meal Regime Keeping is a method for scheduling meals in the Daily Routine, marking each meal as “eaten” or “skipped” every day, and adjusting the routine if work displaces meals. Three or more meals skipped because of work in a week with a normal workload signal that the routine needs adjustment.

The author's guides do not present a separate method for keeping a meal schedule. They treat regular meals as a cultural norm and an anchor for the Daily Routine, not as something to teach: “One common method is to eat three meals a day” (*Systematic Self-Development*, section 2, “Culture”); “Set aside time for this practice, just as you do for a meal. Your brain is used to you eating at a certain time” (*Methods of Self-Development*, section 3, “Principles of Systematic Slow Reading Practice”). The guides describe meal schedules as something to adjust based on one's condition: “Distinguishing between states lets you anticipate drops in productivity and adjust your sleep, meal, and physical activity schedules” (*Systematic Self-Development*, section 4, “Human States”).

Water is not a target or something to log in this method. The Daily Routine includes a reminder to drink it. In the author's guides, drinking a glass of water is a daily checklist item until it becomes automatic: “For example, add things like drinking a glass of water before a meal to this checklist. Unlike a work plan, this checklist does not require you to track time for these items” (*Methods of Self-Development*, section 9, “Work Products of Planning Practice”); “In the same way, you can make morning exercise, drinking a glass of water on an empty stomach, or making use of small pockets of time automatic. Until these actions become automatic, it is best to include them in the plan every day” (same guide, “Principles of Planning Practice”).

This method does not measure gaps between meals. It records planned times, not actual meal times. The threshold of “no gaps without food longer than six hours during waking hours” remains in the description of physical condition ([PD.FORM.138](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md), section 2).

The method focuses on regularity, not diet quality. Do not draw medical conclusions from it.

The related catalog and dependency graph, not this card, describe the method's cadence, Requirement, and dependencies.

## Purpose

The compiler expects meals to be the first thing dropped on busy days and expects people to keep working without noticing that they are hungry. This observation comes from row A4 of the leisure practices catalog and has not been tested with people. By keeping meals in the Daily Routine, people notice missed meals the same day instead of discovering them when they feel tired in the evening.

## When to use it

- At stage S0, week 2, “Keep the Rhythm” (sleep and meals), alongside Sleep Regime Keeping ([PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)).
- When work regularly displaces meals.
- Record meals daily and review the results weekly.

## When not to use it

- To decide what to eat, choose a diet, or address a medical question. Consult a qualified professional, such as a physician or dietitian.
- To check whether meal regularity declined over the week and decide what to do tomorrow. Use Physical Condition Check ([PD.METHOD.088](PD.METHOD.088-physical-layer-check.md)). Three or more missed meals in a week, regardless of cause, trigger a recovery action for the next day.
- To decide what work to take on today. Use the morning Assessment in State Management ([PD.METHOD.022](PD.METHOD.022-state-management.md)).
- To set a water intake target. A glass of water before a meal can serve as a small exercise in acting deliberately. The exercise does not become a target in this method.

## Steps

| Step | What the person does | Completion criterion |
|---|---|---|
| 1. Schedule meals in the Daily Routine | Record approximate meal times (usually three meals) and a reminder to drink water in the Daily Routine ([PD.WP.014](../04-work-products/PD.WP.014-daily-routine.md)). For example, add a glass of water before a meal or on an empty stomach to the daily checklist until the habit becomes automatic. | The Daily Routine lists approximate meal times and a reminder to drink water. |
| 2. Record meals for the day | Each day, mark each scheduled meal as “eaten” or “skipped.” For each skipped meal, record whether work or something else caused the skip. | Every day has a record. |
| 3. Review the week | Count the meals skipped because of work and note whether the week's workload was normal or above normal. If work displaces three or more meals in a normal week, adjust the Daily Routine: move a meal, protect its time, or change what displaces it. Do not use this signal to adjust the routine after a week with an above-normal workload. Physical Condition Check ([PD.METHOD.088](PD.METHOD.088-physical-layer-check.md)) counts all missed meals and handles the response to a decline in meal regularity. | The weekly summary records the number of meals skipped because of work and the workload level. If the threshold is met, the Daily Routine reflects the adjustment. |

**Boundary with Physical Condition Check.** Physical Condition Check flags a decline in meal regularity when a person skips three or more meals in a week, regardless of cause. The response applies the next day: scheduled meals take priority over the work slot. In Meal Regime Keeping, the person adjusts the Daily Routine itself when work repeatedly displaces meals. The same records support two different actions: recovery tomorrow and a routine change for future weeks.

## Inputs

| Input | Description | Required? |
|---|---|---|
| Daily Routine | Template for the day ([PD.WP.014](../04-work-products/PD.WP.014-daily-routine.md)) | Yes |

## Result and how to check it

| Output | Description |
|---|---|
| Scheduled meals | Approximate meal times and a reminder to drink water in [PD.WP.014](../04-work-products/PD.WP.014-daily-routine.md) |
| Daily records | “Eaten” or “skipped” for each meal, with a reason for each skip, every day |
| Weekly summary | Number of meals skipped because of work, the week's workload, and any adjustment to the Daily Routine when the threshold is met |

**Where records live.** Keep meal records wherever you keep your other records: in a notebook, a spreadsheet, or an AI environment. Keep meal times and the reminder to drink water in the Daily Routine.

**Result check:** Every day of the week has a record. The weekly summary includes the number of meals skipped because of work and the workload level. If work displaced three or more meals in a week with a normal workload, the Daily Routine reflects an adjustment.

**Sign of first use.** Today, every scheduled meal has an “eaten” or “skipped” mark, and every skip has a reason.

## The person and the AI environment

Only the person marks meals. The AI environment can ask about the records at Day Close, store them, count the meals skipped because of work during the week, and remind the person to record meals. It does not recommend what to eat, interpret missed meals as signs of illness, or draw medical conclusions. The method works with a notebook or spreadsheet and does not require an AI environment or a Mentor.

## Place in the program

The Learner ([PD.ROLE.001](../02-domain-entities/roles/PD.ROLE.001-learner.md)) uses this method at stage S0, week 2, “Keep the Rhythm” (sleep and meals), alongside Sleep Regime Keeping ([PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)). At this stage, the Learner schedules meals and records them daily without setting a baseline or checking for a decline in meal regularity. Starting at stage S2, topic 5, “Workload and Recovery,” Physical Condition Check ([PD.METHOD.088](PD.METHOD.088-physical-layer-check.md)) uses the meal records. The Learner keeps meals in the Daily Routine and records what happens. They learn to notice skipped meals the same day and adjust the routine instead of putting up with repeated skips. The AI environment stores the records. The environment improves through scheduled meals and daily records, and the Learner gets better at noticing skipped meals the same day. The method does not produce a Work Product. It works without a Mentor.

## Related methods

| Method | Relationship |
|---|---|
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping (LMS.M.001) | Companion method for stage S0, week 2, “Keep the Rhythm.” It also uses the Daily Routine. |
| [PD.METHOD.088](PD.METHOD.088-physical-layer-check.md) Physical Condition Check | Follow-up: counts all meals marked as skipped during the week, compares the total with its threshold, and specifies a recovery action for the next day. |
| [PD.METHOD.009](PD.METHOD.009-planning.md) Planning | Related: use Planning to build and adjust the Daily Routine that includes meals. |
| [PD.METHOD.022](PD.METHOD.022-state-management.md) State Management | Use instead when deciding what work to take on today: start with the morning Assessment. |
| [PD.FORM.138](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md) | Related description of physical condition: defines the general meal regularity threshold, including gaps between meals. |

## Key Distinctions

- [D.191](../01-domain-contract/01B-distinctions.md) Small-action drill ≠ state indicator: in the programs, a glass of water before a meal is a drill and a checklist item. In this method, daily meal records indicate regularity.
- [D.203](../01-domain-contract/01B-distinctions.md) Regularity rule ≠ specific Practice: “three meals a day” is a rule; recording meals is a Practice.
- Meal regularity ≠ diet quality.

## Strengths

| Strength | Tension |
|---|---|
| Work ↔ meals | The flow of work makes it easy to put off a meal. A set time makes room for it in the day. |
| Recording ↔ workload | Recording meals helps reveal skips, but it should not turn into calorie counting. |

## Distortions

| Distortion | What happens |
|---|---|
| Targets instead of regularity | The person counts liters and calories but does not notice meals skipped because of work. |
| Drill as a goal | The person mistakes a small action from the program for a dietary rule. |
| Putting up with skips instead of adjusting | The person records meals skipped because of work week after week but does not change the Daily Routine. |

## Typical failures

- The person fills in the records from memory in the evening and misses some skips.

## Basis in the principles

The review on 27 November 2026 found no direct support in FPF for the meal schedule or thresholds such as three meals a day.

| Pattern | What it supports | Limit |
|---|---|---|
| HCD.3:0, :4.2 | A focus on regularity rather than diet; a boundary for medical questions; separate responsibility for causes of skipped meals, such as workload or scheduling | Supports only the separation of responsibilities. |

## Basis and status

**Status:** `hypothesis`.

**Basis:**
- *Systematic Self-Development* (LMS edition): section 2, “Culture” (three meals a day as a common cultural practice); section 4, “Human States” (adjusting sleep, meal, and physical activity schedules).
- *Methods of Self-Development* (LMS edition): section 9, “Work Products of Planning Practice” (a glass of water before a meal as a daily checklist item) and “Principles of Planning Practice” (planning a glass of water on an empty stomach every day until it becomes automatic); section 3, “Principles of Systematic Slow Reading Practice” (eating at a set time).
- Catalog entry LMS.M.002 (source: *Method Ladder*, July 2025 post), row A4 of the leisure practices catalog, and [PD.FORM.138](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md) (author's decision of 31 May 2026).
- On 16 December 2026, the author kept the method but narrowed its scope. The author removed daily water tracking and kept a reminder to drink water in the Daily Routine. The six-hour rule moved out of the method and remains in PD.FORM.138. This method responds to meals skipped because of work under a normal workload. Physical Condition Check counts all skips, regardless of cause. The author named the method “Meal Regime Keeping.”

**Differences from the guides:** The author's guides do not present a separate method for keeping a meal schedule. On 16 December 2026, the author accepted the proposed daily “eaten” or “skipped” mark, the weekly trigger of three or more meals skipped because of work, and the restriction to weeks with a normal workload. The figure of three meals a day comes from PD.FORM.138 and the leisure practices catalog. No one has tested whether the method and its thresholds transfer to people other than the author.

**Revisit criterion:** Review 28 days of records. If the most recent seven days after the adjustment have a normal workload and work still displaces three or more meals, revisit the method. Do not use a seven-day period with an above-normal workload to draw this conclusion. If the count is zero, there is nothing further to reduce.

---

> 16 December 2026 — Physical Condition Check (PD.METHOD.088) joined the related methods. The reference to physical condition now points to PD.FORM.138.
> 16 December 2026 — The author confirmed the changes to the references to PD.METHOD.088, sleep recording, and the weekly count.
> 16 December 2026 — The author narrowed the method to scheduled meals, daily “eaten” or “skipped” records, and adjustments to the Daily Routine when work displaces meals. A reminder replaced daily water tracking, and the six-hour threshold remained in PD.FORM.138. The definition and weekly review use the same workload condition. Physical Condition Check counts skips regardless of cause. The new name is “Meal Regime Keeping,” and the previous name remains in `aliases`. The description added Steps, The person and the AI environment, Place in the program, the sign of first use, where records live, and Basis and status. It uses “State Management” for PD.METHOD.022 and notes the relationship to method 073.
> 16 December 2026 — The author confirmed the text and set `status: active`.

