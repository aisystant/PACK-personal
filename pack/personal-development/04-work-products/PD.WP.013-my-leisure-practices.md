---
id: PD.WP.013
name: My Leisure Practices
aliases:
- My Leisure Practices
name_en: My Leisure Practices
status: active
summary: A table of personal leisure practices organized by time horizon, from minutes
  to years
created: 2026-02-19
last_updated: 2026-12-28
related:
  consumed_by:
  - PD.METHOD.069
  produced_by:
  - PD.METHOD.006
---

# [PD.WP.013] My Leisure Practices

---

## Definition

**My Leisure Practices** is a table of all personal leisure practices organized by time horizon (hour, day, week, month, quarter, year). It covers physical activity and sports, health maintenance, cultural and educational activities, passive rest, and "at least once" experiences. You update it when you practice Leisure Organization. It is a personal inventory, not a prescription for how to spend your leisure time.

A leisure practices table is NOT:
- A schedule (a schedule assigns time slots; the table lists existing practices)
- A wellness plan (a wellness plan prescribes health interventions; the table records actual practices)
- A bucket list (a bucket list lists aspirations; the table records what you actually do)
- A fitness program (fitness is only one class of leisure practice)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Visibility** | Shows the full range of your leisure practices |
| **Balance check** | Reveals gaps in time horizons or practice classes |
| **Echeloned planning** | Helps you plan leisure across multiple time horizons |
| **Protection of leisure time** | Helps prevent work from crowding out leisure |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.006 Leisure Organization](../03-methods/PD.METHOD.006-leisure-organization.md) | Create and maintain the table during leisure planning sessions |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.009 Planning](../03-methods/PD.METHOD.009-planning.md) | Schedule leisure practices in daily and weekly plans |
| [PD.METHOD.006 Leisure Organization](../03-methods/PD.METHOD.006-leisure-organization.md) | Review and update the table quarterly |
| [PD.METHOD.069 Style Change](../03-methods/PD.METHOD.069-style-change.md) | Use the "Hard Pleasures" section to find a replacement method when the urge for an easy pleasure triggers a change |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Selects specific leisure activities from the inventory |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written table** | The table groups practices by time horizon |
| **At least 3 horizons** | The table lists practices for at least 3 different time horizons |
| **Multiple classes** | The table covers at least 2 practice classes |
| **Updated quarterly** | The most recent update is within the past quarter |
| **Weekly state mark** | Each practice has a dated entry for its current state once a week, as specified in PD.METHOD.006 |
| **Personal** | The table records your actual practices, not generic recommendations |

**Existence check**: Can another person read the table and tell which leisure practices you engage in across different time horizons?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **All horizons covered** | From hourly breaks to annual experiences | Check that all 6 horizons appear |
| **All classes represented** | Physical activity, health, culture, passive rest, and "at least once" experiences | Check that all 5 classes appear |
| **Actually practiced** | Entries reflect what you do, not what you aspire to do | Cross-check with the Time Budget |
| **Specific enough** | "Swimming on Tuesdays and Thursdays at 7 a.m.", not just "sports" | Check that entries include concrete details |
| **Quarterly review** | The table reflects seasonal changes and new interests | Check the date of the most recent update |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Matrix table** | Rows: time horizons. Columns: practice classes. Cells: specific practices |
| **List by horizon** | One section per horizon, with the relevant practices listed under each |
| **Exocortex note** | Structured note with tags for horizon and class |

### Minimal Structure

```
| Horizon | Motor/Sports | Health | Cultural | Passive | "At Least Once" |
|---------|-------------|--------|----------|---------|----------------|
| Hour | [stretch] | — | — | [tea break] | — |
| Day | [walk] | [sleep routine] | [reading] | [music] | — |
| Week | [gym ×3] | — | [museum] | [movie] | — |
| Month | [hike] | [massage] | [concert] | — | [new restaurant] |
| Quarter | [sports event] | [checkup] | [course] | [vacation] | [new city] |
| Year | [marathon] | — | [festival] | [long trip] | [new country] |
```

### "Hard Pleasures" Section (Replacement List)

Use a separate section of the table for your personal list of hard pleasures: activities that take effort to start and leave you feeling fulfilled. You might list up to ten. The curriculum calls this exercise "10 Activities That Leave Me Feeling Fulfilled." Easy pleasures offer quick relief without effort, such as checking a feed or scrolling endlessly. Other materials contrast "quick" and "creative" pleasure ([D.096](../01-domain-contract/01B-distinctions.md)) or "passive" and "active" leisure.

The list gives you replacements to choose from rather than activities to ban. As the principles curriculum puts it, "Bans do not work; replacement does." A ban leaves a gap that the easy pleasure fills again. FPF does not directly support this claim. The urge for an easy pleasure is a recurring trigger. Use [PD.METHOD.069 Style Change](../03-methods/PD.METHOD.069-style-change.md) to respond: choose a replacement method from this section, record what you did, and rate how fulfilled you felt before and after on the same scale from 1 to 5. Also record urges that do not lead to a replacement. The before-and-after ratings are a cue for personal reflection, not evidence of a lasting result.

You choose which activities to list and make the replacement yourself. Your AI environment can store the list and entries and calculate weekly totals, but it does not choose a pleasure for you.

**Items set aside for the author to decide where they belong.** These items from PD.METHOD.083 Replacing Easy Pleasures with Hard Ones are not part of this work product:
- A weekly summary of replacements.
- A draft signal: "Uncontrolled scrolling for more than two hours a day on three or more days in a week." The pilot did not confirm it in a line-by-line review.
- A review criterion based on 28 days of records: the share of urges that lead to a replacement is lower in the last 7 days than in the first 7. If you also track time, the time spent on easy pleasures in the last 7 days is at least as high as in the first 7.
- Four distortions: "Banning Instead of Replacing," "Replacing Just to Tick a Box," "Recording Only Successes," and "Treating a Rating as Proof."
- The Force "Rest ↔ Effort": when you are exhausted, a hard pleasure may take more effort than you can manage. In that case, you need rest, not a replacement.
- The boundary with [PD.METHOD.082 Attention Control](../03-methods/PD.METHOD.082-attention-control.md), which addresses distractions during work.
- Two common failure modes: [PD.FAIL.041 Quick Pleasure Displacement Cycle](../05-failure-modes/PD.FAIL.041-quick-pleasure-displacement-cycle.md) and [PD.FAIL.020 Passive Leisure Default](../05-failure-modes/PD.FAIL.020-passive-leisure-default.md).
- The distinction [D.066 Direct Pleasure ≠ Pleasure from Creating Systems](../01-domain-contract/01B-distinctions.md).
- Support from the principles: the review on 27 November 2026 found no direct support for replacing pleasures. CB.12 offers a weak analogy for preparing a list in advance. A.3.1.WT and SYSE.46 provide a basis for the review criterion and the four distortions.

These items remain only in the withdrawn text of PD.METHOD.083.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Only one class | All leisure is "Netflix," with no physical, cultural, or health practices |
| Only short horizons | Hourly and daily practices appear, but there is nothing to look forward to for the quarter or year |
| Aspirational list | The table lists activities you want to do but do not actually do |
| Never updated | The list is two years old and no longer reflects your interests |
| Work disguised as leisure | "Educational" activities are actually professional tasks |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.014 Daily Routine](./PD.WP.014-daily-routine.md) | Allocates time blocks for leisure practices |
| [PD.WP.001 Time Budget](./PD.WP.001-time-budget.md) | Shows whether you actually spend time on leisure |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.006](../03-methods/PD.METHOD.006-leisure-organization.md)
- Leisure classification: PD.FORM.009 (Leisure Practice Classification)
- Principle: PD.PRINC.011 (Echeloned Leisure)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> On 17 December 2026, the pack author approved the text, and the remaining "agent text" labels were removed.

> On 26 December 2026, the pack author approved the text added that day after an independent review, and the "agent text" labels were removed.

