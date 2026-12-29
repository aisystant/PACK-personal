---
id: PD.METHOD.006
name: Leisure Organization
name_en: Leisure Organization (echeloned leisure)
status: active
summary: Organize leisure across six time horizons—minutes, hours, days, weeks, months,
  and years—so that each supports recovery. List your practices by horizon, fill the
  gaps, schedule the practices, choose leisure each day based on your current state
  level, and review actual use at least once a quarter.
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

> Code in the catalog of lifestyle and work methods for the AI era: **LMS.M.004** "Leisure Organization" (included as the primary card). The catalog keeps its own view of cadence, requirements, and the dependency graph. This card does not duplicate it.

## Definition

Leisure Organization is a method for choosing, scheduling, and reviewing leisure practices so that every time horizon includes leisure, from minutes to months and years. The [Echeloned Leisure Framework](../02-domain-entities/formalizations/PD.FORM.066-echeloned-leisure-framework.md) (PD.FORM.066) defines six horizons: minutes, hours, days, weeks, months, and years. Some versions also distinguish quarters.

**Leisure** is an activity whose main benefit comes from the activity itself, not from its outcome ([D.020](../01-domain-contract/01B-distinctions.md#d020-leisure-vs-work)). The method calls this benefit **impressions**. An **echelon** is a time horizon with its own duration and type of recovery. Leisure at one horizon does not replace leisure at another (PD.FORM.066 §2).

Leisure Organization is NOT:
- the leisure practice itself (swimming, reading fiction, or taking a trip are activities that the method schedules);
- passive "rest" in front of a screen (the pack author observes that scrolling feeds and watching shows leave weak impressions and do little to restore energy);
- unplanned "doing nothing" (that is the absence of a method, not a method);
- work disguised as leisure (if the outcome matters more than the activity itself, it is work).

## Purpose

Without planning across horizons, recovery depends on one kind of rest. You may not notice a gap until fatigue has already built up. The method keeps leisure on every horizon and checks once a quarter that you use each horizon in practice, not just on paper.

Expected benefits (the pack author's hypothesis, not measured in practice): enough recovery to sustain productive work (6–9 hours a day); prevention of burnout; and a richer life through stronger impressions and a wider range of roles.

## Method components

| Component | What happens | How to tell it is complete |
|---|---|---|
| List leisure by horizon | List the leisure practices you actually have at each of the six horizons in PD.FORM.066. | The practice table ([My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md), PD.WP.013) shows a practice or marks the horizon as "empty". |
| Fill empty horizons | Choose a practice for each empty horizon from the [Leisure Practices Catalog](../02-domain-entities/catalogs/PD.CAT.002-leisure-practices.md) (PD.CAT.002) or choose one of your own. Leave no horizon empty (PD.FORM.066 §2). Plan practices at the month and year horizons well in advance. | The minute, hour, day, and week horizons have regular practices. The month and year horizons each have a practice with a date or a "not scheduled" mark. |
| Schedule practices | Set aside time in your daily and weekly routines for practices at the minute, hour, day, and week horizons. Set dates in the annual plan for practices at the month and year horizons. The **routine** records when practices take place across horizons. A **practice** is a specific activity with a stated horizon. | [Daily Routine](../04-work-products/PD.WP.014-daily-routine.md) (PD.WP.014) lists the times for practices. |
| Match leisure to your state level | Each day, use [State Management](PD.METHOD.022-state-management.md) (PD.METHOD.022) to determine your level on the [Productive State Scale](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md) (PD.FORM.038). Then choose leisure based on the scale (see below). | The daily leisure record lists a practice and its horizon or says "none". |
| Review actual use | At least once a quarter, check the last-use dates to see which horizons you actually use. If you do not use a horizon, return to the step for filling empty horizons. | The review record shows the date and lists the unused horizons. |

### Weekly check-in

Once a week, update the status of your practices in the [My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md) table (PD.WP.013) and add leisure activities to the WeekPlan. You can set up the table for a season. See *Self-Development Methods*, section 6, "Second Phase — 'Ability'", items 2 and 4: "Regularly (once a week) review how you apply the principles of the practice … and how you carry out your leisure practices"; "You can choose practices by season." The quarterly review still applies: it checks which horizons you do not use.

### Leisure by state level

PD.FORM.038 (§2) is the authoritative source for the scale. This table covers only leisure:

| Level | What the scale prescribes |
|---|---|
| 0 — Critical | Contact a doctor and accept help. Do not use a leisure practice. |
| 1 — Exhaustion | Do not work. Rest and sleep. If this state persists, contact a doctor. |
| 2 — Decline | Stop all tasks, both important and routine. Recover, for example by taking a walk, until you reach level 3. Then reassess your state. Do a simple, mechanical task only if it cannot wait. |
| 3–5 | Follow the scale's guidance for work and your routine for leisure. |

Demanding or stimulating practices can hinder recovery at lower levels. Match leisure to your level so that trying to recover does not leave you even more exhausted. [State-Dependent Task Allocation](../02-domain-entities/formalizations/PD.FORM.068-state-dependent-task-allocation.md) (PD.FORM.068) applies the same principle to work tasks.

### The person and the AI environment

You carry out the method: you choose the practices, do them, and assess your state. The AI environment stores the practice table, reminds you about the quarterly review, and asks about empty horizons. It does not choose leisure for you.

## When to use it

- You do not notice fatigue until it has already built up.
- Your rest does not restore you because you spend your free time on passive "rest".
- You have no extended break during the year, or you have leisure at some horizons but not at others.

## When not to use it

- You need to swap out one "easy" pleasure when the urge arises, not build a leisure system. Apply [Style Change](PD.METHOD.069-style-change.md) (PD.METHOD.069) to that trigger and choose a replacement from the "Complex Pleasures" section of [My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md) (PD.WP.013).
- Your state is at level 0: do not use a leisure practice. Contact a doctor and accept help. At level 1, do not choose a practice. The scale prescribes only rest and sleep (see "Leisure by state level" above).
- You need to stabilize your sleep schedule. Use [Sleep Regime Keeping](PD.METHOD.080-sleep-regime-keeping.md) (PD.METHOD.080).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Time Budget | Free time across horizons | Yes |
| Financial budget | Money available for leisure practices | Yes |
| Physical capabilities | What your health allows and limits | Yes |
| Sleep schedule and Daily Routine | The schedule into which you fit leisure | Yes |
| State level | From State Management (PD.METHOD.022) | Yes |
| Available roles and people | People and communities you can spend leisure time with | No |

## Results and how to check them

| Output | Description |
|---|---|
| [My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md) table (PD.WP.013) | Practices across six horizons, each with its last-use date and weekly status |
| [Daily Routine](../04-work-products/PD.WP.014-daily-routine.md) (PD.WP.014) | Times for practices at the minute, hour, and day horizons. Practices at the week horizon go in the weekly routine. |
| Quarterly review record | Date and list of unused horizons |

**How to check the result:** The table lists a practice for each horizon and a last-use date for each practice. It also records the most recent quarterly review. Strong impressions and physical and mental recovery are claimed benefits of the method. You can assess them only through self-reporting, so they do not serve as evidence that you completed the method.

**First-use indicator (LMS.M.004).** On any day, without waiting for a special occasion, record the day's leisure at the minute and hour horizons, or record that there was none.

## Related methods

| Method | Relationship |
|---|---|
| [PD.METHOD.022](PD.METHOD.022-state-management.md) State Management | Use first: it provides the state level you need to choose leisure. |
| [PD.METHOD.069](PD.METHOD.069-style-change.md) Style Change | Use instead when you need to swap out one "easy" pleasure when the urge arises, not build a leisure system. Choose a replacement from the "Complex Pleasures" section of My Leisure Practices (PD.WP.013). |
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping | Use alongside: without sleep, leisure does not restore you. |
| [PD.METHOD.001](PD.METHOD.001-time-accounting.md) Time Accounting | Provides data on how much time you actually spend on leisure. |
| [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing | See also: you can set time and money budgets for leisure during strategizing. |

## Key distinctions

- [D.020](../01-domain-contract/01B-distinctions.md#d020-leisure-vs-work) Leisure ≠ work: leisure focuses on the activity itself, while work focuses on the outcome. Confusing them undermines both.
- Leisure practice ≠ Leisure Organization: a practice is the activity itself. Leisure Organization manages a system of practices across horizons.
- One horizon ≠ another horizon: recovery at one horizon does not replace recovery at another (PD.FORM.066 §2).

## Forces

| Force | Tension |
|---|---|
| Leisure for its own sake ↔ leisure as recovery for work | The definition distinguishes leisure by where its benefit lies: in the activity itself. The purpose of the method, however, is recovery for work. Leisure is expected to be worthwhile on its own and useful for work. |
| Leisure at every horizon ↔ limits on time, money, and health | The requirement to leave no horizon empty competes with these limits. Cover horizons 1–3 as a minimum and plan horizons 4–6 well in advance. |
| Matching leisure to your state ↔ following a routine | Choosing leisure based on your state that day can conflict with a regular routine. Without a routine, leisure becomes ad hoc and its benefits do not build over time. |

## Distortions

| Distortion | What happens |
|---|---|
| Visible achievements eclipse impressions | Attention shifts toward practices that offer a "trophy", such as a trip you can check off or a skill you can acquire. You undervalue practices whose only benefit comes from the activity itself. |
| A familiar practice replaces checking your state | You pick the same familiar activity at every level. You skip the state check and choose leisure that does not match your level. |

## Typical failures

- Passive "rest": screens and feeds leave weak impressions and do little to relieve mental fatigue.
- No routine: leisure is ad hoc and unreliable, so its benefits do not build over time.
- Late detection of fatigue: the signal comes too late. Schedule leisure in advance rather than waiting until you feel tired.
- Neglecting sleep and routine: without them, the other practices do not work.
- A one-sided life: all work leads to burnout, while all leisure leaves no room for achievement.
- Harmful habits, such as smoking and drinking alcohol, disrupt your rhythm and consume time and attention.
- Empty horizons: you have leisure at some horizons but not at others.

## Support from the principles

Pattern MNT.2 ("choose and review a maintenance policy") partly supports the method. Running several maintenance policies at once resembles organizing leisure across horizons, but applying the pattern to rest is an analogy and remains a hypothesis. The principles do not include a dedicated method for leisure or recovery.

## Status

**Status:** `hypothesis`.

**Basis:** The pack author's experience and the Aisystant methodology. The state levels come from the [0–5 Productive State Assessment Scale](https://systemsworld.club/t/shkala-oczenki-produktivnogo-sostoyaniya-ot-0-do-5/31341). PD.FORM.038 is the authoritative source for the scale in this pack. The recovery claims, including the use of sleep quality as an overall indicator, are the pack author's hypotheses. The description cites no research, and the pack author has not verified whether the method applies to other people, including young people with no prior experience.

**Review criterion:** Revisit the method if evidence shows that unstructured, spontaneous leisure provides the same recovery and life satisfaction.

Pack map: [PD.MAP.001](../07-map/PD.MAP.001.md).

> 15 December 2026 — The pack author confirmed the text, and the "agent-written text" labels were removed.

> 26 December 2026 — The pilot approved adding a weekly check-in for leisure practices based on *Self-Development Methods*. The addition initially awaited confirmation from the pack author.

> 26 December 2026 — The pack author confirmed the addition after an independent check, and the "agent-written text" labels were removed.

> 26 December 2026 — The "Leisure by state level" table was updated to match the pack author's scale (PD.FORM.038 §2).

