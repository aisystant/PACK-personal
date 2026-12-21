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

# [PD.METHOD.046] Sleep Baseline (Physical Layer Stage 0)

> **The pack author retired this Method on 16 December 2026 and merged it into PD.METHOD.088 Physical Condition Check. Daily sleep logging remains in PD.METHOD.080 Sleep Regime Keeping. PD.METHOD.088 now covers calculating a personal sleep baseline (the greater of the average minus a margin and the universal minimum), comparing sleep against that baseline each week, and responding to a drop. The program has no physical entry requirement. The check takes place in stage S2, topic 5.** The text below is preserved as a historical record.

## Description

**Sleep Baseline (Physical Layer Stage 0)** defines a procedure for determining an individual saneness threshold for the sleep sublayer ([PD.FORM.138 §2 no. 1](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The Method produces a baseline for detecting a drop in the sleep sublayer. A drop triggers a pause in self-development slots ([PD.FORM.138 §4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The Method specializes [PD.METHOD.001 Time Accounting](PD.METHOD.001-time-accounting.md) for logging sleep.

---

## Forces

_(Optional) What competing pressures the Method balances._

| Force | Tension |
|-------|---------|
| Biometric accuracy ↔ accessibility without a wearable | The Method expects 14 days of Pillow data (see “Input”). Without a device, it accepts less accurate manual estimates of bedtime and wake time (see “Wearable dependency”). Ease of entry comes at the cost of signal accuracy. |
| Baseline stability ↔ sensitivity to routine changes | Monthly recalculation keeps the baseline stable (see “Calibration period”). A change in routine, such as a move or a new job, requires an extra recalculation. Otherwise, the threshold no longer reflects current conditions. |
| Saneness threshold ↔ temptation to optimize | The Method sets a baseline, not an optimum (see “Baseline Metric”). An eight-hour sleep target that includes REM stages competes with the Method's more modest threshold: the body functions well enough. |

---

## Input

| Input | Description | Source |
|-------|-------------|--------|
| 14 days of sleep data | Nighttime sleep duration (hours) and subjective sleep quality (1–5) | Pillow (iOS app), manually transferred to Day Close |
| “Energy” field in Day Close | Indirect indicator of sleep quality | Day Close (energy field, 1–5) |

---

## Output

| Output | Description |
|--------|-------------|
| Sleep duration baseline | Average sleep duration over 14 days (hours) |
| Sleep quality baseline | Average subjective sleep quality over 14 days (1–5) |
| Record in `learning.physical_layer_baseline` | Structure: `{slot: "sleep", duration_h: float, quality_avg: float, calculated_at: timestamp}` |

---

## Baseline Metric (Saneness, Not an Optimum)

| Parameter | Universal baseline (PD.FORM.138) | Individual calibration |
|-----------|-----------------------------------|------------------------|
| Sleep duration | ≥7 h | 14-day average − 0.5 h (lower limit of the normal range) |
| Sleep quality | ≥3 out of 5 | 14-day average − 1 (lower limit) |

**“Baseline, not an optimum” rule:** The baseline is a saneness threshold: the body functions well enough. It is not a target for optimal sleep (8.5 h plus REM stages). A sleep coach or sleep medicine specialist handles calibration for optimal sleep. That work is downstream and outside the Pack.

---

## Trigger for a Drop

| Condition | Action |
|-----------|--------|
| Duration < baseline for 2 consecutive nights | [PD.ROLE.006](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md) signals a drop in the sleep sublayer |
| Quality < baseline for 2 consecutive nights | Signal a drop in the sleep sublayer |
| Duration < baseline for >7 days | Signal that the issue is out of scope and recommend consulting a specialist |

---

## Boundary with Other Methods

| Method | Boundary |
|--------|----------|
| [PD.METHOD.001 Time Accounting](PD.METHOD.001-time-accounting.md) | METHOD.001 tracks time across all activities. METHOD.046 specializes in logging sleep. |
| [PD.METHOD.020 Checking the Hygiene Minimum](PD.METHOD.020-hygienic-minimum.md) | METHOD.020 covers the Hygiene Minimum of Development within the Personal Development Program (stage 1 and later). METHOD.046 measures a stage 0 precondition. |
| Sleep medicine or sleep coaching methods | METHOD.046 measures sleep. A specialist handles downstream recommendations for improving sleep, such as CBT-I and sleep hygiene protocols. |

---

## Constraints and Applicability

| Constraint | Description |
|------------|-------------|
| **Granularity** | Logging naps is optional. Nighttime sleep is the primary measure. |
| **Wearable dependency** | Pillow is more accurate than manual estimates. Without Pillow, manual estimates of bedtime and wake time are acceptable. |
| **Latency sensitivity** | A morning quality rating is more accurate than an evening rating. Record it within 2 hours of waking. |
| **Calibration period** | Recalculate the baseline monthly using a new 14-day window. A single drop does not shift the baseline. |

### When It Applies
- At entry to the Personal Development Program, to establish the initial baseline.
- Once a month during the program, to recalculate the baseline.
- When a routine changes, such as a move, a new job, or the birth of a child, to recalculate the baseline ahead of schedule.

### When It Does Not Apply
- With a diagnosed sleep disorder, continue measuring sleep, but have a specialist calibrate the baseline instead of using this Method.
- In the first 2 weeks of the program, there is not yet enough data. Use downshift mode by default.

---

## Bias-Annotation (tentative)

Tentative: The card is a draft. Practice has not yet calibrated it.

_(Optional) Where the Practitioner's attention tends to drift. This section does not duplicate “Failure Modes.” That section describes what goes wrong; this one describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Convenience of manual entry outweighs accuracy | Without Pillow, it is easier to enter estimated bedtime and wake time in the evening. The Method calls for a morning rating within 2 hours of waking (see “Latency sensitivity”). Attention shifts from recording promptly to recording when convenient. |
| A drop looks like a reason to intervene | The Method specializes Time Accounting and records what happens. After 2 consecutive nights below baseline, the Practitioner may try to “fix” sleep immediately and overlook the Distinction between measurement and intervention. |

---

## Links

- **produces:** baseline for the sleep sublayer in PD.FORM.138 §2
- **requires_role:** [PD.ROLE.006 Body as First System (Carrier of Personal Development Program)](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md)
- **see_also:** [PD.PRINC.034 Evening Alarm](../01-domain-contract/01C-principles/PD.PRINC.034.md) (if the file exists) — the principle that the daily routine starts with falling asleep
- **see_also:** [PD.FORM.073 Chronotype Synchrony Effect](../02-domain-entities/formalizations/PD.FORM.073-chronotype-synchrony.md) (if the file exists) — individual differences in chronotype affect the baseline
- **implementation_guide:** [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — practical guide to the physical layer

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired the Method and merged it into PD.METHOD.088.

