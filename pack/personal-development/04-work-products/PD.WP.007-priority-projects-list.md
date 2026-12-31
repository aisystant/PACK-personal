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
summary: A list of 1-7 priority projects selected using explicit criteria, with a
  time budget for each project over the strategizing horizon
---

# [PD.WP.007] Priority Projects List

---

## Definition

The **Priority Projects List** is a subset of the [Project List (PD.WP.042)](PD.WP.042-projects-list.md), not a separate document. It contains 1-7 projects to carry out within the strategizing horizon (typically 3-6 months). Each project has a time budget (50-500 hours), links to specific dissatisfactions, and meets explicit selection criteria. The list is the main actionable output of strategizing: it determines which projects the agent works on.

A priority projects list is NOT:
- A complete list of all possible projects (that is a broader inventory)
- A to-do list (which contains tasks within projects, not projects themselves)
- A wish list (each project needs a time budget)
- A static document (review and adjust it weekly)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Focus** | Limits concurrent work so attention does not scatter across projects |
| **Resource allocation** | Allocates the available time across selected projects |
| **Accountability** | Makes commitments explicit and trackable |
| **Anti-multitasking** | Promotes finishing projects in sequence rather than taking on too many at once |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Applies selection criteria to the full Project List |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| Planning method | Turns priority projects into weekly and daily task schedules |
| [PD.METHOD.001 Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md) | Tracks actual time spent against budgeted time |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews progress on each priority project weekly |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written list** | A reader can locate and read the list |
| **1-7 projects** | The list contains between 1 and 7 projects (not 0, not 20) |
| **Time budgets** | Each project has a budget of 50-500 hours |
| **Selection criteria applied** | Each project meets explicit selection criteria; intuition alone does not determine the selection |
| **Dissatisfaction linkage** | Each project links to at least one dissatisfaction |
| **Current stage described** | Each project names the work product for its current stage and gives the due date and hours (total and per week). See [PD.METHOD.009](../03-methods/PD.METHOD.009-planning.md) |
| **Coherence checked** | Check the selected projects against one another and against the roles list for conflicts over time, money, or energy at different activity scales ([PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md), parts 3b and 3c). Keep the activity scale and links in the corresponding row of PD.WP.042 |
| **Dated** | The list shows its creation or last update date |

**Existence check**: Can another person read the list and tell which projects the agent is pursuing, how much time each gets, and why each was chosen?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Limit respected** | No more than 7 concurrent projects (1-3 for beginners) | Count the entries |
| **Budgets realistic** | Project time budgets fit the hours available in the daily routine | Cross-check against the time budget |
| **Criteria-based** | The list documents the selection criteria and shows how they apply | Check that the criteria are visible |
| **Includes investment projects** | At least one project invests in future capabilities | Check for a project marked as an investment |
| **No fatal risk** | Each risky project has a defined limit on acceptable damage | Check for a risk assessment |
| **Weekly review** | Each strategizing session updates the list | Check the last update date |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Table** | Columns: project name, method, dissatisfaction, time budget in hours, horizon, status |
| **Kanban board** | Cards with project details in priority order |
| **Spreadsheet** | Scores for each project against the selection criteria |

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
| Never revised | The list no longer reflects current dissatisfactions |
| All projects same type | Without investment projects, the list does not build future capabilities |
| No maximum damage defined | A serious mistake can undo years of progress |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md); [PD.METHOD.105](../03-methods/PD.METHOD.105-priority-selection-by-criteria-scale.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> 18 December 2026 — PD.METHOD.105, Choosing Priorities With Criteria and a Rating Scale, was added to `produced_by` pending confirmation from the pack author.

> 18 December 2026 — The pack author confirmed the addition that day.

> 28 December 2026 — The pack author confirmed that the list is a selected subset of PD.WP.042 and approved the addition of a project coherence check.

