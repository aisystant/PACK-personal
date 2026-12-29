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
summary: Subjective end-of-day energy rating on a scale of 1–5 as a combined signal
  of capacity for work and recovery. The weekly trend is a baseline signal for the
  recovery sublayer of the stage 0 physical layer.
trust:
  F: 3
  G: domain
  R: 0.6
type: method
valid_from: 2026-05-31
---

# [PD.METHOD.048] Daily Energy Self-Assessment

> **The author retired this method on 16 December 2026 and merged it into PD.METHOD.088 Physical Condition Check. The evening energy rating of 1–5, the weekly comparison with the baseline, and the separate single-day signal (an energy rating of 1) are now steps in PD.METHOD.088. Morning self-assessment remains in PD.METHOD.022 State Management. Record sleep quality in the morning entry for PD.METHOD.080 Sleep Regime Keeping.** The text below remains unchanged as a historical record.

## Description

**Daily Energy Self-Assessment** is a method for rating your energy at the end of the day on a scale of 1–5. The rating acts as a combined signal of capacity for work and recovery (the recovery sublayer of the stage 0 physical layer, [PD.FORM.138 §2, item 4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

The method produces one data point per day on a scale of 1–5. The weekly trend in these points serves as a baseline signal for the recovery sublayer.

The method is a minimum viable proxy for biometric measures of recovery (HRV, ECG, and sleep stages). More accurate proxies require wearable devices and validation (PD.FORM.138 §9, item 3).

---

## Forces

_(Optional) The competing pressures that the method balances._

| Force | Tension |
|-------|---------|
| Subjective rating ↔ need for a comparable signal | Each practitioner calibrates the scale individually (see “Constraints and Applicability”: “The practitioner's internal calibration matters more than the precision of the scale”). The weekly average still serves as a comparable baseline signal (see “Baseline Metric”). |
| Minimum viable proxy ↔ biometric accuracy (HRV/ECG) | The method deliberately uses a low-cost subjective proxy instead of wearable metrics (see “Description”). This makes it more accessible but gives a less precise recovery signal. |
| Avoiding gaming ↔ wanting to see improvement | The method explicitly prohibits trying to “improve” the numbers (see “Avoid gaming”). The natural desire to see the rating rise conflicts with the need to record it honestly. |

---

## Input

| Input | Description | Source |
|------|----------|----------|
| Practitioner state at the end of the day | How much energy the practitioner feels they have and how ready they feel to take on something new | The practitioner's own assessment |

---

## Output

| Output | Description |
|-------|----------|
| Record `{date, energy: 1-5}` | A data point in Day Close (new field: “energy 1–5”) |
| Weekly average | Average rating over 7 days |
| Baseline status signal | OK or drop in the recovery sublayer |

---

## Scale of 1–5

| Rating | Description of the state (as the practitioner interprets it) |
|----------|---------------------------------------------|
| **1** | Completely exhausted and want to lie down. Cannot take on any additional load. |
| **2** | Very tired, with just enough energy to finish the current task. Need time to recover tomorrow. |
| **3** | Normally tired after a workday. Have enough energy for a light development slot. |
| **4** | Feel good and have energy for more work. Want to keep going. |
| **5** | Feel energized and eager to do more. “I could work for another hour.” |

**Baseline saneness:** weekly average ≥ 3.

---

## Baseline Metric

| Parameter | Universal baseline (PD.FORM.138) | Individual calibration |
|----------|-----------------------------------|---------------------------|
| Weekly average energy | ≥ 3 out of 5 | Four-week average minus 0.5 (lower bound) |
| Lowest single rating | ≥ 2 out of 5 | Fixed lower limit; no individual calibration |

**Rule: baseline, not optimum.** The baseline is the level of recovery at which the practitioner's body meets the saneness criterion. It is not the optimum. A consistent 5 out of 5 may signal euphoria or overstimulation (PD.STATE.004 “Overexertion”).

---

## Energy Drop Trigger

| Condition | Action |
|---------|----------|
| Energy < 3 on two consecutive days | [PD.ROLE.006](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md) flags a drop in the recovery sublayer. |
| Energy = 1 on any one day | Flag a drop. A single rating of 1 is a serious signal. Do not wait for a second day. |
| Drop lasts more than 7 days | Flag the drop as out of scope. Recommend checking sleep, nutrition, and physical condition, and consulting a specialist if needed. |

**Action after a drop:** Prioritize leisure over the development slot the next day ([PD.FORM.138 §4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md); see [PD.METHOD.006 Leisure Organization](PD.METHOD.006-leisure-organization.md)).

---

## Boundary with Other Methods

| Method | Boundary |
|-------|---------|
| [PD.METHOD.012 Day Rhythm](PD.METHOD.012-day-rhythm.md) | METHOD.012 defines the structure of the day: opening, work, and closing. METHOD.048 records energy at the end of the day, around Day Close. The rating is not part of the Day Close procedure in METHOD.012. |
| [PD.STATE.008 Productive States Scale](../02-domain-entities/states/PD.STATE.008-productive-states-scale.md) | STATE.008 uses a six-level scale (0–5) to manage workload. METHOD.048 measures energy as a recovery signal. How the scales overlap is an open question (PD.FORM.138 §9). |
| Psychological interpretation of low energy | METHOD.048 only measures energy. Interpreting the result in terms of depression, burnout, or anxiety is the responsibility of a psychologist or psychiatrist. |
| HRV / ECG / sleep stage monitoring | METHOD.048 is a minimum viable proxy. Biometrics provide a more accurate proxy but require a wearable device and validation. |

---

## Constraints and Applicability

| Constraint | Description |
|------------|----------|
| **Subjectivity** | The method is subjective by design. The practitioner's internal calibration matters more than the precision of the scale. |
| **Latency** | Rate energy at Day Close, not during the day. The rating records the state retrospectively. |
| **Avoid gaming** | Do not try to “improve” the numbers. This is a measurement, not a KPI. Rating your energy too high or too low undermines the signal. |
| **Calibration period** | Use the first two weeks to establish your own norm. Recalculate the baseline once a month. |

### When to Use
- When you join the Personal Development (LR) program, to establish a starting baseline.
- Throughout the program, to record a daily rating in Day Close.

### When Not to Use
- In the first two weeks of the program, do not use the baseline to make decisions. You do not yet have enough data. Reduce your workload by default.
- If you have a diagnosed mood disorder, keep recording ratings, but leave interpretation and recovery planning to a specialist.

---

## Bias-Annotation (tentative)

Tentative: The card is still a draft and has not yet been calibrated through practice.

_(Optional) Where the practitioner's attention tends to drift. “Failure Modes” covers what can go wrong. This section covers where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| The evening rating runs too high on “normal” days | Despite the explicit rule against gaming (see “Avoid gaming”), the practitioner focuses on keeping the number “good” and may unconsciously rate their energy too high when the workload looks acceptable on paper. |
| The “two consecutive days” rule overshadows a single rating of 1 | The method treats a single day with a rating of 1 as a serious signal on its own (see “Energy Drop Trigger”). The practitioner may still wait for a second day, as in other cases, and underestimate the urgency of that single rating. |

---

## Links

- **produces:** baseline signal for the recovery sublayer in PD.FORM.138 §2
- **requires_role:** [PD.ROLE.006 Body as First System (Carrier of Personal Development Program)](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md)
- **see_also:** [PD.METHOD.012 Day Rhythm](PD.METHOD.012-day-rhythm.md) — record the energy rating around Day Close. The rating is not part of the Day Close procedure.
- **see_also:** [PD.STATE.008 Productive States Scale](../02-domain-entities/states/PD.STATE.008-productive-states-scale.md) — a related scale. Whether to integrate the two scales remains an open question.
- **implementation_guide:** [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — practical guide to the physical layer

---

> 23 July 2026 — The card moved to the expanded format with Forces and Bias-Annotation. Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the method and merged it into PD.METHOD.088 Physical Condition Check.
> 16 December 2026 — The retirement notice clarified that the morning entry in PD.METHOD.080 records sleep quality. The wording was pending the author's approval.
> 17 December 2026 — The author approved the wording.

