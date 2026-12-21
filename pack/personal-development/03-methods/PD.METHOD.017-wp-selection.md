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
summary: 'A method for selecting Work Products for the weekly plan: turn Monthly priorities
  and carry-over into an ordered list with time budgets'
tags:
- planning
- wp-selection
- weekly
- triage
---

# [PD.METHOD.017] Work Product Selection

> **The pack author retired this method on 16 December 2026. It has no separate result or steps. [Strategizing (PD.METHOD.008)](PD.METHOD.008-strategizing.md) produces the weekly plan with time budgets, and the steps already appear there and in [Planning (PD.METHOD.009)](PD.METHOD.009-planning.md). Part 3 of the weekly Strategizing session covers what to do with each item already in progress (the stop list). Part 4 covers selecting priority projects and work for the week using the pack author's personal criteria. The check on time allocations by category appears alongside the reverse check in Strategizing. Step 5 of Planning covers budgeting and fitting the work to the available hours. Part 6 of the weekly Strategizing session covers the weekly constraint. Linking work items to bets in the hypothesis log is part of IWE and does not carry over to the Learner pack. The pack author dropped deadline-based priority labels and the 10% budget overrun allowance because they conflict with Planning.** The text below remains as a historical record.

---

## Definition

**Work Product Selection** is a method for choosing which Work Products (WPs) enter the weekly plan. It operates between Strategizing (deciding what to pursue over the month or year) and Planning (scheduling work). It takes Monthly priorities and carry-over from the previous week and produces an ordered list of WPs with time budgets that fit the available hours.

Selection is NOT:
- Strategizing (which determines which projects matter, not which ones fit this week)
- Planning (which defines the work for selected WPs and schedules it)
- Execution

---

## Purpose

| Function | Description |
|----------|-------------|
| **Budget realism** | Requires an explicit check that the selected WPs fit the available hours |
| **Priority visibility** | Makes trade-offs explicit: which WPs displace others |
| **Carry-over handling** | Ensures that unfinished work from the previous week goes through triage rather than being silently dropped |
| **Focus on the constraint** | Identifies the weekly bottleneck that limits throughput |

---

## Forces

_(Optional) Competing pressures the method holds in balance._

| Force | Tension |
|-------|---------|
| Budget realism ↔ priority visibility | Fitting selected WPs to available hours (Purpose: Budget realism) competes with keeping every trade-off explicit (Priority visibility). Cutting work to fit the budget can silently demote a WP whose priority no one has stated. |
| Carry-over triage ↔ new WP admission | Every pending WP from the previous week needs revalidation (Constraints: "Carry-over triage"). These WPs compete with new WPs that enter the same pool through WP Gate during the week. |
| Named constraint (Action step 4) ↔ coverage across WPs | Naming one bottleneck focuses attention on a single constraint, while the candidate pool (Action step 1) creates pressure to represent every active R1–RN priority. |

---

## Inputs

| Input | Source | Required? |
|-------|--------|-----------|
| Monthly priority results (R1–RN) | Strategy.md § Monthly Focus | Yes |
| Carry-over WPs | Previous WeekPlan (pending/in_progress) | Yes |
| Time budget for the week | Time Accounting (PD.METHOD.001) | Yes |
| Deadlines and dependencies | WP context files | Yes |
| Events of the week | Calendar (meetings, commitments) | Yes |

---

## Action

Follow these four steps in order during the Strategy Session on Monday:

1. **Candidate pool.** Gather all WPs in one list: (a) active R1–RN phases, (b) carry-over, and (c) new WPs registered during the week through WP Gate.
2. **Priority marking.** Assign each WP a priority: 🔴 critical (blocker or deadline ≤2 days), 🟡 high (deadline within the week), 🟢 medium (planned), ⚪ low/ongoing. Set priorities based on deadlines, dependencies, and the weekly constraint.

   _Clarification:_ A formal Monthly priority label (the ★ list) does not account for operational dependencies or blockers on its own. A WP with the label may be unable to progress without a separate decision from the pilot. This creates the appearance of focus without clearing any bottlenecks. If the candidate pool looks too large, triage candidates in a table that cross-checks independent signals (Monthly priority × today's focus × dependency × blocker × whether the pilot needs to decide × proposed action). Do not cut candidates based on a single formal label.
3. **Budget fit.** Add up the estimated hours for all selected WPs. Compare the total with the available budget. If it exceeds the budget, demote or defer lower-priority WPs. If it falls below the budget, pull from the Backlog. Give ongoing WPs the minimum maintenance budget (typically 0.5–3 hours).

   _Clarification:_ If you use a work-in-progress (WIP) limit instead of or alongside an hourly budget, derive it from measured throughput. For example, use twice the average number of WPs completed per week over the past few weeks. Do not use a generic range without checking it against actual throughput. A generic range makes no distinction between completing 1–2 WPs per week and completing 10. In the first case, even the lower end may be too high.

   _Clarification:_ Total hours are not the only check. If the strategy sets rules for time allocation (for example, "no more than 25% of time goes to developing the Environment itself" or "at least N% goes to the main result for the month"), calculate each category's share in the draft before approval. Check those shares against each rule and the decisions from recent Sessions. A draft that carries over unfinished WPs, automatically or manually, reproduces the previous week's allocation, including any imbalance. Each WP may look justified on its own. The imbalance only shows up in the category totals. For example, one draft built from carry-over allocated 57% of its hours to foundational work despite a 25% cap, and just 9% to the main result for the month. After the check, the plan set a deliberate upper limit of 40% for foundational work and redirected hours to the main result. Deviate from a rule only through an explicit decision with a recorded limit. Do not carry forward an inherited allocation by default.
4. **Weekly constraint.** Name the single constraint whose resolution would increase throughput the most. List it separately in the plan header.

---

## Outputs (Work Products)

| Output | Link | Description |
|--------|------|-------------|
| Priority Projects List | [PD.WP.007](../04-work-products/PD.WP.007-priority-projects-list.md) | Ordered WPs for the week with time budgets. In IWE, this list feeds into the WeekPlan document. |

## Linking WPs to bets

A WP does not have to be an experiment, but it needs an explicit basis before work begins:
`tests H-NNN`, `enables H-NNN`, `responds H-NNN`, `researches`, or
`operational`. For each of the first three, specify exactly one primary
hypothesis. Otherwise, you cannot tell which result belongs to which bet.
`researches` produces a draft hypothesis. `operational` maintains an operating
standard, resolves an Incident, or fulfills a commitment without claiming to test
a hypothesis.

During weekly selection, the Strategist checks that WPs testing the month's main
hypotheses link to the monthly result and the constraint, and that supporting WPs
take up only as much capacity as they need. WeekPlan records this link alongside
the WP's source. Week Close carries the link forward as a fact for the next check.

---

## Roles Involved

| Role | Responsibility in This Method |
|------|------------------------------|
| [Learner](../02-domain-entities/02A-roles.md#learner) | Performs selection during the Strategy Session |

---

## Related Methods

| Method | Relationship |
|--------|--------------|
| [PD.METHOD.008 Strategizing](./PD.METHOD.008-strategizing.md) | Precedes selection — produces the R1–RN Monthly priorities that feed into selection |
| [PD.METHOD.009 Planning](./PD.METHOD.009-planning.md) | Follows selection — defines the work for selected WPs and schedules it |
| [PD.METHOD.001 Time Accounting](./PD.METHOD.001-time-accounting.md) | Provides the data for a realistic weekly budget |

---

## Key Distinctions

| Distinction | Why It Matters |
|-------------|---------------|
| PD.D.042 Important / Current | Selection protects important WPs from distractions that demand attention now. |
| PD.D.043 Planned / Urgent | When urgent WPs arrive midweek, revisit the selection against the existing budget rather than simply adding them. |
| PD.D.044 Permanent / Temporary | Permanent (ongoing) WPs get a minimum budget. Temporary WPs get their full estimate. |

---

## Bias-Annotation

_(Optional) Where a practitioner's attention systematically drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Priority marks (Action step 2) read as fixed facts | Once a WP has a 🔴/🟡/🟢/⚪ mark, practitioners tend to take it as settled instead of checking whether it still applies. |
| Carry-over triage overweights "keep" | Practitioners tend to put pending WPs back on the list by default (Constraints: "Carry-over triage"). Keeping a WP does not require the explicit justification that closing or demoting it does, so four options narrow to two in practice. |

---

## Failure Modes

| Failure Mode | Description |
|-------------|-------------|
| Budget overflow without trade-off | Selecting every candidate exceeds the available hours. Without an explicit decision to demote any WPs, work remains unfinished at the end of the week. |
| Silent carry-over | Unfinished WPs from the previous week carry over without a fresh check of their priorities or deadlines. |
| Inherited allocation drift | A draft built from carry-over passes both individual WP triage and the total budget check but reproduces the previous week's allocation by category. It breaks allocation rules (e.g. Infrastructure ≤ 25%) without anyone deciding to do so. To detect this, calculate the draft's shares by category and compare them with each strategy rule before approval. |
| Missing constraint | Without a named bottleneck, the week lacks focus and throughput stays flat. |
| PD.FAIL.017 Blaming Everything on Planning | The problem starts with selecting the wrong WPs, but Planning takes the blame. |
| PD.FAIL.018 Too Much Urgent Displacing Important | Without priority marks, urgent work displaces important work. |

---

## Constraints and Applicability

| Constraint | Description |
|-----------|-------------|
| **Weekly horizon** | Selection happens once per week during the Strategy Session. |
| **Explicit budget fit** | The sum of selected WP estimates must not exceed the available budget by more than 10%. |
| **Named constraint** | Name one bottleneck each week. |
| **Carry-over triage** | Make a decision for every pending WP from the previous week: keep / demote / defer / close. |

### When Applicable
- At the start of each week (Strategy Session, Monday)
- After a significant external change (a deadline shift, a new blocker, or a reversal of priorities) — revisit the selection midweek

### When Not Applicable
- Single-WP weeks (rare; skip directly to Planning)
- Emergency mode (all work is urgent, with no capacity for planned WPs)

---

## SoTA Status

**Status**: `current`

**Basis**: Weekly WP selection as a distinct stage between Strategizing and Planning draws from systems engineering (iteration backlog selection), Scrum (sprint planning), Shape Up (betting table), and the Theory of Constraints (TOC) (bottleneck focus). Explicit carry-over triage addresses the problem of pending WPs piling up unnoticed.

**Revision criterion**: The status changes if (a) AI-driven selection yields higher throughput in benchmarks that span multiple weeks, or (b) continuous flow replaces the weekly cycle and removes discrete iterations.

---

## References to Related Items

- Work Product: [PD.WP.007 Priority Projects List](../04-work-products/PD.WP.007-priority-projects-list.md)
- Method: [PD.METHOD.008 Strategizing](./PD.METHOD.008-strategizing.md)
- Method: [PD.METHOD.009 Planning](./PD.METHOD.009-planning.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Reference Template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired the method.

