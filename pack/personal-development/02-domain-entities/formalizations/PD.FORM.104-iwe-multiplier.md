---
created: 2026-05-17
epistemic_stage: formed
id: PD.FORM.104
last_updated: 2026-12-16
related:
  see_also:
  - DP.FM.036
  uses:
  - PD.FORM.065
  - PD.METHOD.001
  - PD.FAIL.002
status: active
subtype: formalization
summary: '"IWE Multiplier: the ratio of budgeted hours for closed Work Products to
  accounted hours over a period. It measures the pilot''s AI leverage."'
type: domain-entity
---

# Formalization: IWE Multiplier

## 1. Definition

The **IWE Multiplier** is the total budgeted hours for Work Products closed during a period divided by the total accounted hours (time at the keyboard) for that period.

```
multiplier = Σ budget_hours(wp_closed in period) / Σ accounted_hours(period)
```

The multiplier is a dimensionless number. For example, 2.0 means that one hour at the keyboard corresponds to two hours of planned work. The default period is one day.

## 2. What the multiplier measures and what it does not

| Measures | Does not measure |
|----------|------------------|
| **AI leverage** — how many times shorter AI tools make the work compared with its planned duration | Result quality |
| The ratio of budgeted hours to actual hours | Usefulness of the work |
| The efficiency of the pilot working with IWE tools | The amount of value delivered to the consumer |

An inflated budget raises the multiplier without improving the work. An underestimated budget lowers the multiplier even when the work is good. Do not use the multiplier on its own as a measure of Mastery.

## 3. What goes into the numerator and denominator

### Numerator: `Σ budget_hours(wp_closed)`
Field: `payload.budget_hours` — the budget estimate at the time the Work Product opens. Do not revise this estimate retroactively.

What counts:
- Work Products that close during the period
- The original budget estimate for each of those Work Products

What does NOT count:
- Open Work Products (work in progress)
- Mid-work budget revisions — use the original estimate instead
- Subtasks that are not formalized as Work Products

### Denominator: `Σ accounted_hours`
Field: `payload.total_seconds / 3600` — hours at the keyboard, as recorded by WakaTime.

What counts: **accounted time** ([D.142](#d142)) — all time at the keyboard, including paid work, personal projects, and self-development. Do not filter by Domain.

What does NOT count: time outside the editor, including meetings, reading, Reflection, and conversations, even when they are work-related.

## 4. Edge cases

| Case | Behavior | Rationale |
|------|----------|-----------|
| `accounted_hours < 0.5h` | `multiplier = null` | The sample is too small for a meaningful result. |
| No `wp_completed` during the period | `multiplier = 0` | A day with no closed Work Products yields a valid zero, not missing data. |
| `wp_completed` exists, but `coding_time` does not | `multiplier = null` | Without accounted time, the multiplier cannot be calculated. |
| Period longer than one day (for example, a rolling 7-day window) | Average the daily multipliers instead of dividing the period totals. | This keeps one unusually large day from skewing the result. |

## 5. Relationship to WakaTime and DP.FM.036

WakaTime is a valid source for **accounted time** (all time at the keyboard). [DP.FM.036](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/05-failure-modes/DP.FM.036-wakatime-coding-time-bias.md) explains why WakaTime is **not** a valid proxy for **invested time** (self-development only). These are separate measures: the IWE Multiplier uses accounted time, while the `bh.inv` indicator (PD.FORM.089) tracks invested time.

## 6. Two sources for the multiplier (automatic and manual)

| Source | Calculation | Strength | Weakness |
|--------|-------------|----------|----------|
| **Automatic** | Applies the formula in §1 to `domain_event` data | Objective and reproducible | Uses only formalized Work Products and WakaTime data. It misses work without a `wp_completed` event. |
| **Manual** | The pilot estimates the multiplier at the end of the day. The `day_close` event carries it in `payload.multiplier`. | Accounts for interrupted Sessions, context, and work that is not formalized | Subjective and dependent on Practitioner State |

**Do not expect the two values to match.** A discrepancy is a signal, not an error:
- Manual > automatic → the automatic calculation misses some work. Consider formalizing it.
- Manual < automatic → the pilot underestimates the multiplier. Check whether perfectionism affects the estimate.

## 7. Using the multiplier to plan Work Product budgets

When estimating the budget for a new Work Product, use the **observed multiplier over the past 7 days** (rolling average), not the target. A target multiplier without supporting observations leads to underestimated budgets.

The pilot's benchmark for 2026 was recorded on 11 May 2026: 2.0x, not 3.0x.

## 8. Distinctions

| Distinction | Why it matters |
|-------------|----------------|
| Multiplier ≠ productivity | Productivity = usefulness/time. Multiplier = budget/time. The budget may not reflect usefulness. |
| Multiplier ≠ speed | Speed = volume of work/time, regardless of the plan. The multiplier uses the plan. |
| Accounted time ≠ invested time | See [D.142](../../01-domain-contract/01B-distinctions.md). WakaTime works for accounted time, not invested time. |
| Multiplier ≠ measure of Mastery | Mastery is a characteristic ([PD.FORM.093](./PD.FORM.093-graduate-characteristics-vs-levers.md)). The multiplier is a raw indicator that informs such characteristics. It does not measure them on its own. |

## 9. Failure modes

- [PD.FAIL.002](../../05-failure-modes/PD.FAIL.002-time-accounting-is-discipline.md) — Time Accounting Confused with Discipline (applies to manual estimates)
- [DP.FM.036](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/05-failure-modes/DP.FM.036-wakatime-coding-time-bias.md) — using WakaTime to measure invested time (the multiplier avoids this error because it uses accounted time)

## 10. Related documents

- [PD.METHOD.001](../../03-methods/PD.METHOD.001-time-accounting.md) — Time Accounting (parent Method and source of recorded hours)
- [PD.FORM.065](./PD.FORM.065-learner-time-budgets.md) — Learner Time Budgets (parallel formalization)
- [DP.SC.041](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.041-mastery-multiplier-indicator.md) — the promise to provide the indicator to consumers

---

> 16 December 2026 — The link to the retired Session Time Accounting Method (PD.METHOD.036) was removed. Time Accounting (PD.METHOD.001) supplies the recorded hours. The multiplier remains an Environment indicator, not a Step the person performs as part of the Method.

