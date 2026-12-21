---
created: 2026-02-19
id: PD.WP.015
last_updated: 2026-02-19
name: Task List
related:
  produced_by:
  - PD.METHOD.008
  - PD.METHOD.009
status: active
summary: A maintained list of tasks for priority projects, grouped by project and
  classified by type
---

# [PD.WP.015] Task List

---

## Definition

The **Task List** groups tasks by priority project and classifies each task along two dimensions: Important/Current and Permanent/Temporary. Keep only two or three main tasks visible per project and put the rest in overflow. Review and update the list at each Strategizing session. The Task List connects strategic priorities to daily execution by supplying tasks for the work plan.

A Task List is NOT:
- A Priority Projects List, which identifies priority projects rather than the tasks within them
- A calendar, which assigns time slots rather than listing tasks
- An inbox, which holds unsorted inputs rather than classified and prioritized tasks
- A completion log, which records completed work rather than active or pending tasks

---

## Purpose

| Function | Description |
|----------|-------------|
| **Execution bridge** | Turns priority projects into actionable tasks |
| **Focus** | Limits the main view to two or three tasks per project |
| **Classification** | Uses type tags (Important/Current, Permanent/Temporary) to guide scheduling |
| **Work plan source** | Supplies tasks for daily and weekly plans |
| **Nothing forgotten** | Keeps deferred tasks in overflow without cluttering the main view |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Identify and review tasks during Strategizing sessions |
| [PD.METHOD.009 Planning](../03-methods/PD.METHOD.009-planning.md) | Refine and schedule tasks during Planning |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.009 Planning](../03-methods/PD.METHOD.009-planning.md) | Uses the Task List to build daily and weekly plans |
| [PD.METHOD.001 Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md) | Tracks time spent on listed tasks |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Selects the next task to work on |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written artifact** | A reader can open the list |
| **Grouped by project** | Each task appears under its priority project |
| **Type classification** | Each task has one tag from each pair: Important/Current and Permanent/Temporary |
| **Updated weekly** | Review the list at each Strategizing session |
| **Bounded visible set** | Only two or three main tasks appear per project; the rest go in overflow |

**Existence check**: Can someone else read the list and tell which tasks are active for each priority project, what type each task is, and which tasks are deferred?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Project alignment** | Every task belongs to a priority project | Check that each task links to a priority project |
| **Classified** | Every task has type tags | Check that the tags are visible |
| **Bounded** | The main view shows only two or three tasks per project; overflow holds the rest | Count the main tasks |
| **Actionable** | Each task is specific enough to start (not "work on project X") | Name the first action |
| **Up to date** | The list reflects the latest Strategizing session | Check the date of the last update |
| **No orphans** | The list contains no tasks from non-priority projects | Compare the projects against the Priority Projects List |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Grouped table** | One section per project, with a type and status for each task |
| **Kanban board** | One column per status, with project and type tags on each card |
| **Exocortex note** | A structured note with project headings and task entries |

### Minimal Structure

```
## Project: [name]
| # | Task | Type | Status |
|---|------|------|--------|
| 1 | [task formulation] | Important / Permanent | active |
| 2 | [task formulation] | Current / Temporary | active |

### Overflow
| # | Task | Type | Notes |
|---|------|------|-------|
| 3 | [deferred task] | Current / Temporary | blocked by #1 |
```

---

## Anti-Patterns

| Anti-Pattern | Why It Is a Problem |
|--------------|---------------------|
| Flat list without project grouping | Readers cannot see which priority project each task supports |
| No type classification | Readers cannot distinguish important tasks from current tasks and may favor urgent work |
| Unbounded visible set | With 20 tasks per project in view, it is hard to focus |
| No regular review | Stale tasks accumulate, and completed tasks stay on the list |
| Tasks without projects | Tasks have no clear link to strategic priorities |
| Vague formulations | "Work on thesis" does not give a clear starting point. Use "Write section 3.2 of thesis" instead |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.007 Priority Projects List](./PD.WP.007-priority-projects-list.md) | Identifies the projects that the tasks belong to |
| [PD.WP.014 Daily Routine](./PD.WP.014-daily-routine.md) | Provides time blocks for doing the tasks |
| [PD.WP.001 Time Budget](./PD.WP.001-time-budget.md) | Tracks actual time spent on tasks |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md), [PD.METHOD.009 Planning](../03-methods/PD.METHOD.009-planning.md)
- Task classification: PD.FORM.010 (Task Classification 3x2)
- Distinction: PD.D.041 (Task/Work Formulation/Work)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

