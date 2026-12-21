---
created: 2025-02-04
id: PD.WP.001
last_updated: 2025-02-04
name: Time Budget
related:
  produced_by:
  - PD.METHOD.001
status: active
summary: \"A structured record of how time is allocated across categories over a specified
  period, used as a basis for analysis\"
---

# [PD.WP.001] Time Budget

---

## Definition

**Time Budget** is a structured record of time allocation across defined categories for a specified period. It is an observable artifact that records how someone spends their time (accounting) or plans to spend it (planning).

A time budget is NOT:
- A narrative description of activities ("I worked on the project")
- A to-do list (tasks without time allocation)
- A schedule (fixed slots without totals by category)
- A feeling about time use ("I was productive")

---

## Purpose

| Function | Description |
|----------|-------------|
| **Evidence** | Provides verifiable data about time allocation |
| **Comparison basis** | Supports comparisons across periods and between planned and actual allocations |
| **Decision input** | Informs allocation changes based on observed patterns |
| **Accountability artifact** | Makes time use visible for review |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.001 Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md) | Primary method for recording actual time use |
| Time Planning (future method) | Records planned time use |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [Agent](../02-domain-entities/02A-roles.md#agent) | Reviews their own allocation patterns |
| [Analyst](../02-domain-entities/02A-roles.md#analyst) | Identifies discrepancies and trends |
| [Mentor](../02-domain-entities/02A-roles.md#mentor) | Uses the budget to give feedback on resource allocation |
| Time Planning method | Uses the budget as input for planning the next period |

---

## Existence Criteria

How to verify that a time budget exists (not just a description of one):

| Criterion | Test |
|-----------|------|
| **Physical/digital artifact** | You can point to it, open it, and share it |
| **Structured format** | Uses explicit categories instead of free-form prose |
| **Time coverage** | Specifies the period (day, week, month) |
| **Quantified allocation** | Includes durations, not just activity names |
| **Completeness** | Accounts for all time in the period or explicitly marks gaps |

**Existence check**: Can another person inspect this artifact and determine time allocation without asking the creator?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Accuracy** | Reflects actual time spent | Cross-check against the calendar and the artifacts produced |
| **Granularity** | Provides enough detail to identify patterns | Check that categories distinguish meaningfully different activities |
| **Consistency** | Uses the same categories across periods | Check that the category definitions are documented and stable |
| **Completeness** | Leaves no time unaccounted for | Check that the category totals add up to the full duration of the period |
| **Timeliness** | Records time soon after each activity | Check that the delay between the activity and the entry is less than 24 hours |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Spreadsheet** | Rows: time intervals or days. Columns: categories. Cells: durations. |
| **Time-tracking export** | Structured data from a time-tracking application |
| **Annotated calendar** | Calendar with category tags and actual durations |
| **Tabular log** | Table with columns for date, start, end, category, and notes |

### Minimal Structure

```
Period: [date range]
Categories: [list]
Allocations:
  Category A: X hours (Y%)
  Category B: X hours (Y%)
  ...
Total: [period duration]
Unaccounted: [if any]
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic | Related Failure Mode |
|--------------|-----------------|---------------------|
| Narrative only | "I worked a lot" is neither verifiable nor structured | [PD.FAIL.006 Work Product Confused with Description](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |
| Intentions as actuals | Recording plans instead of facts | Distorts the feedback loop |
| Unstable categories | Changing categories midway through a period | Prevents comparisons |
| Precision theater | Reporting to the minute when actual times are uncertain by 30 minutes | Gives a false impression of accuracy |
| Judgment-laden categories | Using "Wasted time" instead of a neutral label such as "Leisure" | Mixes observation with judgment |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| Activity log (future) | Records activities in more detail, with less emphasis on categories |
| Time plan (future) | Records intended allocations rather than actual time use |
| Period review (future) | Uses the time budget to analyze the period |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.001 Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

