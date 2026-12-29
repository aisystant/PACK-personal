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
summary: 'State Management: rate your state daily on a 0–5 scale (PD.FORM.038) and
  record it in the state log. Before making a decision, check the task against your
  state and choose work that fits. Keep your state from falling below the functional
  level and adjust one parameter each week. Build capacity through sleep and leisure.'
type: domain-entity
---

# PD.METHOD.022 — State Management

> Code in the catalog of lifestyle and work methods for the AI era: **LMS.M.003** “Self-Regulation of Productive State” (activation, main card). The catalog itself contains the catalog view (beat, requirement, dependency graph).

## Definition

State Management is a method for deliberately managing your productive state on a 0–5 scale ([PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md)). It has three layers: **monitoring** (knowing your state), **protection** (keeping it from falling below the functional level), and **capacity development** (reaching levels 4–5 more often and sustaining them longer). Your state is not just a backdrop. It is a resource you can adjust, protect, and develop.

PD.FORM.038 defines the scale, provides a table for choosing work, and sets the rule “plan around your state.” This method explains how to manage your state as a system, with a log, protective actions, and a weekly adjustment.

State Management is NOT:
- a way to diagnose illness or anxiety yourself;
- a sleep or meal schedule (those are separate methods, including [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md));
- a substitute for medical care at levels 0–1.

## Purpose

Without monitoring, you may not notice your state until it reaches a critical point: you push yourself to level 1 and then take a long time to recover. With this method, you rate your state daily, check whether a task fits your state before deciding, protect your state throughout the day, and use the log to adjust one protection parameter each week.

## Method components

### Daily cycle

| Component | What happens | How to tell it is complete |
|---|---|---|
| Morning rating | Rate yourself on the 0–5 scale: “What level am I at today?” This takes about 30 seconds. | The state log contains the date and level. |
| Task fit check before a decision | Before choosing a task or making a decision, use the [stop moment (PD.STATE.003)](../02-domain-entities/states/PD.STATE.003-stop-moment.md). Name your current level, the sign you used to identify it, your goal, the time available, and the work product. Then check the task against [PD.FORM.038 §2](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md): 5 — the most demanding work; 4 — important work; 3 — routine work; 2 — stop everything and recover to 3 (do a simple mechanical task only if it cannot wait); 1 — do not work; 0 — seek medical care and help. If the task does not fit, switch tasks or recover first. Follow the same table for urgent work. | You choose a task that fits your level or record that you postponed it. |
| Buffer and workday cutoff | Leave some time unscheduled in the DayPlan and set a time to stop working. | The DayPlan contains a buffer and a stop time. |
| Recovery action in response to a signal | At level 2, stop both important and routine work. Getting back to level 3 is the urgent task. Start with about 10 minutes of recovery: a walk, breathing exercises, or light movement (microleisure, PD.FORM.038 §4). | The log records the signal and the action. |
| Reassessment | Rate yourself again after the action. If you reach level 3 or higher, choose work that fits the new level. If not, keep resting and review the day's commitments: what to postpone, scale back, or hand off, and what to tell others. | The log records the sign, the action, the level afterward, what changed in the work, and either a pending step or a decision to stop. |
| Evening trigger log | Record what raised and lowered your state during the day. | The day's log entry includes the triggers. |

Noticing a change as it happens is [Self-Observation in the Moment (PD.METHOD.016)](PD.METHOD.016-self-diagnostics.md). Checking whether a task fits your state and choosing accordingly is part of this method.

### Two cases

| | Level 2 before demanding work | Level 4, but attention drifts |
|---|---|---|
| Sign | You feel clearly tired and are running out of energy. | You can think clearly, but you open a message thread or start exploring a new idea. |
| What you need | Change your state. | Refocus your attention. Your state is fine. |
| Action | Stop everything, take a walk, and rate yourself again. | Ask whether the distraction is urgent. If it is, deal with it. If not, write it down and return to the important task you chose. |
| Outcome | If you reach level 3 or higher, work at the new level. If not, postpone the work and review the day's other commitments. If the work is urgent for others and cannot wait, do the simplest version that meets the need, then return to resting. | You continue the work you chose or record why you postponed it. |

Notice level 2 as it happens. For example, if you are at level 2 in the evening, take a walk instead of watching a show, then rate yourself again.

The method does not promise a higher rating. A deliberate decision to stop also counts as an outcome.

### Weekly cycle

| Component | What happens | How to tell it is complete |
|---|---|---|
| Count days at levels 4–5 | Use the state log to count how many workdays you spent at levels 4–5 that week. | You record the count. |
| Identify the layer that needs attention | If fewer than 3 out of 5 days qualify, use the rule below to identify the layer that needs attention. | You name the layer. |
| Adjust one parameter | Change one specific parameter for the next week. Adjust a protection parameter (the limit on important tasks, the buffer, or the workday cutoff). If capacity is the issue, choose one resource and its method: sleep ([PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)) or leisure ([PD.METHOD.006](PD.METHOD.006-leisure-organization.md)). | You record what you changed for the next week and why. |

**Which layer needs attention.** Monitoring: the weekly log has gaps, or you entered ratings after the fact. Protection: the log is complete, but it shows signals such as work past the cutoff, a day without a buffer, more than two important tasks in a row, or a morning rating of 2 or lower on two consecutive days. Capacity: the log is complete and you follow the protection measures, but too few days reach levels 4–5. For example, your morning rating stays at 3 or lower for more than three consecutive days, leaving no days for important work.

### Method layers

**Monitoring.** The log shows your current level (in the morning, before demanding work, and before making a decision), the trend over 3–5 days (rising, stable, or falling), and the triggers that raised or lowered your state. The **state log** has one entry per day: date, morning level, notes on checks and signals, and triggers.

**Protection** covers actions that keep your state at or above the functional level (3) or help you get back to it if your level drops:

| Mechanism | What it does | When |
|---|---|---|
| Cognitive load limit | Do not schedule more than two “important” tasks in a row on any day. | When planning each day |
| Buffer | Leave 15–20% of the day unscheduled. | When preparing the DayPlan |
| Workday cutoff | Set a time to stop working. | Every day, especially when the pace is high |
| Recovery action | Take about 10 minutes of microleisure when your state drops. | When you reach level 2 |

Signals that call for protective action: wanting “another half hour” in the evening when your state is already low; putting off a demanding task and switching to easier ones; or rating yourself at 2 or lower on two consecutive mornings.

**Capacity development** makes higher levels more attainable through three resources: physical (sleep and moderate movement — [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)), cognitive (varied tasks and restorative leisure — [PD.METHOD.006](PD.METHOD.006-leisure-organization.md)), and a sense of purpose (regularly checking how your current work serves a larger intention). This layer has no separate steps. It enters the weekly adjustment when you choose one resource and a method for developing it. The pack author observes that capacity grows with methods that build composure and shrinks when you consistently fall short of the hygiene minimum ([PD.METHOD.020](PD.METHOD.020-hygienic-minimum.md)).

### The person and the AI environment

You rate your state and check whether the task fits it. In the morning, you can simply tell your AI environment your level. It asks for your level, keeps the state log, and calculates the weekly indicator. It does not assign you a level, a score, or a stage based on it.

## When to apply

- Daily: rate your state in the morning and check whether the task fits before making a decision.
- When you notice a drop: you want “another half hour” in the evening despite a low state, you put off a demanding task, or you rate yourself at 2 or lower on two consecutive mornings.
- Weekly: count the days at levels 4–5 and make an adjustment.

## When not to apply

- At level 0, seek medical care and help. At level 1, rest and sleep. If you stay at level 1, seek medical care (see PD.FORM.038 §2). This method does not replace these steps.
- If your state is fine but your attention has drifted, refocus on the work you chose instead of taking a recovery break (see the second case above).
- If you need to notice a change in yourself as it happens and record what you find, use [Self-Observation in the Moment (PD.METHOD.016)](PD.METHOD.016-self-diagnostics.md).
- If anxious thoughts are going around in circles and draining your energy, use the [Stop Cycle for Anxious Thoughts (PD.METHOD.042)](PD.METHOD.042-stop-cycle.md).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Productive state scale | [PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md) | Yes |
| DayPlan | Tasks to check against your state, with a buffer and a workday cutoff | Yes |
| State log | Entries from previous days (for the weekly cycle) | Yes |

## Outcome and how to check it

| Output | Description |
|---|---|
| State log | One entry per day: date, level, checks and signals, and triggers |
| Weekly adjustment record | Number of days at levels 4–5, layer that needs attention, parameter changed, and reason |

**Outcome check:** You fill in the week's log on the days concerned, not after the fact. You record which protection parameter you change for the next week and why.

**First-use indicator (LMS.M.003).** On any ordinary day, without waiting for a special reason, you record your morning level on the 0–5 scale.

## Related methods

| Method | Relationship |
|---|---|
| [PD.METHOD.016](PD.METHOD.016-self-diagnostics.md) Self-Observation in the Moment | Complementary: that method helps you notice a change and record what you find. This method helps you check whether a task fits your state and choose accordingly. |
| [PD.METHOD.006](PD.METHOD.006-leisure-organization.md) Leisure Organization | Use after this method to develop capacity. Use the state level from this method to choose leisure activities. |
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping | Use after this method to develop physical capacity. |
| [PD.METHOD.042](PD.METHOD.042-stop-cycle.md) Stop Cycle for Anxious Thoughts | Use instead of this method when anxious thoughts start going around in circles. |
| [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) Day Rhythm | Rate your state at the start of the day, after Day Open. Day Rhythm itself does not include the state assessment. |

## Key distinctions

- State Management ≠ state scale: the scale (PD.FORM.038) formalizes the levels. The method shows how to manage your state using the scale day to day.
- Protection ≠ capacity development: protection is part of the daily cycle. Capacity develops over weeks and months. Mixing the layers leads to the failure modes below.
- Checking task fit ≠ Self-Observation in the Moment: one helps you decide what to do about the task. The other helps you notice and record a change.
- Choosing work you can handle ≠ changing your state: in the first case, you change the task. In the second, you recover and then rate yourself again.
- Managing your state ≠ refocusing your attention: if you are tired, forcing yourself back to demanding work does not help. If you are thinking clearly but get distracted, you do not need to rest.

## Forces

| Force | Tension |
|---|---|
| Protection ↔ capacity development | The method keeps both layers in play. “Protection without capacity” and “capacity without protection” occur when one crowds out the other. |
| Load limit ↔ task variety | Protection limits the number of important tasks in a day, while building cognitive capacity calls for variety. Both draw on the same time budget. |
| Daily rating ↔ weekly trend | Today's level may differ from the weekly trend. Interpret them together rather than adding them up. |

## Distortions

| Distortion | What goes wrong |
|---|---|
| A number instead of triggers | The log contains only a number, leaving the question “What caused the change?” unanswered. |
| Today instead of the trend | You focus on today's rating and miss the weekly pattern that shows which layer needs attention. |

## Typical failure modes

| Failure mode | Sign | Root cause |
|---|---|---|
| Crisis response without monitoring | You push yourself to level 1 and then take a long time to recover. | You notice your state only when it reaches a critical point. |
| Protection without capacity | You set aside days for protection, but your baseline does not rise. | You confuse protection, a daily operation, with capacity development. |
| Capacity without protection | You try to “boost your energy” and burn out in the process. | Capacity does not grow while your level stays below 3. |
| Ignoring a sense of purpose | You feel fine physically and cognitively, but you do not want to work. | The pack author observes that beyond stage 2, a sense of purpose is often the main resource. |
| “I am always at 4–5” | You have no log and rate yourself after the fact. | Without monitoring, you have no data. The pack author observes that people tend to overrate themselves. |

Pack failure modes: [PD.FAIL.066](../05-failure-modes/PD.FAIL.066-evening-trap.md) Evening Trap — protection breaks down in the evening; [PD.FAIL.053](../05-failure-modes/PD.FAIL.053-unrecognized-intelligence-deficit.md) Unrecognized Intelligence Deficit — a sign that your sense of purpose has weakened; [PD.FAIL.062](../05-failure-modes/PD.FAIL.062-entropy-capitulation.md) Entropy Capitulation.

## Relationship to learner stages

| Stage | How the method works |
|---|---|
| Occasional (1) | You do not notice your state or monitor it. |
| Practitioner (2) | You start monitoring and begin choosing tasks that fit your state. |
| Systematic (3) | You apply all three layers. Protection is reliable and capacity begins to grow. |
| Disciplined (4) | Monitoring and protection are habits. You rate your state without reminders and can manage your capacity. |
| Proactive (5) | State Management becomes part of how you organize your life and extends to your surroundings. |

## How this method differs from PD.FORM.038

PD.FORM.038 defines the 0–5 scale with a table for choosing work (§2), the golden hour rule (§4.1), and entry and exit rituals. This method adds a three-layer framework (monitoring, protection, and capacity) in place of a single planning rule; a state log with several checkpoints per day and a weekly indicator; protective mechanisms (a buffer, a load limit, a workday cutoff, and a recovery action); and a weekly adjustment of one parameter.

## Basis in the principles

Pattern MNT.4 (“observe and interpret the state of a system”) partly supports this method. It provides the structure “question about state → measurement → threshold → action.” Whether the scale applies to people is outside the scope of the pattern.

## Status

**Status:** framework — `formed`; recommended thresholds and limits — hypotheses. The pack author confirmed the text on 26 December 2026.

**Basis:** The pack author's 2025 posts: No. 43 (5 August 2025), “Productive State as an Adjustable Regime (Monitoring + Protection + Capacity Development),” and No. 52 (4 October 2025), “The 0–5 Productive State Scale.” The guidelines “no more than 2 important tasks,” “a 15–20% buffer,” “7–8 hours of sleep,” and “fewer than 3 out of 5 days at levels 4–5” are hypotheses based on the pack author's experience, with no external evidence. They remain untested in other people, including young people without experience.

**Review criterion:** Revisit the method if the logs show that adjusting one parameter per week does not change the number of days at levels 4–5, or that the protection guidelines do not suit most people who use the method.

## Observation on 4 November 2026: reapplying a method after a disruption

**Scope:** This observation concerns returning to your methods after a disruption to your work rhythm. It belongs under Return after a Disruption (a catalog phase without its own code) or [Style Change (PD.METHOD.069)](PD.METHOD.069-style-change.md), not State Management. It remains here until the pack author decides where to place it.

**Status of the clarification:** hypothesis about application. In one case, a person stopped using familiar methods after a setback. No one measured the causal effect of the proposed intervention.

Distinguish explaining a method, applying it under normal conditions, and applying it again after a disruption to the work rhythm. To review the last case, record what happened, the conditions and resources, the method chosen or the decision to recover, the action taken, and the observable result. Record the intention to return separately from the actual return.

Time to return is something you can observe. It is neither a standalone measure of mastery nor a speed target. If you track it, record the starting point, the next available work slot, unavoidable interruptions, and the outcome of the action. Resting, stopping work that is no longer relevant, and revising the plan can all be justified outcomes.

**Hypothesis check:** The review helps you choose an action that fits the current task and available resources, and you can show the result. **Revisit:** If pressure to speed up increases, people hide interruptions, or the action does not improve the situation, stop judging by speed and reconsider how you provide support. One episode does not establish reliability. This clarification does not change the stage rubrics.

[Pack Navigation Map (PD.MAP.001)](../07-map/PD.MAP.001.md).

> 11 December 2026 — The task fit check moved here from the previous version of PD.METHOD.016. The relationship to PD.METHOD.012 became “after.”

> 15 December 2026 — The pack author confirmed the text.

> 26 December 2026 — The pack author adopted the shared work-selection table in PD.FORM.038 §2, replacing the earlier guidance to do routine work at level 4. The revision also added reassessment, two distinctions, and two cases. The pack author set the level names and work choices and confirmed the revised text with one correction: at level 2, stop all work and recover to level 3.

