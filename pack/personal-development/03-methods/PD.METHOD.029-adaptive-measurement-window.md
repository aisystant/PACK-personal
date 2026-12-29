---
created: 2026-05-13
id: PD.METHOD.029
last_updated: 2026-12-16
name_en: Adaptive Measurement Window
related:
  context:
  - PD.FORM.089
  use_in:
  - stage_evaluator
status: deprecated
summary: 'Adaptive activity measurement window by mastery stage (in days): stage 1
  = 7, stage 2 = 28, stage 3 = 56, stage 4 = 84, stage 5 = 168'
type: method
---

# Method: Adaptive Activity Measurement Window by Mastery Stage

> **The author withdrew this method on 16 December 2026. It is not an action a person takes. It is a stage calculation rule that the assessment software applies. The [Learner RCS formalization](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md) (PD.FORM.089, §12.2, "Systematicity," window principle) defines the rule more fully. It specifies the thresholds, the source of practice-day data, and the state in which no assessment is made. The rationale for a long window based on "infrequent but in-depth sessions" does not carry over because it conflicts with PD.FORM.089.** The text below remains unchanged as a historical record.

## Purpose

The attestor calculates aggregate metrics for the pilot's activity over a window that scales with the pilot's current stage. A fixed 30-day window produces false negatives at higher stages because it misses infrequent but in-depth sessions.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Window length at higher stages ↔ speed of feedback | The method uses a 168-day window for stage 5 because "in-depth but infrequent sessions require a long window." The longer the window, the longer it takes for the pilot to receive feedback on current activity. The aggregate becomes more accurate at the cost of slower feedback. |
| One stage scale ↔ different window lengths at each stage | The window table spans 7 to 168 days on a single five-stage scale (PD.FORM.089). Raw session counts no longer provide a fair comparison of activity across stages, even though the stages follow one another on the same progression. |
| Using the current stage to set the window ↔ recalculating metrics when the stage changes | The invariant uses the stage before recalculation to set the window, which prevents recursion. This also means that when the stage changes, the method does not recalculate the metrics from the previous window using the new window. |

## Window Table

| Stage | Name | Calculation Window |
|---------|----------|-------------|
| 1 | Sporadic | 7 days |
| 2 | Practitioner | 28 days |
| 3 | Systematic | 56 days |
| 4 | Disciplined | 84 days |
| 5 | Proactive | 168 days |

## Rationale

The practitioner at stage 2 needs about one month of history. The systematic practitioner at stage 3 needs about two months. The proactive practitioner at stage 5 needs about six months: in-depth but infrequent sessions require a long window to assess the pattern accurately.

## Applicability

Any aggregate behavior metric where individual in-depth activities matter more than frequency. Examples include streak calculations, session depth, and contribution metrics.

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. This section does not duplicate "Failure Modes." That section describes what can go wrong. This one describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| The familiar 30-day window overrides the variable window | The Purpose section explicitly identifies a fixed 30-day window as a source of false negatives at higher stages. Yet readers of aggregate metrics fall back on "activity over the past month" as a universal measure. The familiar number displaces the variable window, even though stages 4 and 5 use windows of 84 and 168 days. |
| Readers treat the window length in the table as an exact threshold rather than a guideline | The window table gives exact numbers (7/28/56/84/168). Readers focus on the exact cutoff day, while the Rationale gives only approximate durations: one month, two months, or six months. The precision of the numbers masks the roughness of the rationale. |

## Invariant

Use the current stage before recalculation to set the window, not the new stage. The calculation does not recurse.

---

> 23 July 2026 — The card switched to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author withdrew the method. The window rule appears in PD.FORM.089 §12.2.

