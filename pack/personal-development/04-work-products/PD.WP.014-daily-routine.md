---
created: 2026-02-19
id: PD.WP.014
last_updated: 2026-12-16
name: Daily Routine
related:
  produced_by:
  - PD.METHOD.009
  - PD.METHOD.006
  - PD.METHOD.073
  - PD.METHOD.080
  - PD.METHOD.081
status: active
summary: A daily template with approximate wake-up and bedtimes and general principles
  for balancing work and rest
---

# [PD.WP.014] Daily Routine

---

## Definition

**Daily Routine** is a template for the day. It sets approximate wake-up and bedtimes and gives general principles for allocating time to work and rest. Example: morning = important (intellectual) work, afternoon = current (operational) work, evening = leisure. It provides rhythm, reduces switching costs, and reveals overlooked time. "Nothing is so easily ignored and nothing so easily delivers value as a daily routine."

A daily routine is NOT:
- A detailed schedule (which specifies exact minutes; a routine uses time blocks)
- A productivity system (which optimizes output; a routine provides rhythm)
- A to-do list (which lists tasks; a routine allocates time to types of activity)
- A habit tracker (which monitors specific behaviors; a routine structures the day)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Rhythm** | Establishes predictable patterns that reduce decision fatigue |
| **Switching cost reduction** | Groups similar activities to reduce context switching |
| **Visibility of overlooked time** | Makes time visible that is easy to overlook |
| **Important work protection** | Reserves peak energy time for important work, not just current work |
| **Sleep and rest protection** | Sets aside time for recovery so work does not spill into rest time |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.009 Planning](../03-methods/PD.METHOD.009-planning.md) | Creates the routine as part of planning |
| [PD.METHOD.006 Leisure Organization](../03-methods/PD.METHOD.006-leisure-organization.md) | Adds leisure blocks to the daily template |
| [PD.METHOD.073 Daily Development Slot Protection](../03-methods/PD.METHOD.073-daily-development-slot-protection.md) | Reserves a protected slot for self-development in the routine |
| [PD.METHOD.080 Sleep Regime Keeping](../03-methods/PD.METHOD.080-sleep-regime-keeping.md) | Sets bedtime, wake-up time, and sleep conditions |
| [PD.METHOD.081 Meal Regime Keeping](../03-methods/PD.METHOD.081-meal-and-water-regime.md) | Sets mealtimes and includes a way to remember to drink water |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.009 Planning](../03-methods/PD.METHOD.009-planning.md) | Uses the routine as a template for daily plans |
| [PD.METHOD.001 Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md) | Compares actual time use with the routine |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Follows the rhythm in daily life |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written document** | Another person can open and read it; it is not just "in my head" |
| **Time blocks** | Contains named blocks with approximate times |
| **Work type distinction** | Distinguishes important (intellectual) work slots from current (operational) work slots |
| **Sleep block** | Includes wake-up time, bedtime, and a target sleep duration |
| **Leisure block** | Explicitly includes time for rest and leisure |

**Existence check**: Can another person read the document and tell when the learner intends to wake up, do important work, rest, and go to bed?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Important work protected** | The routine reserves peak energy time for important work, not meetings or email | Check which activities occupy those blocks |
| **Realistic** | The template matches the learner's actual capacity rather than assuming 14 productive hours a day | Cross-check with the Time Budget |
| **Adequate sleep** | The sleep block allows 7–9 hours | Check the block duration |
| **Leisure present** | The routine sets aside time for rest instead of relying on "whatever time is left" | Check for leisure blocks |
| **Actually followed** | The learner's days roughly match the template | Compare with Time Accounting records |
| **Reviewed periodically** | The learner updates the routine when circumstances change | Check the update date |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Block table** | Rows: time ranges. Columns: activity type, description |
| **Visual timeline** | Horizontal bar showing blocks across the day |
| **Text description** | Narrative with approximate times and principles |

### Minimal Structure

```
Wake: ~[time]

[time]-[time]: Morning routine (personal care, breakfast)
[time]-[time]: Important work (intellectual, creative)
[time]-[time]: Break / movement
[time]-[time]: Current work (operations, meetings, email)
[time]-[time]: Leisure (active: sport, walk)
[time]-[time]: Evening (reading, family, passive rest)

Sleep: ~[time] (target: [N]h)
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| No routine at all | Every day starts from scratch, which increases switching costs |
| Over-scheduled | Planning every minute leaves no room for changes |
| Important work in low-energy slots | Intellectual or creative work comes after eight hours of meetings |
| No sleep or rest blocks | Putting off sleep until the work is done is unsustainable |
| Routine as aspiration | The learner creates a perfect template but never follows it |
| Work fills all time | Without explicit leisure blocks, work expands to fill the time available |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.001 Time Budget](./PD.WP.001-time-budget.md) | Shows how closely the learner follows the routine |
| [PD.WP.013 My Leisure Practices](./PD.WP.013-my-leisure-practices.md) | Supplies activities for the leisure blocks |
| [PD.WP.015 Task List](./PD.WP.015-task-list.md) | Supplies tasks for the work blocks |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Ignoring Sleep and Daily Routine | PD.FAIL.021 |
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.009 Planning](../03-methods/PD.METHOD.009-planning.md), [PD.METHOD.006 Leisure Organization](../03-methods/PD.METHOD.006-leisure-organization.md)
- Principle: PD.PRINC.019 (Important on Protected Time)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

---

> 16 December 2026 — The methods table entry for PD.METHOD.081 changed to "Meal Regime Keeping" and now includes a way to remember to drink water. The wording awaits the author's confirmation.

