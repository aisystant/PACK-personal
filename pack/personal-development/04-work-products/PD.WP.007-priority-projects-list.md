---
created: 2026-02-11
id: PD.WP.007
last_updated: 2026-12-18
name: Priority Projects List
related:
  produced_by:
  - PD.METHOD.008
  - PD.METHOD.105
status: active
summary: A list of 1–7 priority projects selected using explicit criteria, with a
  time budget for each project over the strategizing horizon
---

# [PD.WP.007] Priority Projects List

---

## Definition

The **Priority Projects List** contains 1–7 projects selected for work within the strategizing horizon (typically 3–6 months). Each project has a time budget of 50–500 hours, addresses specific dissatisfactions, and meets explicit selection criteria. The list is the main actionable output of Strategizing: it determines which projects the agent works on.

A Priority Projects List is NOT:
- A complete list of all possible projects (that belongs in a broader inventory)
- A to-do list (which contains tasks within projects, not the projects themselves)
- A wish list (each project needs a time budget)
- A static document (the Learner reviews and adjusts it weekly)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Focus** | Limits concurrent work so attention does not spread across too many projects |
| **Resource allocation** | Allocates available time across selected projects |
| **Accountability** | Makes commitments explicit and easy to track |
| **Anti-multitasking** | Favors finishing projects in sequence over taking on too many at once |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Applies selection criteria to the full project list |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| Planning method | Turns priority projects into weekly and daily task schedules |
| [PD.METHOD.001 Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md) | Tracks actual time spent against the time budget |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews progress on each priority project weekly |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written list** | Another person can locate and read the list |
| **1–7 projects** | The list contains between 1 and 7 projects (not 0, not 20) |
| **Time budgets** | Each project has a budget of 50–500 hours |
| **Selection criteria applied** | Each project meets explicit selection criteria; intuition alone is not enough |
| **Dissatisfaction linkage** | Each project traces back to at least one dissatisfaction |
| **Dated** | The list shows when it was created or last updated |

**Existence check**: Can another person read this list and tell which projects the agent is pursuing, how much time each gets, and why each is on the list?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Limit respected** | No more than 7 concurrent projects (1–3 for beginners) | Count entries |
| **Realistic budgets** | Time budgets fit the hours available in the daily routine | Compare the total budget with available time |
| **Criteria-based** | The list records the criteria and shows how they guide selection | Check that the criteria and their application are visible |
| **Includes investment projects** | At least one project builds future capabilities | Look for a project marked as an investment |
| **No fatal risk** | Each risky project has a defined limit on acceptable damage | Check the risk assessment |
| **Weekly review** | The Learner updates the list at each Strategizing session | Check the date of the latest update |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Table** | Columns: project name, method, dissatisfaction, time budget in hours, horizon, status |
| **Kanban board** | Cards with project details in priority order |
| **Spreadsheet** | Shows the selection criteria scores for each project |

### Minimal Structure

```
| # | Project | Method | Hours | Horizon | Status |
|---|---------|--------|-------|---------|--------|
| 1 | [name by method + result] | [practice] | [50-500] | [3-6 mo] | [active/paused] |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Too many projects | Splitting attention across too many projects makes it hard to finish any of them well |
| No time budgets | Projects without allocated time are wishes, not plans |
| Intuition-only selection | Without explicit criteria, priorities shift with mood |
| Never revised | As dissatisfactions change, the list no longer reflects them |
| All projects of the same type | Without investment projects, the agent does not build future capabilities |
| No limit on acceptable damage | A serious mistake can undo years of progress |

---

## References

- Produced by: [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md); [PD.METHOD.105 Choosing Priorities With Criteria and a Rating Scale](../03-methods/PD.METHOD.105-priority-selection-by-criteria-scale.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

> 18 December 2026 — The `produced_by` field gained an entry for PD.METHOD.105 Choosing Priorities With Criteria and a Rating Scale, pending confirmation.

> 18 December 2026 — The pack author confirmed the addition.

