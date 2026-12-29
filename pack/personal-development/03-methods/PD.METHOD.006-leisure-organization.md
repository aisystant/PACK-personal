---
id: PD.METHOD.006
name: Leisure Organization
name_en: Leisure Organization (echeloned leisure)
status: active
summary: Organize leisure across six time horizons—minutes, hours, days, weeks, months,
  and years—so that each supports recovery. List your practices by horizon, fill gaps,
  schedule the practices, choose leisure each day to match your current state, and
  review actual use at least once a quarter.
catalog_code: LMS.M.004
sota: hypothesis
created: 2026-02-11
last_updated: 2026-12-26
related:
  fails_with: []
  follows: []
  precedes: []
  produces:
  - PD.WP.013
  - PD.WP.014
  requires_role:
  - PD.ROLE.001
  see_also:
  - PD.METHOD.069
  - PD.METHOD.080
  - PD.METHOD.001
  - PD.METHOD.008
  - PD.FORM.009
  uses:
  - PD.D.020
  - PD.FORM.066
  - PD.FORM.038
  - PD.CAT.002
  - PD.METHOD.022
tags:
- leisure
- recovery
- horizons
- routine
- state
---

# PD.METHOD.006 — Leisure Organization

> Code in the catalog of lifestyle and work methods for the AI era: **LMS.M.004** “Leisure Organization” (activation, main card). The catalog holds the cadence, requirement, and dependency graph. This card does not duplicate them.

## Definition

Leisure Organization is a method for choosing, scheduling, and reviewing leisure practices so that every time horizon has leisure, from minutes to months and years. The method uses the same horizons as the echeloned leisure framework ([PD.FORM.066](../02-domain-entities/formalizations/PD.FORM.066-echeloned-leisure-framework.md)): minutes, hours, days, weeks, months, and years. Some versions also distinguish quarters. The author calls these horizons time intervals.

**Leisure** is an activity whose main benefit comes from the process rather than the result ([D.020](../01-domain-contract/01B-distinctions.md#d020-leisure-vs-work)). The method calls this benefit **impressions**. An **echelon** is a time horizon with its own duration and type of recovery. Organizing leisure into echelons means that leisure on one horizon does not replace leisure on another (PD.FORM.066 §2).

Leisure Organization is NOT:
- the leisure practice itself (swimming, reading fiction, and taking a trip are activities the method helps schedule);
- passive screen-based “rest” (the author observes that scrolling feeds and watching series leave weak impressions and do little to support recovery);
- unplanned “doing nothing” (this is the absence of a method, not a method);
- work disguised as leisure (if the result matters more than the process, it is work).

## Purpose

Without planning across horizons, recovery depends on one type of rest. Gaps only become apparent after fatigue builds up. The method keeps leisure on every horizon and checks once a quarter whether the practices actually happen, rather than just appear in a plan.

Expected benefits (the author's hypothesis, not measured in practice): recovery that supports sustained productive work (6–9 hours a day in an earlier version); burnout prevention; and a richer life through strong impressions and a wider range of roles.

## Method Components

| Component | What happens | Completion criterion |
|---|---|---|
| List leisure practices by horizon | List the leisure practices you actually use on each of the six horizons in PD.FORM.066. | A practice table ([PD.WP.013](../04-work-products/PD.WP.013-my-leisure-practices.md)) with a practice or an “empty” mark for each horizon |
| Fill empty horizons | Choose a practice for each empty horizon from the leisure practices catalog ([PD.CAT.002](../02-domain-entities/catalogs/PD.CAT.002-leisure-practices.md)) or choose one of your own. No horizon should remain empty (PD.FORM.066 §2). Plan practices on the month and year horizons well in advance. | Regular practices for the minute, hour, day, and week horizons; for the month and year horizons, a practice with a date or a “not planned” mark |
| Add practices to the routine | Set aside time in your daily and weekly routines for practices on the minute, hour, day, and week horizons. Set dates in your annual plan for practices on the month and year horizons. The **routine** records when practices take place on each horizon. A **practice** is a specific activity with a stated horizon. | A Daily Routine ([PD.WP.014](../04-work-products/PD.WP.014-daily-routine.md)) that shows when practices take place |
| Match leisure to your state level | Each day, use State Management ([PD.METHOD.022](PD.METHOD.022-state-management.md)) to determine your level on the productive state scale. Then choose leisure according to [PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md) (see below). | A daily leisure entry with the practice and horizon, or a “none” entry |
| Review actual use | At least once a quarter, check the last-used dates to see which horizons are actually in use. Treat any unused horizon as empty and fill it again. | A review entry with the date and a list of unused horizons |

### Weekly Check-In

Once a week, record the current status of your practices in the practice table ([PD.WP.013](../04-work-products/PD.WP.013-my-leisure-practices.md)) and add leisure activities to your WeekPlan. You can set up the table for a season. See *Self-Development Methods*, section 6, “Second Stage: Ability,” points 2 and 4: “Regularly (once a week) review how you apply the practice principles … and carry out your leisure practices”; “You can choose practices based on the season.” Keep the quarterly review: it identifies unused horizons.

### Leisure by State Level

PD.FORM.038 (§2) defines the scale. This table covers only what it says about leisure:

| Level | What the scale prescribes |
|---|---|
| 0 — Critical | Seek medical care and accept help. Do not use a leisure practice. |
| 1 — Exhaustion | Do not work. Rest and sleep. If this persists, seek medical care. |
| 2 — Decline | Stop everything, including both important and routine tasks. Recover, for example by taking a walk, until you reach level 3. Then assess your state again. Do a simple, mechanical task only if it cannot wait. |
| 3–5 | Follow the scale's guidance for work and your routine for leisure. |

Demanding or stimulating practices can hinder recovery at lower levels. Matching the practice to your state keeps “recovery” from further exhausting you. The same principle applies to work tasks in [PD.FORM.068](../02-domain-entities/formalizations/PD.FORM.068-state-dependent-task-allocation.md).

### The Person and the AI Environment

You carry out the method: you choose and do the practices and assess your state. The AI environment stores the practice table, reminds you about the quarterly review, and asks about empty horizons. It does not choose leisure for you.

## When to Use

- You notice fatigue only after it builds up.
- Rest does not help you recover because passive “rest” takes up your free time.
- You have no extended break all year, or you have leisure on some horizons but not on others.

## When Not to Use

- You want to respond to a craving for an “easy” pleasure in the moment, not build a leisure system. Use Style Change ([PD.METHOD.069](PD.METHOD.069-style-change.md)) with the craving as the trigger. Choose a replacement from the “Demanding Pleasures” section of the practice table ([PD.WP.013](../04-work-products/PD.WP.013-my-leisure-practices.md)).
- Your state is at level 0: do not use a leisure practice. Seek medical care and accept help. At level 1, do not choose a practice: the scale calls only for rest and sleep (see “Leisure by State Level” above).
- You need to get your sleep on track. Use Sleep Regime Keeping ([PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md)).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Time Budget | Free time across horizons | Yes |
| Financial budget | Money available for leisure practices | Yes |
| Physical capabilities | What your health allows and limits | Yes |
| Sleep regime and Daily Routine | The foundation for scheduling leisure | Yes |
| State level | From State Management (PD.METHOD.022) | Yes |
| Available roles and people | People and communities to share leisure activities with | No |

## Outputs and How to Check Them

| Output | Description |
|---|---|
| Practice table ([PD.WP.013](../04-work-products/PD.WP.013-my-leisure-practices.md)) | Practices across six horizons, each with the last date you actually did it and a weekly status entry |
| Daily Routine ([PD.WP.014](../04-work-products/PD.WP.014-daily-routine.md)) | Scheduled times for practices on the minute, hour, and day horizons; practices on the week horizon go in the weekly routine |
| Quarterly review entry | Date and list of unused horizons |

**Output check:** Every horizon in the table has a practice, every practice has a last-used date, and the latest quarterly review has an entry. Strong impressions and physical and mental recovery are claimed benefits. They rely on self-report alone, so they do not count as evidence of completion.

**First-use criterion (LMS.M.004).** On any day, without waiting for a special occasion, log that day's leisure on the minute and hour horizons or record that there was none.

## Related Methods

| Method | Relationship |
|---|---|
| [PD.METHOD.022](PD.METHOD.022-state-management.md) State Management | Use first: it provides the state level for choosing leisure. |
| [PD.METHOD.069](PD.METHOD.069-style-change.md) Style Change | Use instead to respond to a craving for an “easy” pleasure in the moment rather than build a leisure system. Choose a replacement from the “Demanding Pleasures” section of the practice table (PD.WP.013). |
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping | Use alongside: without sleep, leisure does not support recovery. |
| [PD.METHOD.001](PD.METHOD.001-time-accounting.md) Time Accounting | Provides data on how much time you actually spend on leisure. |
| [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing | See also: use strategizing to set time and money budgets for leisure. |

## Key Distinctions

- [D.020](../01-domain-contract/01B-distinctions.md#d020-leisure-vs-work) Leisure ≠ work: leisure focuses on the process; work focuses on the result. Confusing them undermines both.
- Leisure practice ≠ Leisure Organization: a practice is the activity itself. Leisure Organization maintains a set of practices across time horizons.
- One horizon ≠ another: recovery on one horizon does not replace recovery on another (PD.FORM.066 §2).

## Forces

| Force | Tension |
|---|---|
| Leisure for its own sake ↔ leisure as recovery for work | The definition distinguishes leisure by where its benefit comes from: the process. The purpose of the method also includes recovery for work. Leisure is expected to be worthwhile in itself and to support work. |
| Leisure on every horizon ↔ limited time, money, and physical capacity | The requirement to leave no horizon empty conflicts with limits on the inputs. Cover horizons 1–3 at a minimum and plan horizons 4–6 well in advance. |
| Matching leisure to your state ↔ keeping a routine | Choosing leisure based on your state that day can conflict with keeping a steady routine. Without a routine, leisure becomes unpredictable and its benefits do not build up. |

## Distortions

| Distortion | Direction |
|---|---|
| Visible achievements overshadow impressions | Attention shifts to practices with a “trophy,” such as a trip checked off a list or a skill acquired. Practices that offer benefits only in the process get undervalued. |
| Sticking with a familiar practice instead of checking your state | You choose the same activity at every level and skip the state check. The activity does not match your level. |

## Common Failures

- Passive “rest”: screens and feeds leave weak impressions and do little to help you recover mentally.
- No routine: leisure is unpredictable and unreliable, and its benefits do not build up.
- Noticing fatigue too late: by the time you feel tired, fatigue has already built up. Schedule leisure in advance instead of waiting for the signal.
- Ignoring Sleep and Daily Routine: without them, the other practices do not work.
- A one-sided life: all work leads to burnout; all leisure leaves nothing accomplished.
- Harmful habits such as smoking and drinking disrupt your rhythm and take up time and attention.
- Empty horizons: you have leisure on some horizons but not on others.

## Support from the Principles

The catalog review identifies partial support from pattern MNT.2 (“choose and review a maintenance policy”). Keeping several maintenance policies in effect at once resembles organizing leisure into echelons, but applying the pattern to leisure is an analogy and remains a hypothesis. The principles do not include a dedicated method for leisure or recovery.

## Status

**Status:** `hypothesis`.

**Basis:** The pack author's experience and Aisystant methodology. The scale comes from [“Productive State Rating Scale from 0 to 5”](https://systemsworld.club/t/shkala-oczenki-produktivnogo-sostoyaniya-ot-0-do-5/31341). PD.FORM.038 defines it in the pack. The claims about recovery, including sleep quality as an overall indicator, are the pack author's hypotheses. The description cites no research. The method remains untested with other people, including young people with no experience using it.

**Review criterion:** Evidence emerges that unstructured leisure provides the same recovery and life satisfaction.

Pack Navigation Map: [PD.MAP.001](../07-map/PD.MAP.001.md).

> 15 December 2026 — The pack author confirmed the text, and the “agent-written” labels were removed.

> 26 December 2026 — A weekly check-in for leisure practices was added based on *Self-Development Methods*. The agent-written addition was pending confirmation by the pack author.

> 26 December 2026 — The pack author confirmed the addition after an independent check, and the “agent-written” labels were removed.

> 26 December 2026 — The “Leisure by State Level” table was aligned with the pack author's scale (PD.FORM.038 §2).

