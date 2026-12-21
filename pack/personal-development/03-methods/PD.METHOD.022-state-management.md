---
applies_to_steps:
- 2
- 3
- 4
- 5
catalog_code: LMS.M.003
created: 2026-05-04
epistemic_stage: formed
id: PD.METHOD.022
last_updated: 2026-12-15
name: State Management
name_en: State Management (monitoring, protection, potential)
related:
  prevents:
  - PD.FAIL.066
  - PD.FAIL.062
  - PD.FAIL.053
  see_also:
  - PD.METHOD.016
  - PD.METHOD.006
  - PD.METHOD.080
  - PD.METHOD.042
  - PD.METHOD.012
  - PD.FORM.003
  - PD.FORM.088
  uses:
  - PD.FORM.038
  - PD.STATE.003
status: active
subtype: method
summary: '''State Management: rate your state daily on a 0–5 scale (PD.FORM.038) and
  record it in the state log, check your state before making a decision and choose
  tasks that match your level, protect your workday from a drop below the working
  level, and adjust one parameter each week. Build capacity through sleep and leisure.'''
type: domain-entity
---

# PD.METHOD.022 — State Management

> Code in the catalog of methods for living and working in the AI era: **LMS.M.003** “Productive State Self-Regulation” (inclusion, primary card). The catalog itself contains the timing, requirements, and dependency graph.

## Definition

State Management is a Method for deliberately managing your productive state on a 0–5 scale ([PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md)). It has three layers: **Monitoring** (know your state), **protection** (keep it from dropping below the working level), and **capacity development** (increase how often you reach levels 4–5 and how long you maintain them). Your state is not a background condition. It is a resource you can adjust, protect, and develop.

PD.FORM.038 §4.1 describes the scale and the rule for planning around your state. This Method explains how to manage your state as a System, using a log, protective actions, and a weekly adjustment.

State Management is NOT:
- self-diagnosis of illness or anxiety;
- a sleep or meal schedule (these use separate Methods, such as [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md));
- a substitute for psychological support at levels 0–1.

## Purpose

Without Monitoring, you may only notice your state at a critical point: you push yourself until you reach level 1, then take a long time to recover. Use this Method to assess your state daily, check whether a task fits your state before making a decision, protect your workday from a drop, and adjust one protection parameter each week based on the log.

## Method Components

### Daily Cycle

| Part | What happens | Completion criterion |
|---|---|---|
| Morning rating | Rate your state on the 0–5 scale: “What level am I at today?” This takes about 30 seconds. | The state log contains the date and level. |
| State-to-task check before a decision | Before choosing a task or making a decision, use the Stop Moment ([PD.STATE.003](../02-domain-entities/states/PD.STATE.003-stop-moment.md)). Name your current level and check whether the task fits it under the daily Protocol in PD.FORM.038 §4.1: deep work at level 5, routine tasks at level 4, simple tasks at level 3, and recovery at levels 0–2. If the task does not fit, choose a different task or recover first. | You choose a task that fits your level or record that you defer the task. |
| Buffer and end of the workday | Leave some time unscheduled in your day plan and set a time to stop working. | The day plan shows a buffer and a stop time. |
| Recovery action in response to a signal | When you notice a drop from level 3 to 2, spend about 10 minutes on a recovery activity, such as a short walk, a breathing exercise, or some light movement (micro-leisure, PD.FORM.038 §4). | The log records the signal and the action. |
| Evening trigger log | Record what raised or lowered your state during the day. | The day's log entry includes the triggers. |

Use Self-Observation in the Moment ([PD.METHOD.016](PD.METHOD.016-self-diagnostics.md)) to notice a shift as it happens. Use State Management to check whether a task fits your state and choose a task accordingly.

### Weekly Cycle

| Part | What happens | Completion criterion |
|---|---|---|
| Count days at levels 4–5 | Use the state log to count how many workdays you spend at levels 4–5 that week. | The log contains the count. |
| Identify the layer that is not working | If fewer than 3 out of 5 days are at levels 4–5, use the rule below to identify the layer. | You name the layer. |
| Adjust one parameter | Change one specific parameter for the following week: the limit on important tasks, the buffer, or the stop time. If capacity is the issue, choose one resource and its Method: sleep ([PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)) or leisure ([PD.METHOD.006](PD.METHOD.006-leisure-organization.md)). | The log records which parameter you change for the following week and why. |

**Which layer is not working?** Monitoring is the issue if the weekly log has gaps or you enter ratings after the fact. Protection is the issue if the log is complete but shows warning signs: you work past the stop time, leave no buffer, take on more than two important tasks in a row, or rate your morning state at level 3 for more than three consecutive days. Capacity is the issue if the log is complete and you follow the protection measures but still have too few days at levels 4–5.

### Method Layers

**Monitoring.** The log shows your current level (in the morning, before demanding work, and before a decision), the trend over 3–5 days (rising, stable, or falling), and the triggers that raised or lowered your state. The **state log** has one entry per day: date, morning level, notes on checks and signals, and triggers.

**Protection** consists of actions that keep your state from falling below the working level of 3:

| Mechanism | What it does | When |
|---|---|---|
| Cognitive load limit | Schedule no more than two important tasks in a row. | When planning each day |
| Buffer | Leave 15–20% of the day unscheduled. | When making the day plan |
| End of the workday | Set a time to stop working. | Daily, especially when the pace is high |
| Recovery action | Spend about 10 minutes on micro-leisure when your state drops. | When your state drops from 3 to 2 |

Take protective action when you want “just another half hour” in the evening even though your state is already low, when you put off a demanding task and switch to simple tasks, or when your morning rating stays at level 3 for more than three consecutive days.

**Capacity development** increases how often and how long you can work at the upper end of the scale. It draws on three resources: physical (sleep and moderate movement — [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)), cognitive (task variety and restorative leisure — [PD.METHOD.006](PD.METHOD.006-leisure-organization.md)), and sense of purpose (regularly checking how your current work serves a larger intention). This layer has no separate steps in the Method. It enters the weekly adjustment when you choose a resource and a Method for it. The pack author observes that capacity grows with Methods that help you stay composed and shrinks when you consistently fall short of the Hygiene Minimum of Development ([PD.METHOD.020](PD.METHOD.020-hygienic-minimum.md)).

### The Person and the AI Environment

You rate your state and check whether the task fits it. The AI Environment asks for your rating in the morning, keeps the state log, and calculates the weekly indicator. It does not assign a rating for you.

## When to Use

- Daily: rate your state in the morning and check whether the task fits your state before making a decision.
- When you notice warning signs: you want “just another half hour” in the evening despite a lower state, you put off a demanding task, or your morning rating stays at level 3 for more than three consecutive days.
- Weekly: count the days at levels 4–5 and make an adjustment.

## When Not to Use

- At levels 0–1 with acute or persistent distress, seek appropriate professional help. This Method does not replace it.
- To notice a shift in yourself as it happens and record what you observe, use Self-Observation in the Moment ([PD.METHOD.016](PD.METHOD.016-self-diagnostics.md)).
- If anxious rumination drains your energy in the moment, use Stop Cycle for Anxious Thoughts ([PD.METHOD.042](PD.METHOD.042-stop-cycle.md)).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Productive State Scale | [PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md) | Yes |
| Day plan | Tasks to check against your state and schedule around the buffer and stop time | Yes |
| State log | Entries from previous days, for the weekly cycle | Yes |

## Result and How to Check It

| Output | Description |
|---|---|
| State log | One entry per day: date, level, checks and signals, and triggers |
| Weekly adjustment record | Number of days at levels 4–5, the layer that is not working, the parameter you change, and why |

**Result check:** You fill in each log entry on the day it covers, not after the fact. The log shows which protection parameter you change for the following week and why.

**First-use criterion (LMS.M.003).** On an ordinary day, without a special reason, you record your morning level on the 0–5 scale.

## Related Methods

| Method | Relationship |
|---|---|
| [PD.METHOD.016](PD.METHOD.016-self-diagnostics.md) Self-Observation in the Moment | Complementary: that Method helps you notice a shift and record it. State Management helps you check whether a task fits your state and choose accordingly. |
| [PD.METHOD.006](PD.METHOD.006-leisure-organization.md) Leisure Organization | After: use it for capacity development. Your state level is an Input for choosing leisure activities. |
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping | After: use it to develop physical capacity. |
| [PD.METHOD.042](PD.METHOD.042-stop-cycle.md) Stop Cycle for Anxious Thoughts | Instead: use it when you notice anxious rumination in the moment. |
| [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) Day Rhythm | After: rate your state at the start of the day, after Day Open. The description of Day Open and Day Close does not include the rating. |

## Key Distinctions

- State Management ≠ Productive State Scale: the scale (PD.FORM.038) formalizes the levels. The Method explains how to manage your state using those levels day to day.
- Protection ≠ capacity development: protection is a daily Operation. Capacity develops over weeks and months. Confusing the two layers leads to the failure modes below.
- State-to-task check ≠ Self-Observation in the Moment: one produces a decision about a task; the other produces an observation.

## Forces

| Force | Tension |
|---|---|
| Protection ↔ capacity development | The Method supports both layers. “Protection without capacity” and “capacity without protection” occur when one displaces the other. |
| Load limit ↔ task variety | Protection limits the number of important tasks in a day. Cognitive capacity benefits from task variety. Both draw on the same daily time budget. |
| Daily rating ↔ weekly trend | Today's level can differ from the weekly trend. Interpret them together instead of adding them up. |

## Distortions

| Distortion | Direction |
|---|---|
| Number instead of triggers | The log records only a number and leaves “What caused the change?” unanswered. |
| Today instead of the trend | Focusing on today's rating hides the weekly pattern that shows which layer is not working. |

## Typical Failures

| Failure | Sign | Root cause |
|---|---|---|
| Crisis response without Monitoring | You push yourself to level 1, then need a long recovery. | You only notice your state at a critical point. |
| Protection without capacity development | You spend days protecting your state, but your baseline does not rise. | You confuse a daily Operation with longer-term development. |
| Capacity development without protection | You try to “boost your energy” and burn out in the process. | Capacity does not grow while your state stays below level 3. |
| Ignoring your sense of purpose | You feel physically and cognitively fine but do not want to work. | The pack author observes that a sense of purpose is often the main resource for people beyond stage 2. |
| “I am always at level 4–5” | You keep no log and rate your state after the fact. | Without Monitoring, there are no data. The pack author observes that people tend to overrate their state. |

Pack failure modes: [PD.FAIL.066](../05-failure-modes/PD.FAIL.066-evening-trap.md) Evening Trap — protection fails in the evening; [PD.FAIL.053](../05-failure-modes/PD.FAIL.053-unrecognized-intelligence-deficit.md) Unrecognized Intelligence Deficit — a sign of a depleted sense of purpose; [PD.FAIL.062](../05-failure-modes/PD.FAIL.062-entropy-capitulation.md) Entropy Capitulation.

## Relationship to Learner Stages

| Stage | How the Method works |
|---|---|
| Casual (1) | The Learner does not notice their state and does not monitor it. |
| Practitioner (2) | The Learner starts Monitoring and begins choosing tasks that match their state. |
| Systematic (3) | The Learner uses all three layers. Protection is consistent, and capacity starts to grow. |
| Disciplined (4) | Monitoring is a habit: the Learner rates their state without reminders. Protection is also a habit, and the Learner can manage their capacity. |
| Proactive (5) | State Management is part of how the Learner organizes their life and extends to how they shape their Environment. |

## Difference from PD.FORM.038 §4.1

PD.FORM.038 §4.1 defines the 0–5 scale, the golden hour rule, task selection by state, and entry and exit rituals. This Method adds a three-layer framework (Monitoring, protection, and capacity development) instead of a single planning rule. It also adds a state log with several rating points per day and a weekly indicator, protection mechanisms (a buffer, a load limit, a stop time, and a recovery action), and a weekly adjustment to one parameter.

## Basis in the Principles

The catalog review finds that pattern MNT.4 (“observe and interpret the state of a System”) partly supports the Method. It supports the sequence “state question → measurement → threshold → action.” Whether the scale applies to people is outside the scope of the pattern.

## Status

**Status:** framework — `formed`; thresholds and targets — hypotheses.

**Basis:** work on the Personal Development Program and two posts by the pack author: No. 43 (5 August 2025), “Productive State as an Adjustable Mode: Monitoring, Protection, and Capacity Development,” and No. 52 (4 October 2025), “The 0–5 Productive State Scale.” The proposed limits and targets — no more than two important tasks, a 15–20% buffer, 7–8 hours of sleep, and fewer than 3 out of 5 days at levels 4–5 as a threshold for adjustment — come from the pack author's Experience. They have no external support. They remain untested with other people, including young people without prior Experience.

**Revisit criterion:** Revisit the Method if the logs show that adjusting one parameter each week does not change the number of days at levels 4–5, or that the protection guidelines do not suit most people who use them.

## Observation on 4 November 2026: Resuming a Method After a Disruption

**Scope:** This observation concerns resuming your usual Methods after a disruption to your Work Rhythm (ORZ). It belongs under Return After a Disruption (a catalog Phase with no code of its own) or Style Change ([PD.METHOD.069](PD.METHOD.069-style-change.md)), not under State Management. It stays here until the pack author decides where it belongs.

**Status:** Application hypothesis. In the reported case, a person stopped using familiar ways of working after a setback. The causal effect of the proposed intervention remains unmeasured.

Distinguish between explaining a Method, applying it under ordinary conditions, and applying it again after a disruption to the Work Rhythm (ORZ). To review the last case, record what happened, the conditions and resources, the Method you choose or your decision about recovery, the action you take, and the observed result. Record the intention to resume separately from whether you actually resume.

Time to resume is an optional observation, not a standalone measure of Mastery or a target for speed. If you record it, specify the start of the measurement period, the next available work slot, any unavoidable interruptions, and the result of the action. Resting, stopping work that no longer matters, and revising the plan can all be valid outcomes.

**Hypothesis check:** The review helps you choose an action that fits the current task and available resources, and you can show the result. **Revisit:** If pressure to move faster increases, interruptions go unreported, or the action does not improve the situation, stop assessing speed and reconsider how you offer support. One episode does not demonstrate consistent use. This note does not change the stage rubrics.

Pack map: [PD.MAP.001](../07-map/PD.MAP.001.md) Pack Navigation Map.

> On 11 December 2026, the pilot decided to move the state-to-task check from PD.METHOD.016 to this Method and to apply this Method after PD.METHOD.012 Day Rhythm.

> On 15 December 2026, the pack author confirmed the text.

