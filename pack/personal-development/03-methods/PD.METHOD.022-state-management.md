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
last_updated: 2026-12-26
name: State Management
name_en: State Management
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
summary: '"State Management: rate your state daily on a 0–5 scale (PD.FORM.038) and
  record it in the state log. Before making a decision, check your state against the
  task and choose work that fits your level. Keep your state from dropping below the
  functional level, and adjust one parameter each week. Build capacity through sleep
  and leisure."'
type: domain-entity
---

# PD.METHOD.022 — State Management

> Code in the catalog of methods for life and work in the AI era: **LMS.M.003** “Self-Regulation of Productive State” (inclusion, main card). The catalog, not this card, records the cadence, requirement, and dependency graph.

## Definition

State Management is a method for actively managing your productive state on a 0–5 scale ([PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md)). It has three layers: **monitoring** (seeing your current state), **protection** (keeping it from dropping below the functional level), and **capacity building** (reaching levels 4–5 more often and sustaining them for longer). State is not just a backdrop. It is a resource you can adjust, protect, and develop.

PD.FORM.038 describes the scale, the table for choosing work, and the rule “plan around your state.” This method explains how to manage state as a system, using a log, protective actions, and a weekly adjustment.

State Management is NOT:
- self-diagnosis of illness or anxiety;
- a sleep or meal schedule (these have separate methods, such as [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md));
- a substitute for medical care at levels 0–1.

## Purpose

Without monitoring, you may not notice your state until it reaches a critical point: you push yourself to level 1, then take a long time to recover. This method makes state assessment a daily practice. It helps you check your state against a task before deciding, keep your state from dropping during the day, and use the log to adjust one protection parameter each week.

## Method components

### Daily cycle

| Part | What happens | How to tell it is complete |
|---|---|---|
| Morning assessment | Rate your state on the 0–5 scale: “What level am I at today?” This takes about 30 seconds. | The state log has a row with the date and level. |
| Check your state against the task before deciding | Before choosing a task or making a decision, use the stop moment ([PD.STATE.003](../02-domain-entities/states/PD.STATE.003-stop-moment.md)). Name your current level and the sign that tells you where you are. Then name the goal, available time, and work product. Check the task against the table in [PD.FORM.038 §2](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md): 5 — the most demanding work; 4 — important work; 3 — routine work; 2 — stop everything and recover to level 3 (do a simple mechanical task only if it cannot wait); 1 — do not work; 0 — seek medical care and get help. If the task does not fit, choose a different task or recover first. For urgent work, follow the rule in the same table. | You choose a task that fits your level or record that you have postponed it. |
| Buffer and workday cutoff | Leave some time unscheduled in the DayPlan and set a time to stop working. | The DayPlan includes a buffer and a stop time. |
| Recovery action in response to a signal | If your level drops to 2, stop both important and routine work. Getting back to level 3 is now urgent. Start with a recovery action of about 10 minutes: take a walk, do a breathing exercise, or stretch (microleisure, PD.FORM.038 §4). | The log records the signal and the action. |
| Reassessment | Rate your state again after the action. If it reaches 3 or higher, choose work that fits the new level. If it does not, keep resting and review the day's commitments: what to postpone, scale back, or hand off, and what to tell others. | The log records the sign, the action, your level afterward, what changed in your work, and either a next step or a decision to stop. |
| Evening trigger log | Record what raised or lowered your state during the day. | The day's log entry includes the triggers. |

Self-Observation in the Moment ([PD.METHOD.016](PD.METHOD.016-self-diagnostics.md)) helps you notice a change as it happens. State Management helps you check your state against the task and choose work that fits.

### Two cases

| | Level 2 before demanding work | Level 4, but your attention has wandered |
|---|---|---|
| Sign | You feel clearly tired and are running out of energy. | You are thinking clearly, but you opened a message thread or started exploring a new idea. |
| What you need | Change your state. | Bring your attention back. Your state is fine. |
| Action | Stop everything, take a walk, and reassess your state. | Ask whether the distraction is urgent. If it is, deal with it. If not, write it down and return to the important task you chose. |
| Outcome | If you reach level 3 or higher, choose work that fits. If not, postpone the work and review the rest of the day's commitments. If others urgently need the work and it cannot wait, do the simplest version that meets the need, then rest again. | You resume the chosen work or record why you postponed it. |

Notice level 2 as it happens. For example, if you are at level 2 in the evening, take a walk instead of watching a show, then reassess your state.

The method does not promise that your rating will rise. A deliberate decision to stop is also a result.

### Weekly cycle

| Part | What happens | How to tell it is complete |
|---|---|---|
| Count days at levels 4–5 | Use the state log to count how many workdays that week you spent at levels 4–5. | You record the count. |
| Identify the layer that needs attention | If fewer than 3 out of 5 days qualify, identify the layer that is not working (see the rule below). | You name the layer. |
| Adjust one parameter | Change one specific parameter for the next week. For protection, adjust the limit on important tasks, the buffer, or the workday cutoff. If capacity is the issue, choose one resource and a method for it: sleep ([PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)) or leisure ([PD.METHOD.006](PD.METHOD.006-leisure-organization.md)). | You record what you changed for the next week and why. |

**Which layer needs attention.** It is monitoring if the log has gaps or you entered ratings after the fact. It is protection if the log is complete but shows warning signs: working past the cutoff, a day without a buffer, more than two important tasks in a row, or a morning rating of 2 or lower on two consecutive days. It is capacity if the log is complete and you follow the protection rules, but you still have too few days at levels 4–5. For example, your morning rating stays at 3 or lower for more than three days in a row, leaving no days for important work.

### Method layers

**Monitoring.** The log shows your current level (in the morning, before demanding work, and before making a decision), the trend over 3–5 days (rising, stable, or falling), and the triggers that raise or lower your state. The **state log** has one row per day: the date, morning level, notes on checks and signals, and triggers.

**Protection** covers actions that keep your state from dropping below the functional level (3) and help you recover if it does:

| Mechanism | What it does | When |
|---|---|---|
| Cognitive load limit | Keeps you from doing more than 2 important tasks in a row in one day. | When you plan each day. |
| Buffer | Leaves 15–20% of the day unscheduled. | When you prepare the DayPlan. |
| Workday cutoff | Sets a time to stop working. | Every day, especially when the pace is high. |
| Recovery action | Uses about 10 minutes of microleisure in response to a drop. | When your level drops to 2. |

Take protective action if you want to work “just another half hour” in the evening when your state has already dropped, if you put off a demanding task and switch to easier ones, or if your morning rating is 2 or lower on two consecutive days.

**Capacity building** helps you reach and sustain higher levels through three resources: physical (sleep and moderate movement — [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)), cognitive (varied tasks and restorative leisure — [PD.METHOD.006](PD.METHOD.006-leisure-organization.md)), and meaning (regularly checking how your current work serves a larger intention). This layer has no separate steps. It enters the weekly adjustment when you choose one resource and a method for it. The pack author observes that capacity grows with methods for maintaining composure and shrinks when basic hygiene requirements are consistently neglected ([PD.METHOD.020](PD.METHOD.020-hygienic-minimum.md)).

### The person and the AI environment

You rate your state and check it against the task. In the morning, you can simply tell the AI environment your level. It asks for the level, keeps the state log, and calculates the weekly indicator. It does not assign you a level, points, or a stage based on the rating.

## When to apply

- Every day: rate your state in the morning and check it against the task before deciding.
- When you notice signs of a drop: wanting “just another half hour” in the evening when your state is already low, putting off a demanding task, or rating your state at 2 or lower on two consecutive mornings.
- Every week: count the days at levels 4–5 and make an adjustment.

## When not to apply

- At level 0, seek medical care and get help. At level 1, rest and sleep. If you stay at level 1, seek medical care (PD.FORM.038 §2). This method does not replace those steps.
- If your state is fine but your attention has wandered, bring your attention back to the chosen task rather than trying to recover (see the second case above).
- To notice a change in yourself as it happens and record what you find, use Self-Observation in the Moment ([PD.METHOD.016](PD.METHOD.016-self-diagnostics.md)).
- If you are using up energy by going over anxious thoughts, use Stop Cycle for Anxious Thoughts ([PD.METHOD.042](PD.METHOD.042-stop-cycle.md)).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Productive State Scale | [PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md) | Yes |
| DayPlan | The tasks you check against your state and plan around the buffer and cutoff. | Yes |
| State log | Entries from previous days for the weekly cycle. | Yes |

## Result and how to check it

| Output | Description |
|---|---|
| State log | One row per day: date, level, checks and signals, and triggers. |
| Weekly adjustment record | Number of days at levels 4–5, the layer that needs attention, the parameter you changed, and why. |

**Result check:** You make each log entry on the day it covers, not after the fact. You record which protection parameter you changed for the following week and why.

**First-use marker (LMS.M.003).** On an ordinary day, without a special reason, you record a morning rating on the 0–5 scale.

## Related methods

| Method | Relation |
|---|---|
| [PD.METHOD.016](PD.METHOD.016-self-diagnostics.md) Self-Observation in the Moment | Alongside: use it to notice a change and record what you find. Use State Management to check your state against the task and choose work that fits. |
| [PD.METHOD.006](PD.METHOD.006-leisure-organization.md) Leisure Organization | Next: use it to build capacity. Your state level is an input when choosing leisure activities. |
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping | Next: use it to build capacity through the physical resource. |
| [PD.METHOD.042](PD.METHOD.042-stop-cycle.md) Stop Cycle for Anxious Thoughts | Instead: use it when you notice yourself going over anxious thoughts. |
| [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) Day Rhythm | State Management follows Day Open: rate your state at the start of the day, just after Day Open. Day Rhythm itself does not include state assessment. |

## Key distinctions

- State Management ≠ the state scale: the scale (PD.FORM.038) formalizes the levels; the method explains how to use it to manage your state day to day.
- Protection ≠ capacity building: protection is part of daily operations; capacity develops over weeks and months. Confusing the layers leads to the antipatterns below.
- Checking your state against the task ≠ Self-Observation in the Moment: self-observation gives you a finding; the task check gives you a decision about what to do.
- Choosing work you can handle ≠ changing your state: in the first case, you change the task. In the second, you recover and reassess.
- Managing your state ≠ bringing back your attention: when you are tired, refocusing on demanding work does not help. When you are thinking clearly but get distracted, you do not need to rest.

## Forces

| Force | Tension |
|---|---|
| Protection ↔ capacity building | The method keeps both layers in play. “Protection without capacity building” and “capacity building without protection” occur when one crowds out the other. |
| Load limit ↔ task variety | Protection limits the number of important tasks in a day. Building cognitive capacity calls for varied tasks. Both draw on the same daily budget. |
| Daily rating ↔ weekly trend | Today's level can differ from the weekly trend. Interpret them together rather than adding them up. |

## Distortions

| Distortion | What goes wrong |
|---|---|
| A number instead of triggers | The log comes down to a single number, with no record of what caused the change. |
| Today instead of the trend | You focus on today's rating and miss the weekly pattern that shows which layer needs attention. |

## Typical failure modes

| Failure mode | Sign | Root cause |
|---|---|---|
| Crisis response without monitoring | You push yourself to level 1, then take a long time to recover. | You notice your state only at a critical point. |
| Protection without capacity building | You set aside days for protection, but your baseline does not rise. | Protection is a daily operation, while capacity building takes time. You treat them as the same thing. |
| Capacity building without protection | You try to “boost your energy” and burn out in the process. | Capacity does not develop while you consistently stay below level 3. |
| Neglecting meaning | You are physically and cognitively fine, but you do not want to work. | The pack author observes that beyond stage 2, a sense of meaning is often the most important resource. |
| “I am always at 4–5” | There is no log, and you rate yourself after the fact. | Without monitoring, there are no data. The pack author observes that self-ratings tend to run high. |

Pack failure modes: [PD.FAIL.066](../05-failure-modes/PD.FAIL.066-evening-trap.md) Evening Trap — a breakdown in evening protection; [PD.FAIL.053](../05-failure-modes/PD.FAIL.053-unrecognized-intelligence-deficit.md) Unrecognized Intelligence Deficit — a sign that the work has lost its sense of meaning; [PD.FAIL.062](../05-failure-modes/PD.FAIL.062-entropy-capitulation.md) Entropy Capitulation.

## Relation to learner stages

| Stage | How the method works |
|---|---|
| Casual (1) | You do not notice your state or monitor it. |
| Practitioner (2) | You start monitoring your state and choosing tasks that fit it. |
| Systematic (3) | You apply all three layers. Protection is consistent, and capacity starts to grow. |
| Disciplined (4) | Monitoring is a habit: you rate your level without reminders. Protection is also a habit, and you can manage your capacity. |
| Proactive (5) | State Management is part of how you organize your life, and you extend it to your surroundings. |

## How this differs from PD.FORM.038

PD.FORM.038 defines the 0–5 scale, the table for choosing work (§2), the golden hour rule (§4.1), and entry and exit rituals. The method adds a three-layer framework (monitoring, protection, and capacity building) in place of a single planning rule. It also adds a state log with several daily checkpoints and a weekly indicator, protective mechanisms (buffer, load limit, workday cutoff, and recovery action), and a weekly adjustment to one parameter.

## Basis in the principles

Pattern MNT.4 (“observe and interpret the state of a system”) supports part of the method: question about state → measurement → threshold → action. The pattern does not establish whether the scale applies to people.

## Status

**Status:** The framework is `formed`; the thresholds are hypotheses. The pack author confirmed the text on 26 December 2026.

**Basis:** The pack author's 2025 posts include no. 43 (5 August 2025), “Productive State as an Adjustable Mode (Monitoring + Protection + Capacity Building),” and no. 52 (4 October 2025), “The 0–5 Productive State Scale.” The limits and thresholds — at most 2 important tasks, a 15–20% buffer, 7–8 hours of sleep, and fewer than 3 out of 5 days at levels 4–5 — come from the pack author's experience. They are hypotheses without external support. No one has tested whether they transfer to others, including young people without experience.

**Revisit criterion:** The logs show that adjusting one parameter each week does not change the number of days at levels 4–5, or that the protection rules do not suit most people who use the method.

## Observation on 4 November 2026: using a method again after a disruption

**Scope:** The observation concerns returning to your methods after a disruption in your work rhythm. It belongs to return after disruption (a catalog phase with no code of its own) or to Style Change ([PD.METHOD.069](PD.METHOD.069-style-change.md)), not to State Management. It stays here until the pack author decides where it belongs.

**Status of this clarification:** Application hypothesis. In one reported case, a person stopped using familiar ways of working after a setback. No one measured the causal effect of the proposed intervention.

Distinguish explaining a method, applying it under normal conditions, and applying it again after a disruption in work rhythm. To review the last case, record what happened, the conditions and available resources, the method you chose or the decision to recover, what you did, and the observable result. Record the intention to return separately from the actual return.

A delay in returning is something you can observe. It is not a standalone assessment of mastery or a target for how quickly you should return. If you track it, record when the clock starts, the next available work slot, any forced breaks, and the outcome of the action. Resting, stopping work that is no longer relevant, and revising the plan can all be valid outcomes.

**Hypothesis check:** The review helps you choose an action that fits the current task and available resources. You can show the outcome. **Revisit:** If pressure to speed up increases, breaks go unreported, or the action does not improve the situation, stop using speed as a measure and reconsider how you provide support. One episode does not establish consistency. This clarification does not change the stage rubrics.

Pack Navigation Map: [PD.MAP.001](../07-map/PD.MAP.001.md).

> 15 December 2026 — The pack author confirmed the text.

> 26 December 2026 — The pack author confirmed the level names and the choice of work according to the shared table in PD.FORM.038 §2. The revision added reassessment, two distinctions, and two cases. The pack author confirmed the revised text with one correction: at level 2, stop everything and recover to level 3.

