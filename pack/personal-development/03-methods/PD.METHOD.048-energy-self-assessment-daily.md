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
summary: A subjective end-of-day energy rating on a 1–5 scale provides a combined
  signal of capacity for work and recovery. The weekly trend in these ratings provides
  a baseline signal for the recovery sublayer of the stage 0 physical layer.
trust:
  F: 3
  G: domain
  R: 0.6
type: method
valid_from: 2026-05-31
---

# [PD.METHOD.048] Daily Energy Self-Assessment

> **The author retired this method on 16 December 2026 and merged it into PD.METHOD.088 Physical Condition Check. The evening energy rating on a 1–5 scale, the weekly comparison with the baseline, and the separate single-day signal for a rating of 1 are now steps in PD.METHOD.088. Morning self-assessment remains part of PD.METHOD.022 State Management. Record sleep quality in the morning entry for PD.METHOD.080 Sleep Regime Keeping.** The text below remains unchanged as a historical record.

## Description

**Daily Energy Self-Assessment** uses a subjective rating of end-of-day energy on a 1–5 scale as a combined signal of capacity for work and recovery (the recovery sublayer of the stage 0 physical layer, [PD.FORM.138 §2 No. 4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The method produces one data point per day on a 1–5 scale. The weekly trend in these ratings provides a baseline signal for the recovery sublayer.

The method is a minimal viable proxy for biometric measures of recovery (HRV, ECG, and sleep stages). More accurate proxies require wearable devices and validation (PD.FORM.138 §9, item 3).

---

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Subjective ratings ↔ need for a comparable signal | Each practitioner calibrates the scale individually (see **Subjectivity** under **Constraints and applicability**). The weekly average still serves as a comparable baseline signal (see **Baseline metric**). |
| Minimal viable proxy ↔ accuracy of biometric measures (HRV/ECG) | The method uses a low-cost subjective proxy rather than wearable metrics (see **Description**). This makes it more accessible but reduces the accuracy of the recovery signal. |
| Avoiding gaming ↔ wanting to see improvement | The method explicitly prohibits trying to “improve” the numbers (see **Avoid gaming**). The natural desire to see the rating rise competes with the need to record it honestly. |

---

## Input

| Input | Description | Source |
|------|----------|----------|
| Practitioner State at the end of the day | How much energy the practitioner feels and how ready they feel to start another activity | The practitioner's own assessment |

---

## Output

| Output | Description |
|-------|----------|
| Entry `{date, energy: 1-5}` | A data point in Day Close (the new “energy 1–5” field) |
| Weekly average | Average rating over 7 days |
| Baseline status signal | OK / drop in the recovery sublayer |

---

## 1–5 scale

| Rating | How the practitioner describes their state |
|----------|---------------------------------------------|
| **1** | Completely exhausted. I want to lie down. I cannot take on any more effort. |
| **2** | Very tired. I have just enough energy to finish what I am doing. I need time to recover tomorrow. |
| **3** | Normally tired after a workday. I have enough energy for a light Daily development slot. |
| **4** | I feel good and have enough energy for more work. I want to keep going. |
| **5** | I have plenty of energy and feel driven to do more. I feel like I could work for another hour. |

**Baseline sufficiency:** The weekly average is at least 3.

---

## Baseline metric

| Measure | Universal baseline (PD.FORM.138) | Individual calibration |
|----------|-----------------------------------|---------------------------|
| Weekly average energy rating | At least 3 out of 5 | Four-week average minus 0.5 (lower bound) |
| Lowest single rating | At least 2 out of 5 | Fixed minimum; no individual calibration |

**Baseline, not optimum:** The baseline is the level of recovery at which the practitioner can function adequately. It is not the optimum. A consistent rating of 5 out of 5 may indicate euphoria or overstimulation (PD.STATE.004 Overexertion).

---

## Trigger for a drop

| Condition | Action |
|---------|----------|
| Energy below 3 for two consecutive days | [PD.ROLE.006](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md) signals a drop in the recovery sublayer. |
| Energy at 1 on a single day | Signal a drop. A single rating of 1 is a serious signal. Do not wait for a second day. |
| Drop lasts more than 7 days | Flag it as out of scope. Recommend checking sleep, nutrition, and physical condition, and consulting a specialist if needed. |

**Action when energy drops:** On the next day, prioritize leisure over the Daily development slot ([PD.FORM.138 §4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md); see [PD.METHOD.006 Leisure Organization](PD.METHOD.006-leisure-organization.md)).

---

## Boundaries with other methods

| Method | Boundary |
|-------|---------|
| [PD.METHOD.012 Day Rhythm](PD.METHOD.012-day-rhythm.md) | METHOD.012 structures the day into Opening, Work, and Closing. METHOD.048 records energy at the end of the day, around Day Close. The Day Close description in METHOD.012 does not include the rating. |
| [PD.STATE.008 Productive States Scale](../02-domain-entities/states/PD.STATE.008-productive-states-scale.md) | STATE.008 uses a six-level scale (0–5) to assess productive state and manage workload. METHOD.048 measures energy as a recovery signal. How the scales overlap remains an open question (PD.FORM.138 §9). |
| Psychological interpretation of low energy | METHOD.048 measures energy. Any subsequent interpretation in terms of depression, burnout, or anxiety is for a psychologist or psychiatrist. |
| HRV / ECG / sleep stage monitoring | METHOD.048 is a minimal viable proxy. Biometric measures are a more accurate proxy but require a wearable device and validation. |

---

## Constraints and applicability

| Constraint | Description |
|------------|----------|
| **Subjectivity** | The method is subjective. The practitioner's internal calibration matters more than the precision of the scale. |
| **Latency** | Rate energy retrospectively in Day Close, not during the day. |
| **Avoid gaming** | Do not try to “improve” the numbers. This is a measurement, not a KPI. Understating or overstating the rating makes the signal unreliable. |
| **Calibration period** | Use the first two weeks to establish your own norm. Recalculate the baseline once a month. |

### When to use it
- When you enter the Personal Development (LR) program, start establishing your baseline.
- While you participate in the program, record a rating every day in Day Close.

### When not to use it
- Do not use the baseline during the first two weeks of the program. There is not enough data yet. Reduce your workload by default.
- If you have a diagnosed mood disorder, continue recording ratings, but leave their interpretation and the recovery plan to a specialist.

---

## Bias-Annotation (tentative)

This card is a draft. Practice has not yet calibrated it.

_(Optional) Where the practitioner's attention tends to drift. Failure Modes describe what can go wrong. This section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Evening ratings run high on “normal” days | Despite the explicit instruction not to game the rating (see **Avoid gaming**), the practitioner focuses on keeping a “good” number and unintentionally rates energy too high on days when the workload seems acceptable on paper. |
| The two-day rule overshadows a single rating of 1 | The method treats a single rating of 1 as a serious signal in its own right (see **Trigger for a drop**). The practitioner tends to wait for two consecutive days, as in other cases, and underestimates the urgency of the single-day signal. |

---

## Relationships

- **produces:** a baseline signal for the recovery sublayer (PD.FORM.138 §2)
- **requires_role:** [PD.ROLE.006 Body as First System](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md)
- **see_also:** [PD.METHOD.012 Day Rhythm](PD.METHOD.012-day-rhythm.md) — record energy around Day Close; the Day Close description does not include the rating
- **see_also:** [PD.STATE.008 Productive States Scale](../02-domain-entities/states/PD.STATE.008-productive-states-scale.md) — a related scale; how to integrate the two remains an open question
- **implementation_guide:** [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — a practical guide to the physical layer

---

> 23 July 2026 — The card moved to the expanded format with Forces and Bias-Annotation. Format template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the method and merged it into PD.METHOD.088.
> 16 December 2026 — The notice was updated to say that sleep quality is recorded in the morning entry for PD.METHOD.080.
> 17 December 2026 — The author approved the text, and the remaining notices that marked it as agent-written were removed.

