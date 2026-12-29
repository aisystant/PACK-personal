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

> **The author retired this method on 16 December 2026 and merged it into PD.METHOD.088 Physical Condition Check. Daily sleep logging remains in PD.METHOD.080 Sleep Regime Keeping. PD.METHOD.088 covers calculating a personal sleep baseline (the greater of the average minus a margin and the general lower threshold), comparing sleep against it weekly, and responding to a drop below it. The program has no physical entry requirement. The check takes place in phase S2, topic 5.** The text below remains unchanged as a historical record.

## Description

**Setting a Sleep Baseline** determines the individual sufficiency threshold for the sleep sublayer of the stage 0 physical layer ([PD.FORM.138 §2 no. 1](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The method produces a baseline for detecting a drop in the sleep sublayer. A drop triggers a pause in daily development slots ([PD.FORM.138 §4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The method is a specialization of [PD.METHOD.001 Time Accounting](PD.METHOD.001-time-accounting.md) for logging sleep.

---

## Forces

_(Optional) The competing pressures that the method balances._

| Force | Tension |
|-------|---------|
| Biometric accuracy ↔ accessibility without a wearable | The method assumes 14 days of Pillow data (§ “Input”). Without a wearable, a less accurate manual estimate of bedtime and wake time is acceptable (§ “Wearable dependency”). Ease of entry competes with measurement accuracy. |
| Baseline stability ↔ sensitivity to changes in routine | Monthly recalculation keeps the threshold stable (§ “Calibration period”). A change in routine, such as a move or a new job, calls for an extra recalculation. Otherwise, the stable threshold no longer reflects the person's routine. |
| Sufficiency threshold ↔ temptation to optimize | The method explicitly sets a baseline, not an optimum (§ “Baseline metric”). Eight hours of sleep with REM phases may serve as a benchmark, but the method sets a more modest threshold: enough sleep for the person to function adequately. |

---

## Input

| Input | Description | Source |
|------|----------|----------|
| 14 days of sleep data | Nighttime sleep duration (hours) and subjective quality (1–5) | Pillow (iOS app), with manual transfer to Day Close |
| “Energy” field from Day Close | Indirect indicator of sleep quality | Day Close (energy field, 1–5) |

---

## Output

| Output | Description |
|-------|----------|
| Sleep duration baseline | Average sleep duration over 14 days (hours) |
| Sleep quality baseline | Average subjective sleep quality over 14 days (1–5) |
| Record in `learning.physical_layer_baseline` | Structure: `{slot: "sleep", duration_h: float, quality_avg: float, calculated_at: timestamp}` |

---

## Baseline metric (sufficiency, not optimum)

| Parameter | Universal baseline (PD.FORM.138) | Individual calibration |
|----------|-----------------------------------|---------------------------|
| Sleep duration | ≥7 hours | 14-day average − 0.5 hours (lower limit of the normal range) |
| Sleep quality | ≥3 out of 5 | 14-day average − 1 (lower limit) |

**“Baseline, not optimum” rule:** The baseline is a sufficiency threshold: the person can function adequately. It is not an optimal sleep target (8.5 hours plus REM phases). Calibrating an optimal target is the responsibility of a coach or sleep specialist and is outside the scope of the pack.

---

## Trigger for a drop below baseline

| Condition | Action |
|---------|----------|
| Duration < baseline for 2 consecutive nights | [PD.ROLE.006](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md) signals a drop in the sleep sublayer |
| Quality < baseline for 2 consecutive nights | Signal a drop in the sleep sublayer |
| Duration < baseline for >7 days | Flag as “out of scope” and recommend consulting a specialist |

---

## Boundaries with other methods

| Method | Boundary |
|-------|---------|
| [PD.METHOD.001 Time Accounting](PD.METHOD.001-time-accounting.md) | METHOD.001 accounts for time across all activities. METHOD.046 specializes in logging sleep. |
| [PD.METHOD.020 Checking the Hygiene Minimum](PD.METHOD.020-hygienic-minimum.md) | METHOD.020 checks the hygiene minimum for development within the Personal Development (LR) program (stage 1 onward). METHOD.046 measures a stage 0 prerequisite. |
| Methods used by a sleep specialist or sleep coach | METHOD.046 measures sleep. A specialist recommends ways to improve sleep, such as CBT-I or sleep hygiene protocols. |

---

## Constraints and applicability

| Constraint | Description |
|------------|----------|
| **Granularity** | Logging naps is optional. Nighttime sleep is the primary measure. |
| **Wearable dependency** | Pillow is more accurate than a manual estimate. Without Pillow, manually estimating bedtime and wake time is acceptable. |
| **Latency sensitivity** | A morning quality rating is more accurate than an evening rating. Record it within 2 hours of waking. |
| **Calibration period** | Recalculate the baseline once a month using a new 14-day window. A single drop does not shift the baseline. |

### When it applies
- On entry to the Personal Development (LR) program, to establish the initial baseline.
- Once a month during the program, to recalculate the baseline.
- When your routine changes, such as after a move, a new job, or the birth of a child. Recalculate without waiting for the monthly update.

### When it does not apply
- If you have a diagnosed sleep disorder, continue measuring sleep, but have a specialist calibrate the baseline instead of using this method.
- During the first 2 weeks of the program, there is not enough data yet. Use downshift mode by default.

---

## Bias-Annotation (tentative)

Tentative: This card is a draft. Practice has not yet validated it.

_(Optional) Where the practitioner's attention tends to drift. “Failure Modes” describes what can go wrong. This section describes where attention shifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Convenience of manual entry outweighs accuracy | Without Pillow, it is easier to enter estimated bedtime and wake time in the evening. The method calls for a morning assessment within 2 hours of waking (§ “Latency sensitivity”). Attention shifts from recording at the right time to logging when it is convenient. |
| A drop below baseline seems to call for intervention | The method is a specialization of Time Accounting and only records what happened. After 2 consecutive nights below baseline, the practitioner tends to try to “fix” sleep immediately, overlooking the distinction between measurement and intervention. |

---

## Links

- **produces:** baseline value for the sleep sublayer in PD.FORM.138 §2
- **requires_role:** [PD.ROLE.006 Body as First System](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md)
- **see_also:** [PD.PRINC.034 Evening Alarm](../01-domain-contract/01C-principles/PD.PRINC.034.md) (if the file exists) — the principle that the daily routine starts with falling asleep
- **see_also:** [PD.FORM.073 Chronotype Synchrony Effect](../02-domain-entities/formalizations/PD.FORM.073-chronotype-synchrony.md) (if the file exists) — individual differences in chronotype affect the baseline
- **implementation_guide:** [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — a practical guide to the physical layer

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the method and merged it into PD.METHOD.088.

