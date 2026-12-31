---
id: PD.METHOD.006
name: Leisure Organization
name_en: Leisure Organization
status: active
summary: Organize leisure across six time horizons—minutes, hours, days, weeks, months,
  and years—to support recovery at each one. List your practices by horizon, fill
  the gaps, schedule the practices, choose leisure each day based on your current
  state, and review actual use at least once a quarter.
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

> Code in the catalog of methods for living and working in the AI era: **LMS.M.004** “Leisure Organization” (inclusion, primary card). The catalog keeps the cadence, requirement, and dependency graph. This card does not.

## Definition

Leisure Organization is a method for choosing, scheduling, and reviewing leisure practices so that each time horizon has some leisure, from minutes to months and years. The method uses the time horizons in the echeloned leisure framework ([PD.FORM.066](../02-domain-entities/formalizations/PD.FORM.066-echeloned-leisure-framework.md)). The author calls them time intervals: minutes, hours, days, weeks, months, and years. The framework sometimes treats quarters as a separate horizon.

**Leisure** is an activity whose main benefit comes from doing it rather than from its result ([D.020](../01-domain-contract/01B-distinctions.md#d020-leisure-vs-work)). The method calls this benefit **impressions**. An **echelon** is a time horizon with its own duration and kind of recovery. Organizing leisure into echelons means that leisure on one horizon does not replace leisure on another (PD.FORM.066 §2).

Leisure Organization is NOT:
- the leisure practice itself (swimming, reading fiction, or taking a trip are activities the method schedules);
- passive “rest” in front of a screen (the author observes that feeds and series leave weak impressions and do little to help you recover);
- unplanned “doing nothing” (an absence of method rather than a method);
- work disguised as leisure (if the result matters more than the process, it is work).

## Purpose

Without planning across time horizons, recovery depends on one kind of rest. You only notice a gap once fatigue has built up. The method keeps leisure on every horizon and checks once a quarter whether you actually use each horizon, rather than merely planning for it.

Expected benefits (the author's hypothesis, not measured in practice): recovery that supports sustained productive work (6–9 hours a day in the earlier record); burnout prevention; and a richer life through stronger impressions and a wider range of roles.

## Method components

| Component | What you do | Completion criterion |
|---|---|---|
| Inventory leisure by horizon | Record which leisure practices you actually have on each of the six horizons in PD.FORM.066. | The [My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md) table lists a practice or marks “empty” for each horizon |
| Fill empty horizons | Choose a practice for each empty horizon, either from the [Leisure Practices Catalog](../02-domain-entities/catalogs/PD.CAT.002-leisure-practices.md) or from your own activities. Leave no horizon empty (PD.FORM.066 §2). Plan practices for the month and year horizons well in advance. | The minute, hour, day, and week horizons have regular practices. The month and year horizons each have a practice with a date or a “not scheduled” mark |
| Add practices to your routine | Set aside time in your daily and weekly routines for practices on the minute, hour, day, and week horizons. Put dates for practices on the month and year horizons in your annual plan. A **routine** records when practices take place on each horizon. A **practice** is a specific activity with a stated horizon. | The [Daily Routine](../04-work-products/PD.WP.014-daily-routine.md) shows when practices take place |
| Match leisure to your current state | Each day, use [State Management](PD.METHOD.022-state-management.md) to determine your level on the [Productive State Scale](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md). Then choose leisure based on that level (see below). | The daily leisure record lists a practice and its horizon or says “none” |
| Review actual use | At least once a quarter, check the date you last used each practice to see which horizons you actually use. Treat any unused horizon as empty and fill it again. | A dated review record lists the unused horizons |

### Weekly check-in

Once a week, record the current status of your leisure practices in the [My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md) table and add leisure activities to your WeekPlan. You can prepare a table for a season. See *Self-Development Methods*, section 6, “Second phase: Ability,” items 2 and 4: “Regularly (once a week) review how you apply the principles of the practice ... and how you carry out your leisure practices”; “You can choose practices based on the season.” Keep the quarterly review: it checks which horizons you do not use.

### Leisure by state level

PD.FORM.038 (§2) owns the scale. This table shows only the guidance related to leisure:

| Level | What the scale prescribes |
|---|---|
| 0 — Critical | See a doctor and accept help. Do not do any leisure practices. |
| 1 — Exhaustion | Do not work. Rest and sleep. If this state persists, see a doctor. |
| 2 — Slump | Stop all work, including important and routine tasks. Recover, for example by taking a walk, until you reach level 3. Then reassess your state. Do a simple, routine task only if it cannot wait. |
| 3–5 | Follow the scale's guidance for work. Follow your routine for leisure. |

Demanding or stimulating practices at lower levels can hinder recovery. Matching leisure to your state keeps an activity meant to help you recover from exhausting you further. The same principle applies to work tasks: see [PD.FORM.068](../02-domain-entities/formalizations/PD.FORM.068-state-dependent-task-allocation.md).

### The person and the AI environment

You carry out the method: you choose and do the practices and assess your state. The AI environment stores the practice table, reminds you about the quarterly review, and asks about empty horizons. It does not choose leisure for you.

## When to apply

- You notice fatigue only after it has built up.
- Rest does not help you recover because you spend your free time on passive “rest.”
- You take no extended breaks during the year, or you have leisure on some horizons but not on others.

## When not to apply

- You need to replace an immediate urge for an “easy” pleasure, not build a leisure system. Use [Style Change](PD.METHOD.069-style-change.md) for that trigger and choose a replacement from the “Challenging Pleasures” section of [My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md).
- Your state is at level 0: do not do a leisure practice; see a doctor and accept help. At level 1, do not select a practice: the scale prescribes only rest and sleep (see “Leisure by state level” above).
- You need to establish a regular sleep schedule. Use [Sleep Regime Keeping](PD.METHOD.080-sleep-regime-keeping.md).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Time Budget | Free time on different horizons | Yes |
| Financial budget | Money available for leisure practices | Yes |
| Physical capacity | What your health allows and limits | Yes |
| Sleep schedule and Daily Routine | The schedule into which you fit leisure | Yes |
| State level | From State Management (PD.METHOD.022) | Yes |
| Available roles and people | People and communities you can share leisure activities with | No |

## Result and how to check it

| Output | Description |
|---|---|
| [My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md) table | Practices across six horizons, each with the date you last did it and its status for the week |
| [Daily Routine](../04-work-products/PD.WP.014-daily-routine.md) | Times for practices on the minute, hour, and day horizons. The weekly routine lists practices on the week horizon |
| Quarterly review record | Review date and unused horizons |

**Result check:** Every horizon in the table has a practice, every practice has a date when you last did it, and the latest quarterly review is on record. Strong impressions and physical and mental recovery are claimed benefits. You can check them only by self-report, so they do not serve as completion criteria.

**First-use criterion (LMS.M.004).** On any ordinary day, record your leisure for the minute and hour horizons, or record that you had none.

## Related methods

| Method | Relationship |
|---|---|
| [PD.METHOD.022](PD.METHOD.022-state-management.md) State Management | Before: provides the state level you use to choose leisure |
| [PD.METHOD.069](PD.METHOD.069-style-change.md) Style Change | Instead: use it when you need to replace an immediate urge for an “easy” pleasure rather than build a leisure system. Choose a replacement from the “Challenging Pleasures” section of My Leisure Practices (PD.WP.013) |
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping | Complementary: sleep provides the foundation for recovery through leisure |
| [PD.METHOD.001](PD.METHOD.001-time-accounting.md) Time Accounting | Provides data on how much time you actually spend on leisure |
| [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing | See also: you can set your leisure time and financial budgets during strategizing |

## Key distinctions

- [D.020](../01-domain-contract/01B-distinctions.md#d020-leisure-vs-work) Leisure ≠ work: leisure focuses on the process; work focuses on the result. Confusing the two undermines both.
- Leisure practice ≠ Leisure Organization: the practice is the activity itself; Leisure Organization is how you maintain a system of practices across horizons.
- One horizon ≠ another: recovery on one horizon does not replace recovery on another (PD.FORM.066 §2).

## Forces

| Force | Tension |
|---|---|
| Leisure for its own sake ↔ leisure to recover for work | The definition distinguishes leisure by where its benefit comes from: the process. The purpose of the method includes recovery for work. Leisure is therefore expected to be worthwhile both in itself and for the work it supports. |
| Leisure on every horizon ↔ limited time, money, and physical capacity | The requirement to leave no horizon empty runs up against the limits listed under Inputs. At a minimum, cover horizons 1–3 and plan horizons 4–6 well in advance. |
| Matching leisure to your state ↔ keeping a routine | Choosing leisure based on your state that day pulls against keeping a stable routine. Without that routine, leisure becomes sporadic and its benefits do not build up. |

## Distortions

| Distortion | How it skews the practice |
|---|---|
| Visible achievements overshadow impressions | You focus on practices that yield a “trophy,” such as a trip you can check off or a skill you master. You undervalue practices whose benefit comes only from doing them. |
| A familiar practice replaces a state check | You choose the same activity regardless of your state. You skip the state check, and the activity does not match your level. |

## Common failures

- Passive “rest”: screens and feeds leave weak impressions and do little to help you recover mentally.
- No routine: leisure is sporadic and unreliable, so its benefits do not build up.
- Late detection of fatigue: fatigue signals come too late. Schedule leisure in advance instead of waiting for a signal.
- Ignoring Sleep and Daily Routine: without them, other practices do not work.
- A one-sided life: all work leads to burnout; all leisure leaves no achievements.
- Harmful habits such as smoking and alcohol use disrupt your rhythm and take up time and attention.
- Empty horizons: you have leisure on some horizons but not on others.

## Support from the principles

Catalog comparison: pattern MNT.2 (“choose and review a maintenance policy”) partly supports the method. Running several maintenance policies at once resembles organizing leisure into echelons, but applying the pattern to rest is an analogy and remains a hypothesis. The principles do not include a method specifically for leisure or recovery.

## Status

**Status:** `hypothesis`.

**Basis:** The author's experience and the Aisystant methodology. The scale draws on the [“Productive State Rating Scale from 0 to 5”](https://systemsworld.club/t/shkala-oczenki-produktivnogo-sostoyaniya-ot-0-do-5/31341). PD.FORM.038 owns the scale in the pack. The recovery claims, including the claim that sleep quality is an overall indicator, are the author's hypotheses. The description cites no studies. No tests establish whether the method transfers to other people, including a young person without prior experience.

**Review criterion:** Revisit the method if evidence shows that unstructured leisure provides the same recovery and life satisfaction.

Pack Navigation Map: [PD.MAP.001](../07-map/PD.MAP.001.md).

> 15 December 2026 — The pack author confirmed the text.

> 26 December 2026 — The method added a weekly leisure practice check-in based on *Self-Development Methods*. The addition initially awaited the pack author's confirmation.

> 26 December 2026 — The pack author confirmed the new text after an independent check.

> 26 December 2026 — The “Leisure by state level” table was aligned with the author's scale (PD.FORM.038 §2).

