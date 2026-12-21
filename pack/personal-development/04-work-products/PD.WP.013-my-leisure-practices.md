---
created: 2026-02-19
id: PD.WP.013
last_updated: 2026-12-11
name: My Leisure Practices
name_en: My Leisure Practices
related:
  consumed_by:
  - PD.METHOD.069
  produced_by:
  - PD.METHOD.006
status: active
summary: A table of personal leisure practices organized by time horizon, from minutes
  to years
---

# [PD.WP.013] My Leisure Practices

---

## Definition

**My Leisure Practices** is a table of all personal leisure practices organized by time horizon: hour, day, week, month, quarter, and year. The classes are movement and sports, health maintenance, culture and learning, passive rest, and "at least once" experiences. You update the table as part of Leisure Organization. It is a personal inventory, not a prescription for how to spend your leisure time.

A leisure practices table is NOT:
- A schedule (a schedule assigns time slots; the table lists existing practices)
- A wellness plan (a wellness plan prescribes health interventions; the table records what you do)
- A bucket list (a bucket list describes what you hope to do; the table records what you actually do)
- A fitness program (a fitness program covers only one class of leisure practice)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Visibility** | Shows the full range of your leisure practices |
| **Balance check** | Reveals gaps in time horizons or practice classes |
| **Planning across horizons** | Helps you plan leisure over both short and long periods |
| **Protection against neglect** | Helps keep work from crowding out leisure |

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
| [PD.METHOD.069 Style Change](../03-methods/PD.METHOD.069-style-change.md) | Use the "Hard Pleasures" section to choose a replacement Method when a craving for an easy pleasure triggers the change |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Selects specific leisure activities from the inventory |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written table** | The table organizes practices by time horizon |
| **At least 3 horizons** | The table lists practices for at least 3 different horizons |
| **Multiple classes** | The table includes at least 2 different practice classes |
| **Updated quarterly** | The most recent update falls within the past quarter |
| **Personal** | The table records your actual practices, not generic recommendations |

**Existence check**: Can someone else read the table and tell what you do for leisure across different time horizons?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **All horizons covered** | From hourly breaks to annual experiences | Count 6 time horizons |
| **All classes represented** | Movement and sports, health, culture and learning, passive rest, and "at least once" experiences | Count 5 practice classes |
| **Actually practiced** | The entries reflect what you do, not what you aspire to do | Cross-check with the Time Budget |
| **Specific enough** | "Swimming, Tue/Thu at 7 a.m." rather than just "sports" | Check for concrete details |
| **Quarterly review** | The table reflects seasonal changes and new interests | Check the last update date |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Matrix table** | Rows show time horizons, columns show practice classes, and cells list specific practices |
| **List by horizon** | Each horizon has a section that lists its practices |
| **Exocortex note** | A structured note with tags for horizon and class |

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

Use a separate section of the table for your personal list of hard pleasures: activities that take effort to start and leave you feeling fulfilled. You might list up to ten. The principles curriculum calls this exercise "10 activities that leave me feeling fulfilled." Easy pleasures include browsing a feed, endless scrolling, and other ways to get quick relief without effort. Other materials distinguish between "quick and creative pleasures" ([D.096](../01-domain-contract/01B-distinctions.md)) or between "passive and active leisure."

The list gives you replacements to choose from. It does not ban easy pleasures. As the principles curriculum puts it (Case Review B1), "Banning does not work. Replacing does." A ban leaves a gap that the easy pleasure fills again. FPF does not directly support this claim. A craving for an easy pleasure is a recurring trigger for [Style Change (PD.METHOD.069)](../03-methods/PD.METHOD.069-style-change.md). Choose a replacement from this section. Record what you did and rate how fulfilled you felt before and after on the same scale from 1 to 5. Also record cravings that do not lead to a replacement. The before-and-after ratings give you feedback. They do not prove a lasting effect.


You choose what goes on the list and make the replacement yourself. The AI Environment can store the list and your records and calculate a weekly total, but it does not choose what you enjoy.

**Items not carried over from Replacing Easy Pleasures with Hard Ones (PD.METHOD.083).** The author has yet to decide where these belong:
- A weekly total of replacements.
- A draft signal: "Uncontrolled scrolling for more than two hours a day on three or more days in a week." The pilot has not confirmed the exact wording.
- A Review criterion: Look at 28 days of records. The criterion is met if the share of cravings that lead to a replacement is lower in the last 7 days than in the first 7. If you also track time, the time spent on easy pleasures must be at least as high in the last 7 days as in the first 7.
- Four pitfalls: "Banning instead of replacing," "Replacing just to tick a box," "Recording only successes," and "Treating a rating as proof."
- The "Rest ↔ effort" Strength: When you are exhausted, a hard pleasure may demand more effort than you can give. In that case, you need rest, not a replacement.
- The boundary with [Attention Control (PD.METHOD.082)](../03-methods/PD.METHOD.082-attention-control.md): That Method addresses distractions during work.
- Typical failures: [PD.FAIL.041 Quick Pleasure Displacement Cycle](../05-failure-modes/PD.FAIL.041-quick-pleasure-displacement-cycle.md) and [PD.FAIL.020 Passive Leisure Default](../05-failure-modes/PD.FAIL.020-passive-leisure-default.md).
- The Distinction [D.066](../01-domain-contract/01B-distinctions.md), "Direct Pleasure ≠ Pleasure from Creating Systems."
- Support from the principles: They do not directly support replacing pleasures. CB.12 offers a weak analogy for making a list in advance. A.3.1.WT and SYSE.46 provide the basis for the Review criterion and the pitfalls.

These items remain only in the retired PD.METHOD.083 text.

---

## Anti-Patterns

| Anti-Pattern | Why It Is a Problem |
|--------------|-----------------|
| Only one class | All leisure is "Netflix," with no practices for movement, culture, or health |
| Only short horizons | The list covers hourly and daily practices but gives you nothing to look forward to at quarterly or annual horizons |
| Aspirational list | The list shows what you want to do, not what you actually do |
| Never updated | The list stays the same for two years even though your interests change |
| Work disguised as leisure | "Educational" practices are actually professional tasks |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.014 Daily Routine](./PD.WP.014-daily-routine.md) | The Daily Routine sets aside time for leisure practices |
| [PD.WP.001 Time Budget](./PD.WP.001-time-budget.md) | The Time Budget shows whether you actually spend time on leisure |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.006 Leisure Organization](../03-methods/PD.METHOD.006-leisure-organization.md)
- Leisure classification: PD.FORM.009 (Leisure Practice Classification)
- Principle: PD.PRINC.011 (Echeloned Leisure)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

> The author confirmed the text on 17 December 2026.

