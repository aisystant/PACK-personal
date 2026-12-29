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
summary: 'IWE multiplier: the ratio of budgeted hours for closed work products to
  accounted hours over a period. It measures the pilot''s AI leverage.'
type: domain-entity
---

# Formalization: IWE Multiplier

## 1. Definition

The **IWE multiplier** is the total budgeted hours for work products closed during a period divided by the total accounted hours (hours at the keyboard) for that period.

```
multiplier = Σ budget_hours(wp_closed in period) / Σ accounted_hours(period)
```

The multiplier is dimensionless. For example, 2.0 means that one hour at the keyboard corresponds to two hours in the planned budget. The default period is one day.

## 2. What the multiplier measures and what it does not

| Measures | Does not measure |
|----------|------------------|
| **AI leverage** — how many times shorter the work takes with AI tools than planned | Quality of the result |
| The ratio of budgeted hours to actual hours | Usefulness of the result |
| Efficiency of the pilot working with IWE tools | Amount of value delivered to the consumer |

An inflated budget raises the multiplier without improving the work. An underestimated budget lowers the multiplier even when the work is good. Do not use the multiplier on its own as a mastery metric.

## 3. What goes into the numerator and denominator

### Numerator: `Σ budget_hours(wp_closed)`
Field: `payload.budget_hours` — the budget estimate recorded when the work product opens. Do not revise it retroactively.

Include:
- Work products closed during the period
- The original budget estimate for each work product

Exclude:
- Open work products (work in progress)
- Mid-work budget revisions: use the original estimate instead
- Subtasks that are not formalized as work products

### Denominator: `Σ accounted_hours`
Field: `payload.total_seconds / 3600` — hours at the keyboard (WakaTime).

Include **accounted time** ([D.142](#d142)): all time at the keyboard, including paid work, personal projects, and self-development. Do not filter by domain.

Exclude time outside the editor, including meetings, reading, reflection, and conversations, even when they relate to the work.

## 4. Edge cases

| Case | Behavior | Rationale |
|------|----------|-----------|
| `accounted_hours < 0.5h` | `multiplier = null` | The sample is too small to yield a meaningful result. |
| No `wp_completed` during the period | `multiplier = 0` | A day with no closures yields a valid zero, not missing data. |
| `wp_completed` exists, but `coding_time` does not | `multiplier = null` | Without accounted time, the multiplier cannot be calculated. |
| Period longer than one day (for example, a rolling 7-day window) | Average the daily multipliers rather than dividing the period totals. | This prevents one high-volume day from skewing the result. |

## 5. Relationship to WakaTime and DP.FM.036

WakaTime is a valid source for **accounted time** (all time at the keyboard). [DP.FM.036](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/05-failure-modes/DP.FM.036-wakatime-coding-time-bias.md) notes that WakaTime **is not** a valid proxy for **invested time** (self-development only). The two indicators measure different things: the IWE multiplier measures accounted time, and `bh.inv` (PD.FORM.089) measures invested time.

## 6. Two sources for the multiplier: automatic and manual

| Source | Calculation | Advantage | Limitation |
|--------|-------------|-----------|------------|
| **Automatic** | Applies the formula in §1 to data from `domain_event` | Objective and reproducible | Uses only formalized work products and WakaTime. It misses work without `wp_completed`. |
| **Manual** | The pilot estimates it at Day Close. The `day_close` event carries the estimate in `payload.multiplier`. | Accounts for interrupted sessions, context, and work that has not been formalized | Subjective and depends on the Practitioner State |

**The two values do not need to match.** A discrepancy is a signal, not an error:
- Manual > automatic → Some work is invisible to the automatic calculation. Consider formalizing it.
- Manual < automatic → The pilot may be underestimating the multiplier. Check whether perfectionism is affecting the estimate.

## 7. Using the multiplier to budget work products

When estimating the budget for a new work product, use the **observed multiplier over the last 7 days** (rolling average), not the target. A target that observed results do not support can lead you to underestimate the budget.

On 11 May 2026, the pilot recorded a norm of 2.0× for 2026, not 3.0×.

## 8. Distinctions

| Distinction | Why it matters |
|-------------|----------------|
| Multiplier ≠ productivity | Productivity is benefit divided by time. The multiplier is budget divided by time. The budget may not reflect the benefit. |
| Multiplier ≠ speed | Speed is the amount of work divided by time, regardless of the plan. The multiplier accounts for the plan. |
| Accounted time ≠ invested time | See [D.142](../../01-domain-contract/01B-distinctions.md). WakaTime is suitable for accounted time, not invested time. |
| Multiplier ≠ mastery metric | Mastery is a characteristic ([PD.FORM.093](./PD.FORM.093-graduate-characteristics-vs-levers.md)). The multiplier is a raw indicator that informs characteristics but is not itself a characteristic. |

## 9. Failure modes

- [PD.FAIL.002](../../05-failure-modes/PD.FAIL.002-time-accounting-is-discipline.md) — Time Accounting Confused with Discipline (applies to manual estimates)
- [DP.FM.036](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/05-failure-modes/DP.FM.036-wakatime-coding-time-bias.md) — using WakaTime to measure invested time (the multiplier does not make this mistake because it uses accounted time)

## 10. Related documents

- [PD.METHOD.001](../../03-methods/PD.METHOD.001-time-accounting.md) — Time Accounting (parent method and source of accounted hours)
- [PD.FORM.065](./PD.FORM.065-learner-time-budgets.md) — learner time budgets (parallel formalization)
- [DP.SC.041](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.041-mastery-multiplier-indicator.md) — service promise for consumers of the indicator

---

> 16 December 2026 — The link to the retired Session Time Accounting method (PD.METHOD.036) was removed. Time Accounting (PD.METHOD.001) is the source of accounted hours. The multiplier remains an indicator of the environment, not a step in the person's method.

