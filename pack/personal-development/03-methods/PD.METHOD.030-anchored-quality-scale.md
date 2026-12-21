---
created: 2026-05-15
id: PD.METHOD.030
kind: Method
last_updated: 2026-12-16
name: Anchored Quality Scale
name_en: Anchored Quality Scale
related:
  contributes_to:
  - worldview_score
  - mastery_index
  fails_with:
  - PD.FAIL.074
  produces:
  - PD.WP.017
  used_by:
  - Week Close
  - Day Close
  uses:
  - PD.FORM.089
  - PD.WP.017
sota: current
status: active
summary: A Method for designing a self-assessment scale with an observable anchor
  at each level. A local ritual score does not become an RCS indicator without a separate
  diagnostic assessment.
tags:
- self-assessment
- scale-design
- measurement
- anchors
- calibration
- ritual
valid_from: 2026-05-15
---

# [PD.METHOD.030] Anchored Quality Scale

## How the Method Works

Use a five-point (or N-point) self-assessment scale where **every level has an explicit behavioral anchor**. Define not only the endpoints (1 = poor, 5 = excellent), but also the intermediate levels, especially 2 and 4, which establish where the threshold lies.

## Inputs

| Input | Description | Required? |
|---|---|:---:|
| Assessment question | One property or quality of an action | Yes |
| Observable indicators | Verifiable anchors for each level | Yes |
| Decision informed by the score | What changes based on the score; “Reflection only” is acceptable | Yes |
| Audit interval | When to check the score distribution for drift | Yes |

## Outputs (Work Products)

| Output | Link | Description |
|---|---|---|
| Calibrated Diagnostic Record | [PD.WP.017 — Learner Diagnostic Map](../04-work-products/PD.WP.017-learner-diagnostic-map.md) | Score, anchor, date, and confidence. A self-assessment score does not automatically become a cp indicator. |

## Why It Matters

When a scale anchors only the endpoints (1 and 5), people interpret the middle scores **by emotional intensity**:
- 4 = “I gave it my all and feel good about it”
- 3 = “It went fine”
- 2 = “It did not go that well”

This undermines any calculation that treats the score as a fact. For example: `worldview_score += 4 if q >= 3`. With anchors only at the endpoints, the assessor gives a 3 when “it went fine” without checking whether their Reflection actually reaches operational depth, the criterion for q=3.

## Forces

_(Optional) Competing pressures the Method balances._

| Force | Tension |
|-------|---------|
| Endpoints ↔ every level | A scale for self-observation can use anchors only at the endpoints. A scale that affects a calculation, such as a gate or bonus, needs an explicit anchor at every level, especially 2 and 4. Otherwise, the assessor scores by feeling rather than by the criterion (see “Why It Matters”). |
| Reusable scale ↔ ritual-specific anchors | A single five-point scale is easy to reuse across rituals such as Week Close, Day Close, and lesson review. But the “universal scale” antipattern shows the limit: anchors that work for one ritual, such as the q≥3 threshold in Week Close, lose their ability to distinguish levels when applied to another ritual. |
| Stable anchors ↔ drift in interpretation | The worldview_score calculation requires a score of 3 to mean the same thing from one cycle to the next. A discrepancy Audit can show that scores drift away from the original anchors over time: all 3s, all 5s, or a bimodal distribution. |

## Scale Design

### Decision Contract

A scale that affects a calculation (gate, bonus, Aggregate) → use anchors at every level.
A scale used only for self-observation → anchors at the endpoints are enough.

### Anchor Matrix

| Level | What the anchor describes |
|---|---|
| **1** | Minimum — no action or a superficial note |
| **2** | The person goes through the motions, with no Reflection beyond the first layer |
| **3** | **Threshold** — the person reaches operational depth (this level earns the bonus or passes the gate) |
| **4** | Deep Reflection and an explicit link to the next action |
| **5** | Breakthrough — the person rethinks the model and changes the plan for the next cycle |

**Pay particular attention to levels 2 and 4.** Their wording makes clear what falls below the threshold and what exceeds it.

### Where to Record the Score

Put the scale in an Artifact people use every day so that they actually use it. Options:
- **q:N in a commit message** (as in Week Close): the system parses it from Git history, so no separate table is needed
- **Inline in the DayPlan or WeekPlan Markdown** under a fixed key
- **A frontmatter field** in session-summary.md

### Discrepancy Audit

Every N cycles, check the score distribution at Month Close:
- All 3s → the scale fails to distinguish levels (the anchors for 2 and 4 are unclear)
- All 5s → the assessor’s interpretation does not match the anchor (make the anchor stricter)
- Bimodal at 1 and 5 → the user does not use the intermediate levels

## Where It Works

| Context | Application |
|---|---|
| Week Close — Reflection on results | `q:N` in the commit affects worldview_score (×4 bonus when q≥3) |
| Day Close — composure assessment | `f:N` in the commit is a local self-assessment. It does not go directly into RCS, but it can provide context for the Diagnostician. |
| Lesson review in the Personal Development Program | `q:N` rates how deeply the learner works through the lesson |
| Stage_evaluator self-input | Calibrate the self-assessment against the automatic calculation |

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. “Failure Modes” describes what goes wrong. This section describes where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| Attention goes to the endpoints rather than the threshold | When writing the scale, people naturally focus on the striking endpoints (1 = minimum, 5 = breakthrough) rather than the “boring” levels 2 and 4, even though those levels establish where the threshold lies. |
| During a distribution Audit, attention goes to the assessor’s discipline rather than the anchor wording | When all scores are 3s or all are 5s, the assessor tends to ask “Am I scoring poorly?” rather than reviewing the wording of the anchors for 2 and 4. The Method calls for checking the anchors. |

## Antipatterns

- **“Universal five-point scale”:** one scale for all rituals, with no context-specific anchors
- **Anchors only at 1 and 5:** “1 = terrible, 5 = perfect” leads the assessor to score by feeling
- **Scale with no purpose:** collecting scores that inform neither a decision nor Reflection adds no value
- **Scale without a distribution Audit:** drift in how people interpret the anchors goes undetected

## Precedent

- **Week Close (15 May 2026):** Week Close introduced q:N in the commit message. `iwe.py` parses it to calculate a bonus in worldview_score. Without a full five-point scale with anchors at 2 and 4, the user interpreted q=3 as “I gave it my all,” defeating the purpose of the q≥3 gate.

## Related Entities

- **PD.FORM.089 §12.2** — the rule for the calculation window by stage (the windowing principle for Systematicity, bh.sys). The previous PD.METHOD.029, Adaptive Tracking Window, was retired on 16 December 2026.
- **PD.FORM.089** RCS / indices 1–5 — a related Anchored Quality Scale with 7 behavioral characteristics (`bh.*`) and 13 diagnostic slices (`cp.*`).
- **PD.METHOD.022** State Management — assess the current level daily on the 0–5 Productive State Scale (PD.FORM.038) and choose tasks that match it.

## Roles Involved

| Role | Responsibility |
|---|---|
| Scale Author | Defines observable anchors and boundaries |
| User | Matches the action to an anchor |
| Diagnostician | Compares the self-assessment with independent evidence and calibrates the assessment |

## Key Distinctions

- [D.140](../01-domain-contract/01B-distinctions.md#d140-characteristic-vs-measure-vs-value-vs-potential): the characteristic, scale, value, and potential are distinct objects.
- [D.156](../01-domain-contract/01B-distinctions.md#d156-stage-as-behavior-mode): one self-assessment does not determine the Mastery stage.

## Failure Modes

| Failure mode | Link |
|---|---|
| The assessor treats the formal scale as reality itself | [PD.FAIL.074 — Schema Reflects Reality Directly (False Reflection Assumption)](../05-failure-modes/PD.FAIL.074-schema-reflects-reality.md) |

## SoTA Status

**Status:** `current`.

**Basis:** Anchored scales are a standard way to make ordinal assessments more reproducible. The Pack uses this Method in its rituals.

**Review criterion:** Revise the anchors if an Audit of three consecutive cycles shows that scores cluster at one level, two assessors disagree, or the scores do not inform the stated decision.

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The card replaced references to the retired PD.METHOD.029, Adaptive Tracking Window, with a reference to PD.FORM.089 §12.2.

