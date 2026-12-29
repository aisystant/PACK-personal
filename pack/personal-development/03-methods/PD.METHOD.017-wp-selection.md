---
created: 2026-04-20
id: PD.METHOD.017
last_updated: 2026-12-16
name: Work Product Selection
related:
  fails_with:
  - PD.FAIL.017
  - PD.FAIL.018
  follows:
  - PD.METHOD.008
  produces:
  - PD.WP.007
  requires_role:
  - PD.ROLE.001
  uses:
  - PD.D.042
  - PD.D.043
  - PD.D.044
sota: current
status: deprecated
summary: 'Method for selecting work products for the WeekPlan: turn monthly priorities
  and carry-over into an ordered list with budgets'
tags:
- planning
- wp-selection
- weekly
- triage
---

# [PD.METHOD.017] Work Product Selection

> **The author retired this method on 16 December 2026. It has no result or steps of its own. [Strategizing (PD.METHOD.008)](PD.METHOD.008-strategizing.md) produces the WeekPlan with budgets, and the steps already appear there and in [Planning (PD.METHOD.009)](PD.METHOD.009-planning.md). Part 3 of the weekly strategizing session covers what to do with each item already in progress (the stop list). Part 4 covers selecting priority projects and weekly work items using the author's personal criteria. The check of time shares by category appears next to the reverse check in Strategizing. Step 5 of Planning covers budgeting and fitting work to available hours. Part 6 of the weekly strategizing session covers the weekly constraint. Linking work items to bets in the hypothesis log is part of the IWE setup and does not carry over to the learner pack. Deadline-based priority marks and the allowance to exceed the budget by up to 10% were removed because they conflict with Planning.** The text below is retained as a historical record.

---

## Definition

**Work Product Selection** is a method for choosing which work products (WPs) enter the WeekPlan. It operates between strategizing (determining what to pursue over the month or year) and planning (arranging work in physical time). Given a candidate pool — monthly priorities plus carry-over from the previous week — the method produces an ordered list of WPs with budgets that fit the available time.

Selection is NOT:
- Strategizing (that determines WHICH projects matter, not which ones fit this week)
- Planning (that formulates work for chosen WPs and places it in time slots)
- Execution

---

## Purpose

| Function | Description |
|----------|-------------|
| **Budget realism** | Requires the total budget for selected WPs to fit the available hours |
| **Priority visibility** | Makes trade-offs explicit: which WPs displace which |
| **Carry-over handling** | Ensures you triage unfinished work from the previous week rather than silently drop it |
| **Constraint focus** | Identifies the weekly bottleneck that limits throughput |

---

## Forces

_Optional. Competing pressures the method holds in balance._

| Force | Tension |
|-------|---------|
| Budget realism ↔ priority visibility | Fitting selected WPs to available hours (Purpose: Budget realism) competes with keeping every trade-off explicit (Priority visibility) — trimming the list to fit the budget can silently demote a WP whose priority was never made explicit |
| Carry-over triage ↔ new WP admission | Every pending WP from the previous week needs a fresh decision (Constraints: "Carry-over triage"). These WPs compete with new WPs that enter the same pool via WP Gate during the week |
| Named constraint (Action step 4) ↔ coverage across WPs | Naming one bottleneck focuses attention on a single constraint, while the candidate pool (Action step 1) pulls toward representing every active R1-RN priority |

---

## Inputs

| Input | Source | Required? |
|-------|--------|-----------|
| Monthly priority results (R1–RN) | Strategy.md § Monthly Focus | Yes |
| Carry-over WPs | Previous WeekPlan (pending/in_progress) | Yes |
| Time Budget for the week | Time Accounting (PD.METHOD.001) | Yes |
| Deadlines and dependencies | WP context files | Yes |
| Events of the week | Calendar (meetings, commitments) | Yes |

---

## Action

Follow these four steps in order during the strategy session on Monday:

1. **Candidate pool.** Gather all WPs in one list: (a) R1-RN active phases, (b) carry-over, (c) new WPs registered during the week via WP Gate.
2. **Priority marking.** Assign each WP a priority: 🔴 critical (blocker or deadline ≤2 days), 🟡 high (deadline within the week), 🟢 medium (planned), ⚪ low/ongoing. Base priorities on deadlines, dependencies, and the weekly constraint.

   _Clarification:_ A formal monthly priority mark (the ★ list) does not account for operational dependencies or blockers on its own. A marked WP may not move forward without a separate decision by the practitioner. That creates the illusion of focus while leaving the same bottlenecks in place. If the candidate pool looks too large, triage candidates using a table that combines several independent signals (monthly priority × today's focus × dependency × blocker × whether the practitioner needs to decide × proposed action). Do not cut the list based on a single formal mark.
3. **Budget fit.** Add up the estimated hours for all selected WPs. Compare the total with the available budget. If it exceeds the budget, demote or defer lower-priority WPs. If it falls short, pull from the Backlog. Give ongoing WPs the minimum maintenance budget (typically 0.5–3 hours).

   _Clarification:_ If you use a limit on concurrent WPs (a WIP limit) instead of or alongside an hourly budget, derive it from measured throughput. For example, use twice the average number of WPs completed per week over the past few weeks. Do not adopt a standard range without checking it against actual throughput. A generic range gives no reason to treat a pace of 1–2 WPs per week differently from a pace of 10. At the lower pace, even the bottom of that range may be too high.

   _Clarification:_ The total hours are not the only check. If the Strategy (Document) sets rules for how to divide time (for example, "at most 25% of time goes to developing the environment itself" or "at least N% goes to the month's main result"), calculate each category's share in the draft before approval. Compare those shares with each rule and with recent decisions. A draft that carries over unfinished WPs, whether automatically or manually, can reproduce the previous week's allocation and its imbalances. Each WP may look justified on its own. The imbalance only shows up in the category totals. In one case, a draft built from unfinished WPs allocated 57% of hours to foundational work against a 25% rule and only 9% to the month's main result. After the check, the team deliberately capped foundational work at 40% and shifted the freed hours to the main result. You can depart from a rule, but make the decision explicit and record the new limit. Do not inherit the allocation by default.
4. **Weekly constraint.** Name the one constraint whose removal would increase throughput the most. List it separately in the plan header.

---

## Outputs (Work Products)

| Output | Link | Description |
|--------|------|-------------|
| Priority Projects List | [PD.WP.007](../04-work-products/PD.WP.007-priority-projects-list.md) | Ordered WPs for the week with budgets. In IWE, this list feeds the WeekPlan document. |

## Linking work products to bets

A WP does not have to be an experiment, but it needs an explicit basis before work begins:
`tests H-NNN`, `enables H-NNN`, `responds H-NNN`, `researches`, or
`operational`. For the first three, specify exactly one primary hypothesis.
Otherwise, you cannot tell which result relates to which bet. A `researches` WP
produces a draft hypothesis. An `operational` WP keeps operations within normal
limits, resolves an incident, or fulfills a commitment. It does not count as
a hypothesis test.

During weekly selection, the strategist checks that WPs testing the month's
main hypotheses link to the monthly result and its constraint, and that
supporting WPs use only the capacity they need. Record this link in the WeekPlan
alongside the source of the WP. Bring it back at Week Close as a fact for the
next review.

---

## Roles Involved

| Role | Responsibility in This Method |
|------|------------------------------|
| [Learner](../02-domain-entities/02A-roles.md#learner) | Performs selection during the strategy session |

---

## Related Methods

| Method | Relationship |
|--------|--------------|
| [PD.METHOD.008 Strategizing](./PD.METHOD.008-strategizing.md) | Precedes — strategizing produces R1-RN monthly priorities that feed selection |
| [PD.METHOD.009 Planning](./PD.METHOD.009-planning.md) | Follows — once you select the WPs, planning defines the work and schedules it |
| [PD.METHOD.001 Time Accounting](./PD.METHOD.001-time-accounting.md) | Provides the data for a realistic weekly budget |

---

## Key Distinctions

| Distinction | Why It Matters |
|-------------|---------------|
| PD.D.042 Important / Current | Selection protects important WPs from displacement by current noise |
| PD.D.043 Planned / Urgent | Reassess urgent WPs that come in midweek against the existing budget rather than simply adding them |
| PD.D.044 Permanent / Temporary | Permanent (ongoing) WPs get a minimum budget; temporary WPs get their full estimate |

---

## Bias-Annotation

_Optional. Where a practitioner's attention systematically drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Priority marks (Action step 2) read as fixed facts | Once a WP has a 🔴/🟡/🟢/⚪ mark, the practitioner starts treating it as settled instead of checking whether it still holds |
| Carry-over triage overweights "keep" | The practitioner tends to add pending WPs back by default (Constraints: "Carry-over triage"). Closing or demoting a WP requires an explicit justification, but keeping it does not. The four-way decision narrows to two options. |

---

## Failure Modes

| Failure Mode | Description |
|-------------|-------------|
| Budget overflow without trade-off | The practitioner selects every candidate and exceeds the available hours without explicitly demoting any WP. The week ends with work unfinished. |
| Silent carry-over | The practitioner carries over unfinished WPs without checking their priorities or deadlines again. |
| Inherited allocation drift | A draft built from carry-over passes the checks on individual WPs and fits the total budget, yet reproduces last week's category shares. It breaks allocation rules (e.g., infrastructure ≤ 25%) without anyone deciding to do so. To detect this, calculate the draft's category shares and compare them with each strategy rule before approval. |
| Missing constraint | The practitioner names no bottleneck. The week proceeds without a clear focus, and throughput stays flat. |
| PD.FAIL.017 Blaming Everything on Planning | The practitioner blames planning for a failure that starts with selecting the wrong WPs. |
| PD.FAIL.018 Too Much Urgent Displacing Important | Urgent work displaces important work because priority marks are missing. |

---

## Constraints and Applicability

| Constraint | Description |
|-----------|-------------|
| **Weekly horizon** | Selection happens once per week during the strategy session |
| **Explicit budget fit** | The total estimated hours for selected WPs must not exceed the available budget by more than 10% |
| **Named constraint** | Name one bottleneck each week |
| **Carry-over triage** | Decide what to do with each pending WP from the previous week: keep / demote / defer / close |

### When Applicable
- At the start of each week (strategy session, Monday)
- Midweek, if a significant external change warrants selecting again (a deadline shifts, a new blocker appears, or priorities reverse)

### When Not Applicable
- Single-WP weeks (rare; skip directly to planning)
- Emergency mode (all work is urgent, with no capacity for planned WPs)

---

## SoTA Status

**Status**: `current`

**Basis**: Weekly WP selection as a distinct stage between strategizing and planning draws from systems engineering (iteration backlog selection), Scrum (sprint planning), Shape Up (betting table), and Theory of Constraints (bottleneck focus).

**Revision criterion**: The status changes if (a) AI-driven selection performs better on multi-week throughput benchmarks, or (b) continuous flow replaces the weekly horizon and its discrete iterations.

---

## References to Related Items

- Work Product: [PD.WP.007 Priority Projects List](../04-work-products/PD.WP.007-priority-projects-list.md)
- Method: [PD.METHOD.008 Strategizing](./PD.METHOD.008-strategizing.md)
- Method: [PD.METHOD.009 Planning](./PD.METHOD.009-planning.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the method.

