---
created: 2026-02-11
id: PD.WP.007
last_updated: 2026-12-28
name: Priority Projects List
related:
  produced_by:
  - PD.METHOD.008
  - PD.METHOD.105
status: active
summary: A list of 1-7 priority projects with time budgets for the strategizing horizon,
  selected using explicit criteria
---

# [PD.WP.007] Priority Projects List

---

## Definition

The **Priority Projects List** is a subset of the [Project List (PD.WP.042)](PD.WP.042-projects-list.md), not a separate document. It contains 1-7 projects to carry out within the strategizing horizon (typically 3-6 months). Each project has a time budget of 50-500 hours, addresses specific dissatisfactions, and meets explicit selection criteria. The list is the main actionable output of strategizing: it determines what the agent works on.

A priority projects list is NOT:
- A complete inventory of all possible projects
- A to-do list (a to-do list contains tasks within projects, not the projects themselves)
- A wish list (each selected project needs a time budget)
- A static document (review and adjust the list weekly)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Focus** | Limits concurrent work to keep attention from spreading across too many projects |
| **Resource allocation** | Allocates the available time across selected projects |
| **Accountability** | Makes commitments explicit and easy to track |
| **Anti-multitasking** | Favors finishing projects in sequence over taking on too many at once |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Applies selection criteria to the full Project List |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| Planning | Turns priority projects into weekly and daily task schedules |
| [PD.METHOD.001 Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md) | Tracks actual time spent against budgeted time |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews progress on each priority project weekly |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written list** | Another person can find and read it |
| **1-7 projects** | Contains between 1 and 7 projects (not 0, not 20) |
| **Time budgets** | Each project has 50-500 hours allocated |
| **Selection criteria applied** | Each project meets explicit selection criteria rather than relying on intuition alone |
| **Dissatisfaction linkage** | Each project addresses at least one dissatisfaction |
| **Current stage described** | Each project names the work product for its current stage, the due date, and the total and weekly hours. See [PD.METHOD.009](../03-methods/PD.METHOD.009-planning.md) |
| **Coherence checked** | The check compares the selected projects with one another and with the roles list for conflicts over time, money, or energy at different scope levels ([PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md), parts 3b and 3c). The project row in PD.WP.042 records the scope level and links |
| **Dated** | Shows the creation or update date |

**Existence check**: Can another person read this list and tell which projects the agent is pursuing, how much time each gets, and why each was selected?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Limit respected** | No more than 7 concurrent projects (1-3 for beginners) | Count entries |
| **Budgets realistic** | Time budgets match the hours available in the daily routine | Cross-check against the time budget |
| **Criteria-based** | The list documents the selection criteria and shows how they apply | Check that the criteria are visible |
| **Includes investment projects** | At least one project invests in future capabilities | Check for the investment label |
| **No fatal risk** | Each risky project has a defined maximum acceptable loss | Check the risk assessment |
| **Weekly review** | The list is updated at each strategizing session | Check the last update date |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Table** | Columns: project name, method, dissatisfaction, time budget in hours, horizon, status |
| **Kanban board** | Cards with project details in priority order |
| **Spreadsheet** | Shows the scores for each project against the criteria |

### Minimal Structure

```
| # | Project | Method | Hours | Horizon | Current stage (work product, due, hours) | Status |
|---|---------|--------|-------|---------|------------------------------------------|--------|
| 1 | [name by method + result] | [practice] | [50-500] | [3-6 mo] | [work product + readiness sign; date; 25 h, 5 h/week] | [active/paused] |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Too many projects | Splitting attention across too many projects makes it hard to finish any of them well |
| No time budgets | Projects without allocated time are wishes, not plans |
| Intuition-only selection | Without explicit criteria, priorities shift with mood |
| Never revised | A static list stops reflecting current dissatisfactions |
| All projects same type | Without investment projects, the agent does not build new capabilities |
| No maximum damage defined | A single costly mistake can undo years of progress |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md); [PD.METHOD.105](../03-methods/PD.METHOD.105-priority-selection-by-criteria-scale.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> 18 December 2026 — PD.METHOD.105 Choosing Priorities With Criteria and a Rating Scale was added to `produced_by` pending confirmation by the pack author.

> 18 December 2026 — The pack author confirmed the addition, and the provisional labels were removed.

> 28 December 2026 — The pack author confirmed that the Priority Projects List is a subset of PD.WP.042 and approved the addition of the project coherence check.

