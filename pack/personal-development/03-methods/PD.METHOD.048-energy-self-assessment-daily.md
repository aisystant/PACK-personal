---
domain: personal-development
epistemic_stage: hypothesis
id: PD.METHOD.048
last_updated: 2026-12-16
name_en: Energy Self-Assessment Daily (Physical Layer Stage 0)
related:
  requires_role:
  - PD.ROLE.006
  see_also:
  - PD.METHOD.012
  - PD.STATE.008
  uses:
  - PD.FORM.138
  - PD.FORM.038
s2r_families:
- F5
status: deprecated
summary: Subjective end-of-day energy rating on a 1–5 scale as a combined signal of
  capacity for work and recovery; the weekly trend provides a baseline signal for
  the recovery sublayer of Physical Layer Stage 0
trust:
  F: 3
  G: domain
  R: 0.6
type: method
valid_from: 2026-05-31
---

# [PD.METHOD.048] Energy Self-Assessment Daily (Physical Layer Stage 0)

> **On 16 December 2026, the author retired this method and merged it into PD.METHOD.088 Physical Condition Check. The evening energy rating on a 1–5 scale, the weekly comparison against the baseline, and the separate single-day signal (an energy rating of 1) are now steps in PD.METHOD.088. Morning self-assessment remains part of PD.METHOD.022 State Management. The morning entry for PD.METHOD.080 Sleep Regime Keeping records sleep quality.** The text below remains unchanged as a historical record.

## Description

**Energy Self-Assessment Daily (Physical Layer Stage 0)** uses a subjective end-of-day energy rating on a 1–5 scale as a combined signal of capacity for work and recovery (the recovery sublayer of Physical Layer Stage 0; see [PD.FORM.138 §2, item 4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The method produces one data point each day on a 1–5 scale. The weekly trend in these ratings provides a baseline signal for the recovery sublayer.

The method serves as a minimal viable proxy for biometric measures of recovery (HRV, ECG, and sleep stages). More accurate proxies require wearable devices and validation (PD.FORM.138 §9, item 3).

---

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Subjective rating ↔ need for a comparable signal | Each pilot calibrates the scale individually (see “Constraints and Applicability”: “The pilot's internal calibration matters more than the precision of the scale”). The method uses the weekly average as a comparable baseline signal (see “Baseline Metric”). |
| Minimal viable proxy ↔ biometric accuracy (HRV/ECG) | The method deliberately uses a low-cost subjective proxy instead of metrics from a wearable device (see “Description”). This makes the method more accessible but the recovery signal less precise. |
| Avoiding gaming ↔ wanting to see improvement | The method explicitly prohibits “improving” the numbers (see “Avoid gaming”). The natural desire to see the rating rise conflicts with the requirement to record it honestly. |

---

## Input

| Input | Description | Source |
|------|----------|----------|
| End-of-day Practitioner State | Subjective sense of energy and readiness to take on another activity | The pilot's own assessment |

---

## Output

| Output | Description |
|-------|----------|
| `{date, energy: 1-5}` entry | Data point in Day Close (new “energy 1–5” field) |
| Weekly average | Average over 7 days |
| Baseline status signal | OK / decline for the recovery sublayer |

---

## 1–5 Scale

| Rating | State description (as interpreted by the pilot) |
|----------|---------------------------------------------|
| **1** | Completely exhausted and ready to lie down. Cannot take on any additional load. |
| **2** | Very tired, with just enough energy to finish the current task. Need time to recover tomorrow. |
| **3** | Normally tired after a workday. Have enough energy for a light self-development slot. |
| **4** | Feel good and have enough energy for more work. Want to keep going. |
| **5** | High energy and eager to do more. Feel like “I could work for another hour.” |

**Baseline saneness:** weekly average ≥ 3.

---

## Baseline Metric

| Parameter | Universal baseline (PD.FORM.138) | Individual calibration |
|----------|-----------------------------------|---------------------------|
| Weekly average energy rating | ≥ 3 out of 5 | 4-week average minus 0.5 (lower bound) |
| Lowest single rating | ≥ 2 out of 5 | No individual calibration (fixed floor) |

**“Baseline, not optimum” rule:** The baseline is the level of recovery at which the body meets the saneness threshold. It is not the optimum. A constant 5/5 may indicate euphoria or overstimulation (PD.STATE.004 “Overexertion”).

---

## Decline Trigger

| Condition | Action |
|---------|----------|
| Energy rating < 3 for two consecutive days | [PD.ROLE.006](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md) signals a decline in the recovery sublayer. |
| Energy rating = 1 on a single day | Signal a decline. A single rating of 1 is a serious signal; do not wait for a second day. |
| Decline lasts more than 7 days | Flag the decline as out of scope. Recommend checking sleep, nutrition, and physical condition, and consulting a specialist if needed. |

**Action when energy declines:** Prioritize leisure over the next day's self-development slot ([PD.FORM.138 §4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md); see [PD.METHOD.006 Leisure Organization](PD.METHOD.006-leisure-organization.md)).

---

## Boundaries with Other Methods

| Method | Boundary |
|-------|---------|
| [PD.METHOD.012 Day Rhythm](PD.METHOD.012-day-rhythm.md) | METHOD.012 structures the day (Opening — Work — Closing). METHOD.048 records energy at the end of the day, alongside Day Close. The Day Close description in METHOD.012 does not include this rating. |
| [PD.STATE.008 Productive States Scale](../02-domain-entities/states/PD.STATE.008-productive-states-scale.md) | STATE.008 uses a six-level scale (0–5) to manage workload. METHOD.048 measures energy as a recovery signal. How the scales overlap remains an open question (PD.FORM.138 §9). |
| Psychological interpretation of low energy | METHOD.048 measures energy. A psychologist or psychiatrist interprets possible causes such as depression, burnout, or anxiety. |
| HRV / ECG / sleep stage monitoring | METHOD.048 provides a minimal viable proxy. Biometric measures are more accurate proxies and require a wearable device and validation. |

---

## Constraints and Applicability

| Constraint | Description |
|------------|----------|
| **Subjectivity** | The method is subjective by design. The pilot's internal calibration matters more than the precision of the scale. |
| **Latency** | Rate energy during Day Close, not during the day. The rating records the state retrospectively. |
| **Avoid gaming** | Do not try to “improve” the numbers. The rating is a measurement, not a KPI. Rating energy too low or too high distorts the signal. |
| **Calibration period** | Use the first 2 weeks to establish what is normal for you. Recalculate the baseline once a month. |

### When It Applies
- When entering the Personal Development Program, to establish a starting baseline.
- Throughout the program, as a daily rating in Day Close.

### When It Does Not Apply
- Do not apply the baseline during the first 2 weeks of the program. There is not enough data yet. Reduce the workload by default.
- If you have a diagnosed mood disorder, continue recording the rating, but leave interpretation and recovery planning to a specialist.

---

## Bias-Annotation (tentative)

Tentative — the card is a Draft, and practice has not yet calibrated it.

_(Optional) Where the Practitioner's attention tends to drift. “Failure Modes” covers what goes wrong; this section covers where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Pilots rate evening energy too high on “normal” days | Despite the explicit rule against gaming (see “Avoid gaming”), pilots focus on keeping a “good” number. They may rate their energy too high without realizing it on days when the workload looks acceptable on paper. |
| The two-day rule overshadows a single rating of 1 | The method treats one day with an energy rating of 1 as a serious signal on its own (see “Decline Trigger”). Practitioners tend to wait for two consecutive days, as they do for other ratings, and underestimate the urgency of a single rating of 1. |

---

## Relationships

- **produces:** baseline signal for the recovery sublayer (PD.FORM.138 §2)
- **requires_role:** [PD.ROLE.006 Body as First System (Carrier of Personal Development Program)](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md)
- **see_also:** [PD.METHOD.012 Day Rhythm](PD.METHOD.012-day-rhythm.md) — record the energy rating alongside Day Close; the Day Close description itself does not include the rating
- **see_also:** [PD.STATE.008 Productive States Scale](../02-domain-entities/states/PD.STATE.008-productive-states-scale.md) — related scale; how to integrate the two scales remains an open question
- **implementation_guide:** [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — operational guide to the physical layer

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Reference template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the method and merged it into PD.METHOD.088.
> 16 December 2026 — The notice clarified that the morning entry for PD.METHOD.080 records sleep quality.
> 17 December 2026 — The author approved the text.

