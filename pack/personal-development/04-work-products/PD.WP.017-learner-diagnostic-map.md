---
created: 2026-03-11
id: PD.WP.017
last_updated: 2026-12-11
name: Learner Diagnostic Map
name_en: Learner Diagnostic Map
related:
  consumed_by:
  - PD.METHOD.008
  - PD.METHOD.074
  produced_by:
  - PD.METHOD.074
  see_also:
  - PD.METHOD.010
  - PD.METHOD.087
  - PD.WP.002
status: active
summary: 'Learner Diagnostic Map: an assessment of a person''s current position across
  five dimensions (states, beliefs, habits, environment, and characteristics), with
  friction points and one named primary constraint. PD.METHOD.074 produces the map
  and updates the dated version monthly and when a trigger occurs.'
---

# [PD.WP.017] Learner Diagnostic Map

---

## Definition

The **Learner Diagnostic Map** is a written assessment of where a person stands across several dimensions of development: states, beliefs, habits, environment, and characteristics. It names the current primary constraint, a concept from Goldratt's Theory of Constraints. This is the factor that most limits the person's progress toward becoming a professional learner.

[Self-Diagnostics by Map (PD.METHOD.074)](../03-methods/PD.METHOD.074-self-diagnostics-by-map.md) produces the map. [Daily Reflective Role-Product Review (PD.METHOD.010)](../03-methods/PD.METHOD.010-daily-reflective-review.md) and [Learner Training (PD.METHOD.002)](../03-methods/PD.METHOD.002-learner-method.md) supply observations from the learner's work but do not update the map. Each version has a date. Comparing consecutive versions shows whether the primary constraint has shifted.

**Map concepts** (defined in PD.METHOD.074):
- **Dimension** — one of five aspects of the person's current position: states, beliefs, habits, environment, and characteristics. A complete map assesses all five.
- **Minimal map** — a dated map with at least one assessed dimension and one named primary constraint. A minimal map is enough to start the correction cycle. The learner adds detail to the map through practice during the cycle.
- **Friction point** — a recurring obstacle to work or development that shows up in records from a period. For each friction point, record the cause: an internal gap in ability, an external constraint (method, tool, access, or workload), or "not yet determined — more observation needed."
- **Primary constraint** — the friction point that most limits development right now. It belongs to one dimension. The map records the condition for reassessing it.

The Learner Diagnostic Map is NOT:
- A test score (a test measures knowledge; the map assesses where the person stands in their development)
- A learning plan (a plan prescribes what to do; the map diagnoses where the person stands)
- A progress tracker (a tracker measures completion; the map identifies the primary constraint)
- A personality profile (a profile describes traits as fixed; the map identifies constraints that can shift)
- A mastery profile from an Assessor (an external stage assessment is a separate work product; self-assessment does not determine the stage, see [D.156](../01-domain-contract/01B-distinctions.md#d156-stage-as-behavior-mode))

---

## Purpose

| Function | Description |
|----------|-------------|
| **Identify the primary constraint** | Find the one factor that most limits development right now |
| **Set priorities** | Focus effort on the constraint where it can make the most difference, rather than trying to address everything at once |
| **Design a development trajectory** | Use the person's current position and gaps as the basis for an individual development trajectory |
| **Build self-awareness** | Identify and name constraints that are otherwise hard to see, such as beliefs, memes, and states |
| **Observe changes over time** | Update the map regularly to see how the primary constraint shifts as the person develops |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.074 Self-Diagnostics by Map](../03-methods/PD.METHOD.074-self-diagnostics-by-map.md) | Creates the minimal map and updates it monthly and whenever work continues but the learner's position does not change |

### Sources of Observations

These methods do not create or update the map. Their records serve as input to the "Gather records and list friction points" action in PD.METHOD.074.

| Method or work product | What it supplies |
|------------------------|------------------|
| [PD.METHOD.010 Daily Reflective Role-Product Review](../03-methods/PD.METHOD.010-daily-reflective-review.md) | Records of what limited progress during the day |
| [PD.METHOD.002 Learner Training](../03-methods/PD.METHOD.002-learner-method.md), [PD.WP.002 Learner Works](./PD.WP.002-learner-works.md) | Learner Works, including entries from [Self-Observation in the Moment (PD.METHOD.016)](../03-methods/PD.METHOD.016-self-diagnostics.md) |
| [PD.METHOD.012 Day Rhythm](../03-methods/PD.METHOD.012-day-rhythm.md) | Day Close and Week Close records |

---

## Used By

| Consumer | How it uses the map |
|----------|---------------------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Uses the primary constraint to select development actions for the week |
| [PD.METHOD.074 Self-Diagnostics by Map](../03-methods/PD.METHOD.074-self-diagnostics-by-map.md) | Uses the previous map as input to the next update and compares versions to see whether the constraint has shifted |
| Follow-up methods for the primary constraint: the correction cycle (LMS.M.045), [PD.METHOD.069 Style Change](../03-methods/PD.METHOD.069-style-change.md), [PD.METHOD.022 State Management](../03-methods/PD.METHOD.022-state-management.md) | Take the named constraint and the next step as inputs. Build the missing ability, change the environment to address an external constraint, or use State Management for a constraint related to the person's state |
| Mentor or master | Uses the map to give the learner targeted feedback |
| Digital twin (planned) | Uses structured data for AI-assisted personalization |

---

## Existence Criteria

| Criterion | Check |
|-----------|-------|
| **Written document** | The map exists as a file, not just in the learner's head |
| **Version date** | The map version has a date |
| **At least one assessed dimension** | The minimal map contains at least one assessed dimension |
| **Named primary constraint** | The map explicitly names one current primary constraint |
| **Subjective rating** | The map rates each assessed dimension as satisfactory or unsatisfactory |

The existence criteria match the minimal map in PD.METHOD.074: a date, at least one assessed dimension, and one named primary constraint. An example from a record, friction points with their causes marked, and a next step are quality criteria for the version produced after the first cycle.

**Existence check**: Can a mentor read the map and understand (1) where the learner stands now and (2) what limits them most?

---

## Quality Criteria

These criteria apply to the version produced after the first cycle. A minimal map does not need to meet them to count as a map.

| Criterion | Description | How to check |
|-----------|-------------|--------------|
| **Lower levels first** | Check constraints at lower levels before constraints at higher levels | The map assesses states before characteristics |
| **Grounded in observations** | Ratings refer to observable evidence, such as behavior or artifacts, rather than an abstract self-image | Each rating includes a concrete example from a record, such as a self-observation entry or a Day Close or Week Close record |
| **One primary constraint** | Name one primary constraint instead of listing everything that needs work | The "Primary Constraint" section names exactly one constraint |
| **Constraint drawn from friction points** | Choose the primary constraint from the listed friction points | The map lists the primary constraint as a friction point and assigns it to a dimension |
| **Cause marked** | Record the cause of each friction point | Each cause is marked as a gap in ability, an external constraint, or "not yet determined" |
| **Next step specified** | Name at least one method or action for addressing the primary constraint | A mentor can tell what action the map proposes next |
| **Reassessment condition** | Record what would prompt a reassessment of the primary constraint | The map gives a reassessment condition for the primary constraint |
| **Completeness** | Assess all five dimensions: states, beliefs, habits, environment, and characteristics | Each dimension has at least one rating. The map does not need to be complete to start the cycle |
| **Regular updates** | Update the map monthly and when a trigger occurs | The latest version is no more than a month old |
| **Honesty** | Include uncomfortable truths, such as unproductive memes or harmful habits | Some items receive an "unsatisfactory" rating |

---

## Typical Forms

| Form | Description |
|------|-------------|
| **Hierarchical table** | Five rows (states, beliefs, habits, environment, and characteristics) with ratings and an indication of the primary constraint |
| **Structured Markdown** | Sections by dimension, each with a rating, an example from a record, and a recommended action |
| **Exocortex note** | A note in a personal strategy repository that the learner updates periodically |

### Minimal Structure

```
Version date: ...

## Dimensions
### [Dimension: states / beliefs / habits / environment / characteristics]
Rating: [satisfactory / unsatisfactory]
Example from a record: ...
(Minimal map: at least one dimension. Complete map: all five.)

## Friction Points
- [Friction point] — records: ... — cause: [gap in ability / external constraint / not yet determined]

## Primary Constraint
Constraint: [friction point] (dimension: ...)
Why: ...
Reassessment condition: ...
Next step: ...
```

---

## Antipatterns

| Antipattern | Why it is a problem |
|-------------|---------------------|
| Everything is unsatisfactory | Without priorities, the learner spreads their efforts across all dimensions |
| No primary constraint | The map becomes a passive description that gives the learner nothing to focus on |
| Positive ratings only | Self-deception makes real constraints harder to identify |
| One update and no further review | The primary constraint shifts over time, so an outdated map misleads the learner |
| Template copied without personal details | Generic ratings do not reveal the learner's own constraints |
| Lower levels skipped | Working on characteristics while states remain unstable wastes effort |
| Constraint without a next step | The map names the constraint but does not guide action or lead to change |

---

## Related Work Products

| Work product | Relationship |
|--------------|--------------|
| [PD.WP.005 Dissatisfaction List](./PD.WP.005-dissatisfaction-list.md) | Dissatisfactions can indicate which dimension contains the primary constraint |
| [PD.WP.006 Strategy (Document)](./PD.WP.006-strategy.md) | The strategy makes the primary constraint the main focus of development |
| [PD.WP.008 Self-Development Mastery Progress](./PD.WP.008-mastery-progress.md) | Mastery progress data informs the assessment of characteristics |
| [PD.WP.002 Learner Works](./PD.WP.002-learner-works.md) | Records from the period, including entries from Self-Observation in the Moment, serve as input to the next map update |

---

## Failure Modes

| Failure mode | Reference |
|--------------|-----------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |
| High Agency Without Mastery: optimizing something that is not the constraint | PD.FAIL.023 |

---

## Removed During Revision, Placement Undecided (for the Author)

- Earlier rows in the "Produced By" table:
  - "[PD.METHOD.002 Learner Method] — Created as part of systematic learning practice; self-diagnosis"
  - "[PD.METHOD.010 Daily Reflective Review] — Updated through daily reflection on what constrained progress"
  - "[PD.METHOD.074 Self-Diagnostics by Map] — Monthly map update" (the current row specifies monthly updates and updates when a trigger occurs)
- Earlier line in "References": "Produced by: PD.METHOD.002, PD.METHOD.010".

- Earlier existence criterion: "**Five dimensions assessed** — States, beliefs, habits, environment, characteristics -- each has at least one assessment".

- Earlier existence criterion: "**Bottleneck named** — One dimension is explicitly identified as current primary constraint" (the current criterion, "Named primary constraint," calls for one constraint, not necessarily an entire dimension).
- Earlier existence criterion: "**Subjective rating** — Each dimension rated as satisfactory or unsatisfactory" (the current criterion applies only to assessed dimensions; one is enough for a minimal map).
- Earlier existence criterion: "**Actionable** — For the named bottleneck, at least one method or action is specified" (now the "Next step specified" quality criterion).
- Earlier existence check: "Can a mentor read this map and understand (1) where the learner is now, (2) what constrains them most, and (3) what the proposed next action is?" (item (3) is now part of the "Next step specified" quality criterion).
- Earlier quality criterion: "**Evidence-based** … — Each rating has concrete example" (the current criterion specifies which records can supply examples).
- Earlier quality criterion: "**Single bottleneck** … — Bottleneck section names exactly one dimension" (the current criterion calls for exactly one constraint).

- Earlier quality criterion: "**Updated periodically** — Reviewed at least at strategizing sessions — Timestamp of last update present".

- Earlier minimal structure:

```
## 1. States
Rating: [satisfactory / unsatisfactory]
Evidence: ...
Action: ...

## 2. Beliefs
Rating: [satisfactory / unsatisfactory]
Evidence: ...
Action: ...

## 3. Habits
Rating: [satisfactory / unsatisfactory]
Evidence: ...
Action: ...

## 4. Environment
Rating: [satisfactory / unsatisfactory]
Evidence: ...
Action: ...

## 5. Characteristics
Rating: [satisfactory / unsatisfactory]
Evidence: ...
Action: ...

## Bottleneck
Primary constraint: [dimension name]
Why: ...
Next action: ...
```

The earlier structure treats an entire dimension as the primary constraint ("Primary constraint: [dimension name]"). PD.METHOD.074 treats the primary constraint as a friction point within a dimension. The pack author decides which wording to use.

---

## References

- Produced by: [PD.METHOD.074](../03-methods/PD.METHOD.074-self-diagnostics-by-map.md); sources of observations: [PD.METHOD.010](../03-methods/PD.METHOD.010-daily-reflective-review.md), [PD.METHOD.002](../03-methods/PD.METHOD.002-learner-method.md)
- Source: [Learner Diagnostic Map](https://systemsworld.club/t/karta-diagnostiki-uchenika/26015)
- [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

> 11 December 2026 — The document was aligned with PD.METHOD.074. PD.METHOD.074 became the sole producer, and PD.METHOD.010 and PD.METHOD.002 became sources of observations. The revision introduced four concepts: dimension, minimal map, friction point, and primary constraint. It limited the existence criteria to the requirements for a minimal map: a date, one assessed dimension, and one primary constraint. Examples from records, causes, the next step, and the reassessment condition moved to the quality criteria. The minimal structure was updated to match the method. Earlier wording appears in "Removed During Revision, Placement Undecided (for the Author)."
> 17 December 2026 — The pack author approved the text.

