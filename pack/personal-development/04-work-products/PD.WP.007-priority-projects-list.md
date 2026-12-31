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
summary: A list of 1–7 priority projects with time budgets for the strategizing horizon,
  selected using explicit criteria
---

# [PD.WP.007] Priority Projects List

---

## Definition

The **Priority Projects List** is a subset of the [Projects List (PD.WP.042)](PD.WP.042-projects-list.md), not a separate document. It contains 1–7 projects selected for the strategizing horizon (typically 3–6 months). Each project has a time budget of 50–500 hours, addresses specific dissatisfactions, and meets explicit selection criteria. The list is the main actionable output of strategizing: it determines what the agent works on.

A priority projects list is NOT:
- A complete list of all possible projects (that is a broader inventory)
- A to-do list (that lists tasks within projects, not the projects themselves)
- A wish list (every project needs a time budget)
- A static document (review and adjust it weekly)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Focus** | Limits concurrent work so attention is not spread across too many projects |
| **Resource allocation** | Divides the available time among the selected projects |
| **Accountability** | Makes commitments explicit and easy to track |
| **Anti-multitasking** | Favors finishing projects in sequence over taking on too many at once |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Applies selection criteria to the full Projects List |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| Planning | Turns priority projects into weekly and daily task schedules |
| [PD.METHOD.001 Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md) | Compares actual hours with budgeted hours |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews progress on each priority project weekly |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written list** | Another person can locate and read the list |
| **1–7 projects** | The list contains between 1 and 7 projects (not 0 or 20) |
| **Time budgets** | Each project has a budget of 50–500 hours |
| **Selection criteria applied** | Each project meets explicit selection criteria; intuition alone is not enough |
| **Dissatisfaction linkage** | Each project addresses at least one dissatisfaction |
| **Current stage described** | Each project specifies the work product for its current stage, the due date, and the total and weekly hours. See [PD.METHOD.009](../03-methods/PD.METHOD.009-planning.md) |
| **Coherence checked** | Check the selected projects against one another and against the roles list for conflicts over time, money, or energy at different activity scales. See [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md), parts 3b and 3c. Record the activity scale and links in the corresponding row of PD.WP.042 |
| **Dated** | The list shows when it was created or last updated |

**Existence check**: Can another person read the list and tell which projects the agent is pursuing, how much time each gets, and why each was selected?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Limit respected** | No more than 7 concurrent projects (1–3 for beginners) | Count the entries |
| **Budgets realistic** | Time budgets fit the hours available in the daily routine | Cross-check against the Time Budget |
| **Criteria-based** | The list documents and applies the selection criteria | Check that the criteria are visible |
| **Includes investment projects** | At least one project builds future capabilities | Check that an investment project is marked |
| **No fatal risk** | Each risky project has a defined maximum acceptable loss | Check for a risk assessment |
| **Weekly review** | Each strategizing session updates the list | Check the last update date |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Table** | Columns: project name, method, dissatisfaction, budgeted hours, horizon, status |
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
| Too many projects | Attention is spread too thin to complete any project well |
| No time budgets | Projects without allocated time are wishes, not plans |
| Intuition-only selection | Without explicit criteria, priorities shift with mood |
| Never revised | The list no longer reflects current dissatisfactions |
| All projects of the same type | Without investment projects, you do not build future capabilities |
| No maximum acceptable loss | A fatal error can erase years of progress |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md); [PD.METHOD.105](../03-methods/PD.METHOD.105-priority-selection-by-criteria-scale.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> 18 December 2026 — Added PD.METHOD.105 Priority Selection by Criteria with a Rating Scale to `produced_by`, pending the pack author's confirmation.

> 18 December 2026 — The pack author confirmed the addition that day.

> 28 December 2026 — The pack author confirmed that the Priority Projects List is a selected subset of PD.WP.042 and that the list includes a project coherence check.

