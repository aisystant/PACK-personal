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
summary: 'Adaptive activity assessment window by Mastery stage: stage 1 = 7 days,
  stage 2 = 28 days, stage 3 = 56 days, stage 4 = 84 days, stage 5 = 168 days'
type: method
---

# Method: Adaptive Assessment Window by Mastery Stage

> **The author retired this Method on 16 December 2026. It is not an action a person takes. It is a rule the assessment program uses to calculate the Mastery stage. The Learner RCS formalization already specifies the window rule in more detail ([PD.FORM.089](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md) §12.2, “Systematicity,” window principle). It defines the thresholds, the source for practice days, and the state in which no Assessment takes place. The rationale that “infrequent but deep Sessions” require a longer window does not carry over because it contradicts PD.FORM.089.** The text below remains unchanged as a historical record.

## Purpose

The Assessor calculates Aggregate metrics for the pilot's activity over a window whose length depends on the pilot's current Mastery stage. A fixed 30-day window produces false negatives at higher Mastery stages because it misses infrequent but deep Sessions.

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Window length at higher Mastery stages ↔ speed of feedback | The Method sets a 168-day window for stage 5 because “deep but infrequent Sessions require a longer window.” The longer the window, the later the pilot gets feedback on current activity. The Aggregate becomes more accurate, but feedback takes longer. |
| One scale for all Mastery stages ↔ a different window length at each stage | The window table spans 7 to 168 days on a single five-stage scale (PD.FORM.089). Raw Session counts no longer provide a comparable measure of activity across stages, even though the stages are adjacent on the same Progress scale. |
| Using the current Mastery stage to set the window ↔ recalculating metrics when the stage changes | The invariant uses the current Mastery stage before recalculation to set the window and prevent recursion. This also means that when the stage changes, the program does not recalculate the previous window's data using the new window. |

## Window Table

| Mastery stage | Name | Calculation window |
|---------|----------|-------------|
| 1 | Occasional | 7 days |
| 2 | Practitioner | 28 days |
| 3 | Systematic | 56 days |
| 4 | Disciplined | 84 days |
| 5 | Proactive | 168 days |

## Rationale

A Practitioner (stage 2) needs about a month of history. A Systematic pilot (stage 3) needs about two months. A Proactive pilot (stage 5) needs about six months: deep but infrequent Sessions require a longer window to assess the activity pattern accurately.

## Applicability

Use this Method for Aggregate measures of behavior where individual in-depth activities matter more than frequency, such as streak calculations, Session depth, and contribution metrics.

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. This section does not duplicate “Failure Modes.” That section covers what can go wrong; this one covers where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| The familiar 30-day window overrides the variable window | The Purpose section identifies a fixed 30-day window as a source of false negatives at higher Mastery stages. Even so, readers of Aggregate metrics fall back on “activity over the past month” as a universal measure. The familiar number displaces the actual window, even when it is 84 or 168 days at stages 4 and 5. |
| Readers treat the window length in the table as an exact cutoff rather than a guide | The table gives exact values (7/28/56/84/168 days), so readers focus on the exact cutoff day. The Rationale gives only approximate durations (one month, two months, or six months). The precision of the numbers hides the approximation in the rationale. |

## Invariant

Use the current Mastery stage before recalculation to set the window, not the newly calculated stage. The calculation is not recursive.

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format Template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author decided to retire the Method. The window rule is in PD.FORM.089 §12.2.

