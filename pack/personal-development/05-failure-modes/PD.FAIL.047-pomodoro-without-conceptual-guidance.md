---
accepted_additions:
- report_item: 4
category: method-failure
created: 2026-03-11
id: PD.FAIL.047
last_updated: 2026-11-04
name: Pomodoro Without Conceptual Guidance
related:
  applies_to:
  - PD.METHOD.001
  violates:
  - PD.D.032
  - PD.D.111
  - PD.D.054
severity: major
status: active
summary: The agent starts a Pomodoro timer without deliberately directing attention
  to the Role, Method, and Work Product. The timer marks intervals mechanically, without
  a stop-moment.
type: methodological
---

# [PD.FAIL.047] Pomodoro Without Conceptual Guidance

---

## Definition

The agent starts a Pomodoro timer without using conceptual guidance of attention. At the start of each interval, the agent makes the S1-to-S2 transition but does not deliberately direct attention to the Role, Method, and Work Product. The timer marks time rather than prompting a deliberate entry into work.

This differs from Time Accounting Confused with Pomodoro (PD.FAIL.001). Here, the agent correctly uses Pomodoro to structure work into intervals but leaves out the conceptual guidance that makes the stop-moment effective.

---

## Error Type

**Type**: `methodological` — correct tool, missing method component

---

## Detection Test

| Symptom | Example |
|---------|---------|
| Timer starts without a pause | The agent starts the timer and immediately begins work |
| No Role declaration | The agent cannot answer “Who am I right now?” when the timer starts |
| No Method awareness | The agent cannot answer “What Method am I applying?” |
| No Work Product orientation | The agent cannot answer “What Work Product am I producing?” |
| Interval used only for concentration | “Pomodoro helps me focus,” with no mention of what guides attention |
| No break ritual | When the timer ends, the agent does not attend to recovery practices such as drinking water, moving, or letting in fresh air |

**Test question**: When the agent starts the timer, do they ask the three questions (Role? Method? Work Product?), or does the timer simply signal “start working”?

---

## Why This Is an Error

| With conceptual guidance | Without conceptual guidance |
|---|---|
| S1 → S2 transition with directed attention | S1 → S2 transition with undirected attention |
| Stop-moment: the agent attends to relevant Distinctions | Timer signal: the agent resumes habitual activity |
| Concepts guide attention (Role, Method, Work Product) | Task familiarity guides attention |
| Each interval offers an opportunity for systemic change | Each interval is just a period of concentration |
| The practice reinforces composure (PD.FORM.024) | The practice addresses only productivity |

The post “Attention in the Moment” (10 January 2025) states: “A stop-moment requires conceptual guidance of attention.” Without that guidance, the S1 → S2 transition still occurs, but it lacks the conceptual orientation that enables behavioral change. The timer helps the agent concentrate, but it does not build awareness.

---

## Root Causes

| Cause | Description |
|-------|-------------|
| Missing ritual | The agent has not learned the three-question entry ritual |
| Timer-centric framing | Pomodoro literature emphasizes intervals and breaks, not conceptual orientation |
| Misunderstanding of PD.D.054 | The agent treats composure as concentration and overlooks the broader Mastery |
| Failure to apply PD.D.111 | The agent treats any S1 → S2 transition as a stop-moment |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Lost opportunity for systemic change** | The stop-moment with conceptual guidance, the main mechanism for changing habits, is absent |
| **Attention drift within the interval** | Without concepts to guide attention, the agent falls back on familiar patterns |
| **False sense of using the Method** | The agent believes they practice time investment but only practice concentration |
| **Poor break quality** | The agent recovers less effectively when they overlook recovery practices after an interval |

---

## Correction

1. Use the three-question ritual when starting the timer: “Who am I right now? (Role) What Method am I applying? (Method) What am I producing? (Work Product)”
2. Distinguish a stop-moment (PD.D.111) from a generic S1 → S2 transition.
3. When the interval ends, take time to drink water, move, or let in fresh air.
4. Recognize that composure (PD.D.054) is broader than concentration.

---

## Teaching Example: A Kitchen and Conceptual Guidance of Attention

To introduce conceptual guidance of attention, compare what a cook, a dishwasher, and a hungry person notice in the same kitchen. First, show how each person's Role and the concepts they use guide what they notice. Then explain where to keep attention during practice: on the Work Product and the concepts the learner is mastering. The example shows what a Pomodoro timer alone does not tell you: what to pay attention to.

## Related Items

| Type | Item | Relationship |
|------|------|-------------|
| Distinction | [PD.D.032](../../01-domain-contract/01B-distinctions.md#d032-extended-pomodoro-vs-classic-pomodoro) | Extended vs Classic Pomodoro |
| Distinction | [PD.D.111](../../01-domain-contract/01B-distinctions.md#d111-stop-moment-vs-s1-s2-transition) | Stop-Moment vs S1-S2 Transition |
| Distinction | [PD.D.054](../../01-domain-contract/01B-distinctions.md#d054-composure-vs-concentration) | Composure vs Concentration |
| Method | [PD.METHOD.001](../../03-methods/PD.METHOD.001-time-accounting.md) | Time Accounting |
| Failure Mode | [PD.FAIL.001](./PD.FAIL.001-time-accounting-is-pomodoro.md) | Related failure mode: Time Accounting Confused with Pomodoro |
| Formalization | [PD.FORM.024](../../02-domain-entities/formalizations/PD.FORM.024-composure-actions.md) | Composure actions (action #5: conceptual guidance) |
| Source | Post “Attention in the Moment” (10 January 2025) | Primary source |

---

*Pack: PD | Kind: FM | SPF.SPEC.001 compliant*

