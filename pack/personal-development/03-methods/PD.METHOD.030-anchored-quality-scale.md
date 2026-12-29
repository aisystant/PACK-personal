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
summary: A method for designing a self-assessment scale with an observable anchor
  at every rating. A local ritual rating does not become an RCS indicator without
  a separate diagnostic assessment.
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

## How the method works

Use a five-point (or N-point) self-assessment scale with **an explicit behavioral anchor at every rating**. Anchor not only the endpoints (1 = poor, 5 = excellent) but also the intermediate ratings. Pay particular attention to 2 and 4, which help define the threshold.

## Inputs

| Input | Description | Required? |
|---|---|:---:|
| Assessment question | One property or quality of the action | Yes |
| Observable evidence | Verifiable anchors for each rating | Yes |
| Decision informed by the rating | What changes based on the rating; "reflection only" is acceptable | Yes |
| Audit interval | When to check for drift in the rating distribution | Yes |

## Outputs (Work Products)

| Output | Link | Description |
|---|---|---|
| Calibrated diagnostic record | [PD.WP.017](../04-work-products/PD.WP.017-learner-diagnostic-map.md) | Rating, anchor, date, and confidence. A self-assessment does not automatically become a `cp` value. |

## Why it matters

When only the endpoints (1 and 5) have anchors, people interpret intermediate ratings **by how strongly they feel**:
- 4 = "I gave it my all, and I am happy with it"
- 3 = "It went fine"
- 2 = "It did not go well"

This undermines any calculation that treats the rating as a fact. For example: `worldview_score += 4 if q >= 3`. With anchors only at the endpoints, the Assessor gives a 3 when things feel fine, without checking whether the reflection reaches the operational depth that defines `q=3`.

## Forces

_Optional. The competing pressures that the method balances._

| Force | Tension |
|-------|---------|
| Endpoints ↔ every rating | A scale for self-observation can use anchors only at the endpoints. A scale that feeds a calculation, such as a gate or bonus, needs an explicit anchor at every rating, especially 2 and 4. Otherwise, people rate by feeling rather than by criterion (see "Why it matters"). |
| Reusable scale ↔ ritual-specific anchors | A single five-point scale is easy to reuse across rituals (Week Close, Day Close, and lesson review). But the "universal scale" antipattern shows why this fails: anchors that distinguish ratings well in one ritual, such as the `q≥3` threshold in Week Close, lose that ability in another. |
| Stable anchors ↔ drift in interpretation | For the `worldview_score` calculation to work, a 3 must mean the same thing from one cycle to the next. A discrepancy audit can show when ratings no longer track the original anchors, for example when every rating is 3 or 5, or when the ratings follow a bimodal distribution. |

## Scale design

### Decision contract

Scale that feeds a calculation (gate, bonus, or aggregate) → anchor every rating.  
Scale used only for self-observation → anchors at the endpoints can suffice.

### Anchor matrix

| Rating | What the anchor describes |
|---|---|
| **1** | Minimum: no action or only a cursory note |
| **2** | The person goes through the motions. Reflection does not go beyond the first layer. |
| **3** | **Threshold:** reflection reaches operational depth. This rating earns the bonus or passes the gate. |
| **4** | Deep reflection with an explicit link to the next action |
| **5** | Breakthrough: the person rethinks the model and changes the plan for the next cycle. |

**Pay particular attention to ratings 2 and 4.** They define where the threshold lies. Their wording determines what counts as above the threshold and what does not.

### Where to record the rating

Put the scale in an artifact that people use routinely. Options:
- **`q:N` in a commit message** (as in Week Close): parse it from Git history without maintaining a separate table
- **Inline in the DayPlan or WeekPlan Markdown** under a fixed key
- **A frontmatter field** in `session-summary.md`

### Discrepancy audit

Check the rating distribution every N cycles (at Month Close):
- All 3s → the scale does not distinguish between performances; the anchors for 2 and 4 are unclear.
- All 5s → the user's interpretation does not match the anchor; make the anchor stricter.
- Bimodal distribution at 1 and 5 → the user does not use the intermediate ratings.

## Where it works

| Context | Application |
|---|---|
| Week Close — reflection on results | `q:N` in a commit message feeds `worldview_score` (×4 bonus when `q≥3`). |
| Day Close — composure rating | `f:N` in a commit message is a local self-assessment. It does not go directly into RCS, but it can provide context for the Diagnostician. |
| Lesson review in the Personal Development (LR) program | `q:N` rates how thoroughly the learner works through the lesson. |
| `Stage_evaluator` self-input | Calibrate the self-assessment against the automatically calculated result. |

## Bias-Annotation

_Optional. This section describes where the practitioner's attention tends to drift. "Failure Modes" describes what can go wrong._

| Bias | Direction of distortion |
|------|--------------------------|
| Attention shifts to the endpoints instead of the threshold | When drafting the scale, people tend to focus on the striking endpoints (1 = minimum, 5 = breakthrough) rather than the less striking ratings 2 and 4. Yet 2 and 4 define where the threshold lies. |
| During a distribution audit, attention shifts to the Assessor's discipline instead of the anchor wording | When all ratings are 3 or all are 5, people tend to ask, "Am I rating poorly?" instead of reviewing the wording of the anchors for 2 and 4. The method directs attention to the anchors. |

## Antipatterns

- **"Universal five-point scale":** use one scale for every ritual without adapting the anchors to each context.
- **Anchors only at 1 and 5:** with "1 = terrible, 5 = perfect," the Assessor rates by feeling.
- **Scale with no downstream use:** collecting a rating serves no purpose if no one uses it.
- **Scale without a distribution audit:** drift in how people interpret the anchors goes unnoticed.

## Precedent

- **Week Close (15 May 2026):** Week Close introduced `q:N` in commit messages. `iwe.py` parses it to apply a bonus to `worldview_score`. Without a complete five-point scale with anchors at 2 and 4, the user interpreted `q=3` as "I gave it my all." This changed the meaning of the `q≥3` gate.

## Related entries

- **PD.FORM.089 §12.2** — rule for the calculation window by stage (the windowing principle for Systematic, `bh.sys`). The previous method, PD.METHOD.029 "Adaptive Accounting Window," was retired on 16 December 2026.
- **PD.FORM.089** RCS / indices 1–5 — a related anchored scale with seven behavioral characteristics (`bh.*`) and 13 diagnostic slices (`cp.*`).
- **PD.METHOD.022** State Management — rate the productive state daily on a scale from 0 to 5 (PD.FORM.038) and choose tasks that match the level.

## Roles Involved

| Role | Responsibility |
|---|---|
| Scale Author | Defines observable anchors and boundaries. |
| User | Matches the action to an anchor. |
| Diagnostician | Compares the self-assessment with independent evidence and calibrates the rating. |

## Key Distinctions

- [D.140](../01-domain-contract/01B-distinctions.md#d140-characteristic-vs-measure-vs-value-vs-potential): a characteristic, a scale, a value, and a potential are distinct objects.
- [D.156](../01-domain-contract/01B-distinctions.md#d156-stage-as-behavior-mode): a single self-assessment does not determine the stage.

## Failure Modes

| Failure mode | Link |
|---|---|
| Schema Reflects Reality Directly (False Reflection Assumption) | [PD.FAIL.074](../05-failure-modes/PD.FAIL.074-schema-reflects-reality.md) |

## SoTA Status

**Status:** `current`.

**Basis:** Anchored scales are a standard way to make ordinal ratings more reproducible. Pack rituals use this method.

**Review criterion:** Revise the anchors if an audit of three consecutive cycles shows that ratings cluster at one point, two Assessors disagree, or the rating has no bearing on the stated decision.

---

> 23 July 2026 — The card adopted the expanded format (Forces + Bias-Annotation). Reference template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The card replaced links to the retired PD.METHOD.029 "Adaptive Accounting Window" with a reference to PD.FORM.089 §12.2.

