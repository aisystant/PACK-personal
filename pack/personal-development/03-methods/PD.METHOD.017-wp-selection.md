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

> **The pack author retired this method on 16 December 2026. It has no result or steps of its own: [Strategizing (PD.METHOD.008)](PD.METHOD.008-strategizing.md) produces the WeekPlan with budgets, and Strategizing and [Planning (PD.METHOD.009)](PD.METHOD.009-planning.md) already cover the steps. Part 3 of the weekly Strategizing session covers decisions on individual items in progress (the stop list). Part 4 covers selecting priority projects and items for the week using the pack author's personal criteria. Strategizing covers checking category shares alongside the reverse check. Step 5 of Planning covers budgeting and fitting the plan to available hours. Part 6 of the weekly Strategizing session covers the weekly constraint. Linking work items to bets in the hypothesis log is part of how IWE works and does not carry over to the learner pack. The pack author also removed deadline-based priority labels and the 10% budget overrun allowance because they conflict with Planning.** The text below remains unchanged as a historical record.

---

## Definition

**Work Product Selection** is a method for choosing which work products (WPs) enter the week's plan. It operates between strategizing (determining what to pursue over the month or year) and planning (scheduling work). Given a candidate pool — monthly priorities plus carry-over from the previous week — the method produces an ordered list of WPs with budgets that fit the available time.

Selection is NOT:
- Strategizing (which determines WHICH projects matter, not which ones fit this week)
- Planning (which defines the work for selected WPs and assigns it to time slots)
- Execution

---

## Purpose

| Function | Description |
|----------|-------------|
| **Budget realism** | Requires an explicit check that the total budget for selected WPs fits the available hours |
| **Priority visibility** | Makes trade-offs explicit: which WPs displace which |
| **Carry-over handling** | Ensures unfinished work from the previous week is triaged, not silently dropped |
| **Constraint focus** | Identifies the weekly bottleneck that limits throughput |

---

## Forces

_(Optional) Competing pressures the method holds in balance._

| Force | Tension |
|-------|---------|
| Budget realism ↔ priority visibility | Fitting selected WPs to available hours (Purpose: Budget realism) competes with keeping every trade-off explicit (Priority visibility). Trimming the list to fit the budget can silently demote a WP whose priority was never made explicit. |
| Carry-over triage ↔ new WP admission | Every pending WP from the previous week needs a fresh review. These WPs compete for space with new WPs that enter the same pool through WP Gate during the week. |
| Named constraint (Action step 4) ↔ coverage across WPs | Naming one bottleneck focuses attention on a single constraint, while the candidate pool (Action step 1) creates pressure to cover every active R1-RN priority. |

---

## Inputs

| Input | Source | Required? |
|-------|--------|-----------|
| Monthly priority results (R1–RN) | Strategy.md § Monthly focus | Yes |
| Carry-over WPs | Previous WeekPlan (pending/in_progress) | Yes |
| Time budget for the week | Time Accounting (PD.METHOD.001) | Yes |
| Deadlines and dependencies | WP context files | Yes |
| Events of the week | Calendar (meetings, commitments) | Yes |

---

## Action

Follow these four steps in order during the Monday strategy session:

1. **Candidate pool.** Gather all WPs in one list: (a) WPs for active R1-RN phases, (b) carry-over, and (c) new WPs registered during the week through WP Gate.
2. **Priority marking.** Assign each WP a priority: 🔴 critical (blocker or deadline ≤2 days), 🟡 high (deadline within the week), 🟢 medium (planned), ⚪ low/ongoing. Base priorities on deadlines, dependencies, and the weekly constraint.

   _Clarification:_ A formal monthly priority label (the ★ list) does not account for operational dependencies or blockers. A labeled WP may be unable to move forward without a separate decision from the practitioner. This creates the appearance of focus without clearing the bottlenecks. If the pool looks too large, triage candidates using a table that compares several independent signals (monthly priority × today's focus × dependency × blocker × whether the practitioner needs to decide × proposed action). Do not cut candidates based on a single formal label.
3. **Budget fit.** Add up the estimated hours for all selected WPs. Compare the total with the available budget. If it exceeds the budget, demote or defer lower-priority WPs. If it is below budget, pull from the backlog. Give ongoing WPs the minimum maintenance budget (typically 0.5–3 hours).

   _Clarification:_ If you use a work-in-progress limit (WIP limit) instead of or alongside an hourly budget, derive it from measured throughput. For example, use twice the average number of WPs completed per week over the past few weeks. Do not use a standard range without checking it against actual throughput. A standard range does not distinguish between teams completing 1–2 WPs per week and those completing 10. For the former, even the low end may be too high.

   _Clarification:_ The total number of hours is not the only check. If the strategy sets rules for category shares (for example, "spend no more than 25% of the time developing the environment itself" or "spend at least N% on the month's main result"), calculate the draft plan's shares before approval. Check them against each rule and against recent decisions. A draft built by carrying over unfinished WPs, automatically or manually, reproduces the previous week's actual allocation, including any imbalance. Each WP can look justified on its own. The imbalance only becomes visible when you add up the hours by category. In one case, a weekly draft built from unfinished WPs allocated 57% of the hours to foundational work despite a 25% cap, and just 9% to the month's main result. After the check, the pack author set an explicit upper limit of 40% for foundational work and shifted hours to the main result. You can depart from a rule, but only through an explicit decision with a recorded limit, not by inheriting the previous allocation.
4. **Weekly constraint.** Name the one constraint whose removal would improve throughput the most. List it as a separate item in the plan header.

---

## Outputs (Work Products)

| Output | Link | Description |
|--------|------|-------------|
| Priority Projects List | [PD.WP.007](../04-work-products/PD.WP.007-priority-projects-list.md) | An ordered list of WPs for the week with budgets. In IWE, it feeds into the WeekPlan. |

## Linking WPs to bets

A WP does not have to be an experiment, but it needs an explicit rationale before work begins:
`tests H-NNN`, `enables H-NNN`, `responds H-NNN`, `researches`, or
`operational`. The first three allow exactly one primary hypothesis. Otherwise,
you cannot tell which result belongs to which bet. A WP marked `researches`
produces a draft hypothesis. A WP marked `operational` maintains a standard,
resolves an incident, or fulfills a commitment. It does not count as a hypothesis test.

During weekly selection, the strategist checks that WPs testing the month's main
hypotheses link to the monthly result and the constraint, and that supporting WPs
use only the capacity they need. The WeekPlan shows this link alongside the WP's
source. Week Close records it as a fact for the next review.

---

## Roles Involved

| Role | Responsibility in This Method |
|------|------------------------------|
| [Learner](../02-domain-entities/02A-roles.md#learner) | Selects WPs during the strategy session |

---

## Related Methods

| Method | Relationship |
|--------|--------------|
| [PD.METHOD.008 Strategizing](./PD.METHOD.008-strategizing.md) | Precedes selection and produces the R1-RN monthly priorities that feed it |
| [PD.METHOD.009 Planning](./PD.METHOD.009-planning.md) | Follows selection: defines the work for selected WPs and schedules it |
| [PD.METHOD.001 Time Accounting](./PD.METHOD.001-time-accounting.md) | Provides the data for a realistic weekly budget |

---

## Key Distinctions

| Distinction | Why It Matters |
|-------------|---------------|
| PD.D.042 Important / Current | Selection protects important WPs from being crowded out by day-to-day demands |
| PD.D.043 Planned / Urgent | When urgent WPs arrive midweek, revisit the selection within the existing budget rather than simply adding them |
| PD.D.044 Permanent / Temporary | Permanent (ongoing) WPs get the minimum budget. Temporary WPs get the full estimate. |

---

## Bias-Annotation

_(Optional) Where a practitioner's attention systematically drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Priority marks (Action step 2) read as fixed facts | Once a WP has a 🔴/🟡/🟢/⚪ mark, the practitioner tends to treat the label as settled instead of checking whether it still applies |
| Carry-over triage overweights "keep" | The practitioner tends to add pending WPs back by default (Constraints: "Carry-over triage"). Closing or demoting requires an explicit justification, but keeping does not. The four-way decision shrinks to two options. |

---

## Failure Modes

| Failure Mode | Description |
|-------------|-------------|
| Budget overflow without trade-off | The practitioner selects all candidates even though their total exceeds available hours. Nothing is explicitly demoted, and some work remains unfinished at the end of the week. |
| Silent carry-over | The practitioner carries over unfinished WPs without rechecking their priorities or deadlines |
| Inherited allocation drift | A draft built from carry-over passes individual WP triage and fits the total budget, but reproduces the previous week's category shares. This violates strategy rules (e.g., infrastructure ≤ 25%) without an explicit decision. To detect this, calculate the draft's category shares and compare them with each strategy rule before approval. |
| Missing constraint | The practitioner does not name a bottleneck, so the week has no clear focus and throughput stays flat |
| PD.FAIL.017 | The practitioner blames planning for a selection failure: they chose the wrong WPs |
| PD.FAIL.018 | Urgent work displaces important work because priority marks are missing |

---

## Constraints and Applicability

| Constraint | Description |
|-----------|-------------|
| **Weekly horizon** | The learner selects WPs once a week during the strategy session |
| **Explicit budget fit** | The sum of the estimates for selected WPs must not exceed the available budget by more than 10% |
| **Named constraint** | Name one bottleneck each week |
| **Carry-over triage** | For every pending WP from the previous week, decide whether to keep, demote, defer, or close it |

### When Applicable
- At the start of each week (Monday strategy session)
- After a significant external change (a deadline shift, a new blocker, or a reversal of priorities), revisit the selection midweek

### When Not Applicable
- Weeks with only one WP (rare; skip directly to planning)
- Emergency mode (all work is urgent and there is no capacity for planned WPs)

---

## SoTA Status

**Status**: `current`

**Basis**: Weekly WP selection as a distinct stage between strategizing and planning draws on systems engineering (iteration backlog selection), Scrum (sprint planning), Shape Up (betting table), and Theory of Constraints (bottleneck focus).

**Revision criterion**: Revise the status if (a) AI-driven selection achieves better throughput in multiweek benchmarks or (b) continuous flow replaces weekly iterations.

---

## References to Related Items

- Work product: [PD.WP.007 Priority Projects List](../04-work-products/PD.WP.007-priority-projects-list.md)
- Method: [PD.METHOD.008 Strategizing](./PD.METHOD.008-strategizing.md)
- Method: [PD.METHOD.009 Planning](./PD.METHOD.009-planning.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired the method.

