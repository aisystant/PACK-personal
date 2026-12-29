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
summary: '"Adaptive activity tracking window by mastery stage: stage 1 = 7 days, stage
  2 = 28 days, stage 3 = 56 days, stage 4 = 84 days, stage 5 = 168 days"'
type: method
---

# Method: Adaptive Tracking Window by Mastery Stage

> **The pack author retired this method on 16 December 2026. It describes a rule that the assessment program uses to calculate the stage, not an action a person takes. The [Learner RCS formalization](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md) (PD.FORM.089, §12.2, “Systematicity,” tracking window principle) specifies the rule more fully. It includes the thresholds, the source of practice-day data, and the state in which no assessment is made. The formalization does not carry over the rationale that “infrequent but deep sessions” need a longer window, because that rationale contradicts PD.FORM.089.** The text below remains unchanged as a historical record.

## Purpose

The Attestor calculates aggregate activity metrics over a window that scales with the practitioner's current stage. A fixed 30-day window produces false negatives at higher stages because it misses infrequent but deep sessions.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Window length at higher stages ↔ speed of feedback | The method uses a 168-day window for stage 5 on the grounds that deep but infrequent sessions need a longer window. A longer window improves the accuracy of the aggregate but delays feedback on current activity. |
| One stage scale ↔ a different window length at each stage | The window ranges from 7 to 168 days on a single five-stage scale (FORM.089). Raw session counts no longer give a like-for-like measure of activity across stages, even though the stages are consecutive steps on the same progression. |
| Using the current stage to set the window ↔ recalculating metrics when the stage changes | The invariant uses the current stage before recalculation to set the window. This prevents recursion, but it also means the calculation does not reprocess data from the previous window as soon as the stage changes. |

## Tracking Windows

| Stage | Name | Calculation Window |
|-------|------|--------------------|
| 1 | Occasional | 7 days |
| 2 | Practitioner | 28 days |
| 3 | Systematic | 56 days |
| 4 | Disciplined | 84 days |
| 5 | Proactive | 168 days |

## Rationale

A practitioner at stage 2 needs about a month of history. At stage 3 (Systematic), they need about two months. At stage 5 (Proactive), they need about six months: deep but infrequent sessions require a longer window to assess the pattern accurately.

## Applicability

Use this method for any aggregate behavior metric where individual in-depth activities matter more than frequency, such as streak calculations, session depth, and contribution metrics.

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. “Failure Modes” describes what can go wrong; this section describes where attention tends to go._

| Bias | Direction of distortion |
|------|--------------------------|
| The familiar 30-day window overrides the variable window | The Purpose section identifies the fixed 30-day window as a source of false negatives at higher stages. Even so, readers of the aggregate metrics fall back on “activity over the past month” as a universal measure. The familiar number crowds out the actual window, which ranges from 84 to 168 days at stages 4 and 5. |
| Readers treat the window lengths in the table as exact thresholds rather than guidelines | The table gives precise values (7/28/56/84/168), which draw attention to the exact cutoff day. The Rationale section, however, describes only approximate durations: a month, two months, or six months. The precision of the numbers masks the approximate nature of the rationale. |

## Invariant

Use the stage before recalculation, not the newly calculated stage, to set the window. The calculation does not recurse.

---

> Card format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired the method. See PD.FORM.089 §12.2 for the tracking window rule.

