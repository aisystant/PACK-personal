---
domain: personal-development
epistemic_stage: hypothesis
id: PD.METHOD.047
last_updated: 2026-12-16
name_en: Walk Rhythm Evening (Physical Layer Stage 0)
related:
  requires_role:
  - PD.ROLE.006
  see_also:
  - PD.METHOD.020
  uses:
  - PD.FORM.138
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

# [PD.METHOD.047] Walk Rhythm Evening (Physical Layer Stage 0)

> **The pack author retired this method on 16 December 2026 and merged it into PD.METHOD.088 “Physical Condition Check.” Logging movement (any movement lasting at least 20 minutes, with step counts if the person tracks them) and comparing the weekly results with the baseline are now steps in PD.METHOD.088. Walking as a leisure practice remains in PD.METHOD.006 “Leisure Organization.”** The text below remains unchanged as a historical record.

## Description

**Walk Rhythm Evening (Physical Layer Stage 0)** records whether the pilot takes a qualifying walk and helps maintain the minimum level of movement defined by the baseline for the “movement” sublayer of [Physical Layer Stage 0 (Saneness)](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md) (PD.FORM.138 §2, item 2).

The method records movement rather than prescribing an intervention. The record shows when movement falls below the baseline.

“Evening” refers to the pilot’s usual time slot after the workday. It does not prescribe a time. A walk in the morning, at midday, or later in the day counts the same.

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Time-slot neutrality ↔ the cultural habit of taking an evening walk | The method treats “evening” as a typical time slot, not a requirement (§ “Description”). Still, the name can make an evening walk seem like a mandatory ritual. |
| Saneness threshold (≥5,000 steps) ↔ WHO target (10,000 steps) | The method distinguishes its minimum from the commonly cited target (§ “Baseline, not optimum”). Still, the external target of 10,000 steps draws attention away from the threshold the method uses to detect a drop. |
| Consistent daily logging ↔ a valid pause | The method calls for a daily Day Close entry (§ “When to use it”), but it also allows pauses for musculoskeletal injuries or extreme weather (§ “When not to use it”). A pause does not mean the program has failed. |

---

## Input

| Input | Description | Source |
|-------|-------------|--------|
| Qualifying walk entry | Yes/no indicator: “Did you walk for at least 20 minutes today?” | Day Close (“walk: yes/no/duration” field) |
| Steps per day | Average daily step count | iPhone Health (optional, if sync is on) |

---

## Output

| Output | Description |
|--------|-------------|
| Walk record | `{date, walked: bool, duration_min: int, steps_total: int}` |
| Weekly summary | Number of qualifying walks over 7 days and average daily step count |
| Baseline status signal | OK / below baseline for the “movement” sublayer |

---

## Baseline metrics

| Parameter | Universal baseline (PD.FORM.138) | Individual calibration |
|-----------|----------------------------------|------------------------|
| Qualifying walks per week | At least 2 walks of more than 20 minutes each | None; this is a fixed minimum |
| Steps per day | Weekly average of at least 5,000 steps per day | Four-week daily average minus 1,500 steps |

**Rule: “Baseline, not optimum.”** The baseline is the minimum movement the person needs to maintain saneness. It is not the WHO target (10,000 steps), a training plan, or a cardio program.

---

## Below-baseline triggers

| Condition | Action |
|-----------|--------|
| No qualifying walks in 7 days and fewer than 5,000 steps | [PD.ROLE.006](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md) signals that the “movement” sublayer is below baseline |
| Fewer than 5,000 steps per day for 5 or more consecutive days | Signal that the “movement” sublayer is below baseline |
| Movement stays below baseline for more than 7 days | Signal “out of scope”: check how you feel physically and consult a specialist if needed |

**Action when movement falls below baseline:** The next day, prioritize a qualifying walk over a development slot ([PD.FORM.138 §4](../02-domain-entities/formalizations/PD.FORM.138-physical-layer-stage-zero.md)).

---

## Boundaries with other methods

| Method | Boundary |
|--------|----------|
| [PD.METHOD.020 Checking the Hygiene Minimum](PD.METHOD.020-hygienic-minimum.md) | PD.METHOD.020 covers the Hygiene Minimum of Development, including movement, for Stage 1 and above. PD.METHOD.047 measures the “movement” sublayer at Stage 0. |
| Training plans (cardio, strength training) | PD.METHOD.047 records the minimum for saneness. Training plans aim to improve fitness. A coach handles that later work. |
| Movement methods (running, swimming, cycling) | PD.METHOD.047 does not prescribe a type of movement. Any walk of more than 20 minutes counts. |

---

## Constraints and Applicability

| Constraint | Description |
|------------|-------------|
| **Granularity** | A qualifying walk lasts at least 20 minutes. Shorter walks do not count. |
| **Mode independence** | The method does not prescribe a location (outdoors or on a treadmill) or pace (slow or fast). |
| **Wearable dependency** | iPhone Health is optional. Without it, a Day Close entry is enough. |
| **Latency** | Log the walk at the end of the day in Day Close. The method does not require real-time tracking. |

### When to use it
- When you enter the Personal Development Program.
- Throughout the program, with a daily entry in Day Close.

### When not to use it
- If a musculoskeletal injury limits walking, pause the method. A specialist reassesses the baseline for the sublayer.
- If you work from home and cannot take a walk because of medical quarantine or extreme weather, pause the method without leaving the program.

---

## Bias-Annotation (tentative)

Tentative: The card is a draft. Practice has not yet calibrated it.

_(Optional) Where the Practitioner’s attention tends to drift. “Failure Modes” describes what can go wrong. This section describes what draws attention away from the intended focus._

| Bias | Direction of distortion |
|------|--------------------------|
| Step counts draw attention away from whether the walk happened | Step counts are optional (§ “Input”). The required entry is a simple yes or no: “Did you walk for at least 20 minutes?” Still, the number in iPhone Health can draw attention away from that criterion. |
| A pause feels like a failure of the program | The method distinguishes pausing the method from leaving the program (§ “When not to use it”). Still, the Practitioner may focus on the fear of breaking a habit instead of accepting a valid pause. |

---

## Relationships

- **produces:** baseline status for the “movement” sublayer in PD.FORM.138 §2
- **requires_role:** [PD.ROLE.006 Body as First System (Carrier of Personal Development Program)](../02-domain-entities/roles/PD.ROLE.006-body-as-first-system.md)
- **see_also:** [PD.METHOD.020 Checking the Hygiene Minimum](PD.METHOD.020-hygienic-minimum.md) — Hygiene Minimum of Development for Stage 1 and above
- **implementation_guide:** [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — practical guide to the physical layer

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired the method and merged it into PD.METHOD.088 “Physical Condition Check” following the pilot’s decision that day.

