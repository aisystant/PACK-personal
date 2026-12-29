---
domain: personal-development
epistemic_stage: hypothesis
id: PD.METHOD.046
last_updated: 2026-12-16
name_en: Sleep Baseline (Physical Layer Stage 0)
related:
  requires_role:
  - PD.ROLE.006
  see_also:
  - PD.PRINC.034
  - PD.FORM.073
  uses:
  - PD.FORM.138
  - PD.METHOD.001
s2r_families:
- F5
status: deprecated
trust:
  F: 3
  G: domain
  R: 0.6
type: method
valid_from: 2026-05-31
---

# [PD.METHOD.046] Setting a Sleep Baseline

> **The pack author retired this method on 16 December 2026 and merged it into PD.METHOD.088 Physical Condition Check. Daily sleep logging remains in PD.METHOD.080 Sleep Regime Keeping. PD.METHOD.088 covers how to calculate your sleep baseline (the higher of your average minus a margin and the universal lower limit), compare your sleep with that baseline each week, and respond to a drop. The program has no physical entry requirement. The check takes place in phase S2, topic 5.** The text below remains unchanged for historical reference.

## Description

**Setting a Sleep Baseline** is a method for determining an individual sufficiency threshold for the sleep sublayer of the stage 0 physical layer ([PD.FORM.138 §2 item 1](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The method produces a baseline for detecting a drop in the sleep sublayer. A drop triggers a pause in daily development slots ([PD.FORM.138 §4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The method adapts [PD.METHOD.001 Time Accounting](PD.METHOD.001-time-accounting.md) to record when you sleep.

---

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Biometric accuracy ↔ access without a wearable | The method calls for 14 days of Pillow data (see “Input”). If you do not have a wearable, you can use less precise estimates of when you went to bed and got up (see “Wearable dependency”). Easier access comes at the cost of measurement accuracy. |
| Baseline stability ↔ sensitivity to changes in routine | Monthly recalculation keeps the baseline stable (see “Calibration period”). A change in routine, such as a move or a new job, calls for an extra recalculation. Otherwise, the stable threshold no longer reflects your routine. |
| Sufficiency threshold ↔ temptation to optimize | The method sets a baseline, not an optimum (see “Baseline Metric”). An eight-hour sleep target with REM phases can distract from the more modest threshold: the body functions well enough. |

---

## Input

| Input | Description | Source |
|------|----------|----------|
| 14 days of sleep data | Nighttime sleep duration in hours and subjective sleep quality (1–5) | Pillow (iOS app), copied manually into Day Close |
| Energy field from Day Close | Indirect indicator of sleep quality | Day Close (energy field, 1–5) |

---

## Output

| Output | Description |
|-------|----------|
| Sleep duration baseline | Average sleep duration over 14 days, in hours |
| Sleep quality baseline | Average subjective sleep quality over 14 days (1–5) |
| Record in `learning.physical_layer_baseline` | Structure: `{slot: "sleep", duration_h: float, quality_avg: float, calculated_at: timestamp}` |

---

## Baseline Metric (Sufficiency, Not the Optimum)

| Parameter | Universal baseline (PD.FORM.138) | Individual calibration |
|----------|-----------------------------------|---------------------------|
| Sleep duration | ≥7 hours | 14-day average minus 0.5 hours (lower limit of the normal range) |
| Sleep quality | ≥3 out of 5 | 14-day average minus 1 (lower limit) |

**Baseline, not the optimum:** The baseline is a sufficiency threshold: the body functions well enough. It does not define optimal sleep (8.5 hours plus REM phases). A coach or sleep specialist handles calibration for optimal sleep. That work comes later and is outside the pack's scope.

---

## Trigger for a Drop Below Baseline

| Condition | Action |
|---------|----------|
| Sleep duration falls below baseline for 2 consecutive nights | [PD.ROLE.006](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md) flags a drop in the sleep sublayer. |
| Sleep quality falls below baseline for 2 consecutive nights | Flag a drop in the sleep sublayer. |
| Sleep duration stays below baseline for more than 7 days | Flag the issue as outside the method's scope and recommend consulting a specialist. |

---

## Boundaries with Other Methods

| Method | Boundary |
|-------|---------|
| [PD.METHOD.001 Time Accounting](PD.METHOD.001-time-accounting.md) | METHOD.001 accounts for time across all activities. METHOD.046 adapts it to record when you sleep. |
| [PD.METHOD.020 Checking the Hygiene Minimum](PD.METHOD.020-hygienic-minimum.md) | METHOD.020 checks the hygiene minimum for development within the Personal Development (LR) program, from stage 1 onward. METHOD.046 measures a stage 0 precondition. |
| Methods used by sleep specialists or sleep coaches | METHOD.046 measures sleep. A specialist recommends ways to improve it, such as CBT-I or sleep hygiene protocols, as a follow-up. |

---

## Constraints and Applicability

| Constraint | Description |
|------------|----------|
| **Granularity** | Logging daytime naps is optional. Nighttime sleep is the main indicator. |
| **Wearable dependency** | Pillow provides more accurate data than manual estimates. If you do not use Pillow, you can estimate when you went to bed and got up. |
| **Latency sensitivity** | A morning sleep quality rating is more accurate than an evening rating. Record it within 2 hours of waking. |
| **Calibration period** | Recalculate the baseline once a month using the latest 14 days of data. A single drop does not shift the baseline. |

### When to Use It
- When you enter the LR program, to establish a starting baseline.
- Once a month during the program, to recalculate the baseline.
- When your routine changes, such as after a move, a new job, or the birth of a child. Recalculate without waiting for the next monthly check.

### When Not to Use It
- If you have a diagnosed sleep disorder, keep measuring sleep but have a specialist calibrate your baseline.
- During the first 2 weeks of the program, there is not yet enough data. Use downshift mode by default.

---

## Bias-Annotation (tentative)

This card is a draft. Practice has not yet calibrated it.

_(Optional) Where the practitioner's attention tends to drift. “Failure Modes” covers what can go wrong. This section covers where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| Convenience of manual entry outweighs accuracy | Without Pillow, it is easier to enter estimated bedtimes and wake times in the evening. The method calls for a morning rating within 2 hours of waking (see “Latency sensitivity”). Attention shifts from recording at the right time to recording when convenient. |
| A drop seems to call for intervention | This adaptation of Time Accounting records what happens. After 2 nights below baseline, the practitioner may try to “fix” sleep immediately and lose sight of the distinction between measurement and intervention. |

---

## Links

- **produces:** baseline value for the sleep sublayer in PD.FORM.138 §2
- **requires_role:** [PD.ROLE.006 Body as First System](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md)
- **see_also:** [PD.PRINC.034 Evening Alarm](../01-domain-contract/01C-principles/PD.PRINC.034.md) (if the file exists) — the principle that the daily routine starts with falling asleep
- **see_also:** [PD.FORM.073 Chronotype Synchrony Effect](../02-domain-entities/formalizations/PD.FORM.073-chronotype-synchrony.md) (if the file exists) — individual differences in chronotype affect the baseline
- **implementation_guide:** [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — practical guide to the physical layer

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired this method and merged it into PD.METHOD.088.

