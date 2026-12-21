---
catalog_code: LMS.M.004
created: 2026-02-11
id: PD.METHOD.006
last_updated: 2026-12-15
name: Leisure Organization
name_en: Leisure Organization (echeloned leisure)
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
sota: hypothesis
status: active
summary: Organize leisure across six time horizons—minutes, hours, days, weeks, months,
  and years—so that each supports recovery. List your practices by horizon, fill the
  gaps, add practices to your routine, choose leisure each day to match your state
  level, and review actual use at least once a quarter.
tags: []
---

# PD.METHOD.006 — Leisure Organization

> Code in the Catalog of Lifestyle and Work Methods for the AI Era: **LMS.M.004** “Leisure Organization” (included as the primary card). The catalog maintains its own view of the method (cadence, requirement, and dependency graph). This card does not duplicate it.

## Definition

Leisure Organization is a method for choosing, scheduling, and reviewing leisure practices so that each time horizon has leisure, from minutes to months and years. The method uses the horizons that the pack author calls time intervals in the [Echeloned Leisure Framework](../02-domain-entities/formalizations/PD.FORM.066-echeloned-leisure-framework.md) (PD.FORM.066): minutes, hours, days, weeks, months, and years. Quarters sometimes form a separate horizon.

**Leisure** is an activity whose main benefit comes from the process itself rather than the outcome ([D.020](../01-domain-contract/01B-distinctions.md#d020-leisure-vs-work)). The method calls this benefit **impressions**. An **echelon** is a time horizon with its own duration and type of recovery. Organizing leisure into echelons means that leisure on one horizon does not replace leisure on another (PD.FORM.066 §2).

Leisure Organization is NOT:
- the leisure practice itself (the method schedules activities such as swimming, reading fiction, or taking a trip);
- passive “rest” in front of a screen (the pack author observes that scrolling through feeds and watching series leave weak impressions and do little to help recovery);
- unplanned “doing nothing” (this is the absence of a method, not a method);
- work disguised as leisure (if the outcome matters more than the process, it is work).

## Purpose

Without leisure across multiple horizons, recovery depends on one kind of rest. You may only notice a gap once fatigue has built up. The method keeps leisure on every horizon and checks once a quarter whether you actually use each horizon, not just whether you have a plan for it.

Expected benefits (the pack author's hypothesis, not measured in practice): enough recovery to sustain productive work (an earlier version gives a figure of 6–9 hours a day), prevention of burnout, and a richer life through stronger impressions and more roles.

## Method Components

| Component | What you do | Completion criterion |
|---|---|---|
| List leisure by horizon | Record the leisure practices you actually use on each of the six horizons in PD.FORM.066. | A practice table ([My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md), PD.WP.013) lists a practice or marks the horizon “empty” for each horizon. |
| Fill empty horizons | For each empty horizon, choose a practice from the [Leisure Practices Catalog](../02-domain-entities/catalogs/PD.CAT.002-leisure-practices.md) (PD.CAT.002) or choose one of your own. No horizon should stay empty (PD.FORM.066 §2). Plan practices on the month and year horizons in advance. | The minute, hour, day, and week horizons have regular practices. The month and year horizons each have a practice with a date or a “not scheduled” note. |
| Add practices to your routine | Set aside time in your daily and weekly routines for practices on the minute, hour, day, and week horizons. Set dates in your annual plan for practices on the month and year horizons. A **routine** records when practices take place on each horizon. A **practice** is a specific activity with a stated horizon. | The [Daily Routine](../04-work-products/PD.WP.014-daily-routine.md) (PD.WP.014) shows when practices take place. |
| Match leisure to your state level | Each day, use State Management ([PD.METHOD.022](PD.METHOD.022-state-management.md)) to determine your level on the [Productive State Scale](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md) (PD.FORM.038). Choose leisure that matches that level (see below). | A daily leisure entry lists the practice and horizon, or records “none.” |
| Review actual use | At least once a quarter, check the date you last used each practice to see which horizons you actually use. Treat unused horizons as empty and choose practices for them again. | A review entry includes the date and lists the horizons you did not use. |

### Leisure by State Level

PD.FORM.038 defines the scale (§2) and its daily protocol (§4.1). The table below covers only leisure:

| Level | What the scale prescribes |
|---|---|
| 0 — Critical | Get sleep and attend to basic self-care only. Seek appropriate professional help if the condition is acute or persists. Do not use a leisure practice. |
| 1 — Crash | Rest passively and disconnect from tasks. |
| 2 — Slump | Choose active leisure only: take a walk, do some light movement, or get a change of scenery. Do not schedule work tasks. |
| 3–5 | Follow the scale's daily protocol for work tasks and your routine for leisure. |

Demanding or stimulating practices can make recovery harder at low levels. Match leisure to your level so that “recovery” does not exhaust you further. The same principle applies to work tasks ([PD.FORM.068](../02-domain-entities/formalizations/PD.FORM.068-state-dependent-task-allocation.md)).

### The Person and the AI Environment

You carry out the method: you choose and do the practices and assess your state. The AI environment stores the practice table, reminds you about the quarterly review, and asks about empty horizons. It does not choose leisure for you.

## When to Apply

- You notice fatigue only after it builds up.
- Your rest does not help you recover: you spend your free time on passive “rest.”
- You take no extended breaks during the year, or you have leisure on some horizons but not on others.

## When Not to Apply

- You want to replace an immediate urge for an “easy” pleasure, not build a leisure system. Use [Style Change](PD.METHOD.069-style-change.md) (PD.METHOD.069) for that trigger and choose a replacement from the “Hard Pleasures” section of [My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md) (PD.WP.013). <!-- The pilot removed PD.METHOD.083 as a separate method on 11 December 2026. -->
- Your state is at level 0: skip leisure practices and focus on sleep, basic self-care, and professional help if needed. At level 1, do not select a practice: the scale prescribes passive rest only (PD.FORM.038; see “Leisure by State Level”).
- You need to establish a sleep routine. Use [Sleep Regime Keeping](PD.METHOD.080-sleep-regime-keeping.md) (PD.METHOD.080).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Time budget | Free time across the different horizons | Yes |
| Money budget | Funds for leisure practices | Yes |
| Physical capacity | What your health allows and limits | Yes |
| Sleep regime and Daily Routine | The foundation for scheduling leisure | Yes |
| State level | From State Management (PD.METHOD.022) | Yes |
| Available roles and people | People and communities to share leisure with | No |

## Result and How to Check It

| Output | Description |
|---|---|
| Practice table ([My Leisure Practices](../04-work-products/PD.WP.013-my-leisure-practices.md), PD.WP.013) | Practices across six horizons, each with the date you last did it |
| [Daily Routine](../04-work-products/PD.WP.014-daily-routine.md) (PD.WP.014) | Times for practices on the minute, hour, and day horizons; practices on the week horizon go in the weekly routine |
| Quarterly review entry | Date and list of unused horizons |

**Result check:** The table lists a practice for every horizon and the date you last did each practice. It also includes a record of the latest quarterly review. The method claims stronger impressions and physical and mental recovery as benefits. These rely on self-report alone, so they do not count as evidence of completion.

**First-use criterion (LMS.M.004).** On any ordinary day, record your leisure on the minute and hour horizons, or record that there was none.

## Related Methods

| Method | Relation |
|---|---|
| [PD.METHOD.022](PD.METHOD.022-state-management.md) State Management | Before: provides the state level you use to choose leisure. |
| [PD.METHOD.069](PD.METHOD.069-style-change.md) Style Change | Instead: use it when you want to replace an immediate urge for an “easy” pleasure, not build a leisure system. Choose a replacement from the “Hard Pleasures” section of My Leisure Practices (PD.WP.013). |
| [PD.METHOD.080](PD.METHOD.080-sleep-regime-keeping.md) Sleep Regime Keeping | Alongside: sleep provides the foundation for recovery through leisure. |
| [PD.METHOD.001](PD.METHOD.001-time-accounting.md) Time Accounting | Provides data on how much time you actually spend on leisure. |
| [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing | See also: you can set time and money budgets for leisure during Strategizing. |

## Key Distinctions

- [D.020](../01-domain-contract/01B-distinctions.md#d020-leisure-vs-work) Leisure ≠ work: leisure focuses on the process; work focuses on the outcome. Mixing the two undermines both.
- Leisure practice ≠ Leisure Organization: the practice is the activity itself; Leisure Organization maintains a system of practices across horizons.
- One horizon ≠ another: recovery on one horizon does not replace recovery on another (PD.FORM.066 §2).

## Strengths

| Strength | Tension |
|---|---|
| Leisure for its own sake ↔ leisure to recover for work | The definition locates the benefit in the activity itself, while the purpose emphasizes recovery for work. The method expects leisure to be valuable in itself and useful for work. |
| Leisure on every horizon ↔ limited time, money, and physical capacity | The requirement to leave no horizon empty competes with the input constraints. Horizons 1–3 are the minimum; plan horizons 4–6 in advance. |
| Matching leisure to your state ↔ keeping a routine | Choosing leisure to match the day's state can conflict with a fixed routine. Without a routine, leisure is unplanned and its benefits do not build up. |

## Distortions

| Distortion | How it shows up |
|---|---|
| Visible achievements overshadow impressions | Attention shifts to practices that offer a “trophy,” such as a trip you can check off or a skill you master. Practices that benefit you only while you do them receive less attention. |
| A familiar practice replaces the state check | You choose the same familiar activity regardless of your level. You skip the state check and choose leisure that does not fit your level. |

## Typical Failures

- Passive “rest”: screens and feeds leave weak impressions and do little for mental recovery.
- No routine: leisure is unplanned and unreliable, and its benefits do not build up.
- Late detection of fatigue: the signal comes too late. Schedule leisure in advance rather than waiting for that signal.
- Neglect of sleep and routine: without them, the other practices do not work.
- A one-sided life: all work leads to burnout; all leisure leaves no room for achievement.
- Harmful habits such as smoking and drinking alcohol disrupt your rhythm and take up time and attention.
- Empty horizons: you have leisure on some horizons but not on others.

## Basis in the Intelligence Development Ecosystem Principles

The catalog review identifies partial support from pattern MNT.2 (“choose and review a maintenance policy”). Running several maintenance policies at once resembles organizing leisure into echelons, but applying the pattern to leisure is an analogy, not an established result. The principles do not specify a method for leisure or recovery.

## Status

**Status:** `hypothesis`.

**Basis:** The pack author's experience and Aisystant methodology. The state scale comes from the [0–5 Productive State Assessment Scale](https://systemsworld.club/t/shkala-oczenki-produktivnogo-sostoyaniya-ot-0-do-5/31341). In the pack, PD.FORM.038 defines the scale. The claims about recovery, including sleep quality as an overall indicator, are the pack author's hypotheses. This description cites no research and does not establish whether the method works for others, including young people with no prior experience.

**Review criterion:** Evidence shows that unstructured, spontaneous leisure provides the same recovery and life satisfaction.

[Pack Navigation Map](../07-map/PD.MAP.001.md) (PD.MAP.001).

> The pack author confirmed the text on 15 December 2026.

