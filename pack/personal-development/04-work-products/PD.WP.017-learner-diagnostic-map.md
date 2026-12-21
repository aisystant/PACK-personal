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
summary: 'Learner Diagnostic Map: an assessment of where a person stands across five
  dimensions (states, beliefs, habits, environment, and characteristics). It records
  friction points and names one primary constraint. PD.METHOD.074 produces the map
  and updates the dated version monthly and when a trigger event occurs.'
---

# [PD.WP.017] Learner Diagnostic Map

---

## Definition

The **Learner Diagnostic Map** is a written assessment of where a person stands across five dimensions of development: states, beliefs, habits, environment, and characteristics. It names the current primary constraint, a concept from Goldratt's Theory of Constraints (TOC). This is the constraint that most limits the person's progress toward becoming a professional learner.

[Self-Diagnostics by Map (PD.METHOD.074)](../03-methods/PD.METHOD.074-self-diagnostics-by-map.md) produces the map. [Daily Reflective Role-Product Review (PD.METHOD.010)](../03-methods/PD.METHOD.010-daily-reflective-review.md) and the Learner Work from the [Learner Method (PD.METHOD.002)](../03-methods/PD.METHOD.002-learner-method.md) provide observations but do not update the map. Each version has a date. Comparing consecutive versions shows whether the primary constraint has shifted.

**Map concepts** (defined in PD.METHOD.074):
- **Dimension** — one of five aspects of a person's current position: states, beliefs, habits, environment, or characteristics. A complete map assesses all five.
- **Minimal map** — a dated map with at least one assessed dimension and one named primary constraint. A minimal map is enough to start the correction cycle. The map becomes more detailed as the learner practices within the cycle.
- **Friction point** — a recurring point where work or development stalls, visible in records from the period. Each friction point has a recorded cause: an internal skill gap, an external constraint (method, tool, access, or workload), or "not yet distinguished — more observation needed."
- **Primary constraint** — the one friction point that most limits development right now. It belongs to one dimension, and the map records a condition for revisiting the conclusion.

The Learner Diagnostic Map is NOT:
- A test score (a test measures knowledge; the map assesses where the learner stands in their development)
- A learning plan (a plan prescribes what to do; the map diagnoses where the learner stands)
- A progress tracker (a tracker measures completion; the map identifies the primary constraint)
- A personality profile (a profile describes traits as fixed; the map identifies constraints that can shift)
- A mastery profile from a diagnostician (an external assessment of the Mastery stage is a separate product; self-assessment does not determine the stage, [D.156](../01-domain-contract/01B-distinctions.md#d156-stage-as-behavior-mode))

---

## Purpose

| Function | Description |
|----------|-------------|
| **Identifying the primary constraint** | Finds the one factor that most limits development right now |
| **Prioritization** | Focuses effort on the constraint that offers the most leverage instead of trying to address everything at once |
| **Designing the Development Trajectory** | Uses the learner's current position and gaps as the basis for an individual Development Trajectory |
| **Self-awareness** | Makes hidden constraints (beliefs, memes, states) visible and names them |
| **Observation over time** | Shows how the primary constraint shifts as the learner develops, provided the map is updated regularly |

---

## Produced By

| Method | Note |
|--------|------|
| [PD.METHOD.074 Self-Diagnostics by Map](../03-methods/PD.METHOD.074-self-diagnostics-by-map.md) | Creates a minimal map and updates it monthly or when work continues without a change in the learner's position |

### Observation Sources

These methods do not create or update the map. Their records serve as input to the "Gather records and list friction points" step of PD.METHOD.074.

| Method or product | What it provides |
|-------------------|------------------|
| [PD.METHOD.010 Daily Reflective Role-Product Review](../03-methods/PD.METHOD.010-daily-reflective-review.md) | Records of what limited progress during the day |
| [PD.METHOD.002 Learner Method](../03-methods/PD.METHOD.002-learner-method.md), [PD.WP.002 Learner Work](./PD.WP.002-learner-works.md) | Learner Work, including entries from [Self-Observation in the Moment (PD.METHOD.016)](../03-methods/PD.METHOD.016-self-diagnostics.md) |
| [PD.METHOD.012 Day Rhythm](../03-methods/PD.METHOD.012-day-rhythm.md) | Day Close and Week Close records |

---

## Used By

| Consumer | How it uses the map |
|----------|---------------------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Uses the primary constraint to choose development actions for the week |
| [PD.METHOD.074 Self-Diagnostics by Map](../03-methods/PD.METHOD.074-self-diagnostics-by-map.md) | Uses the previous version as input for the next update and compares versions to see whether the constraint has shifted |
| Follow-up methods for the primary constraint: correction cycle (LMS.M.045), [PD.METHOD.069 Style Change](../03-methods/PD.METHOD.069-style-change.md), [PD.METHOD.022 State Management](../03-methods/PD.METHOD.022-state-management.md) | Use the named constraint and the next step. Build the missing skill, change the environment to address an external constraint, or use State Work to address a state-related constraint. |
| Mentor / Master | Uses the map to give the learner targeted feedback |
| Digital Twin (planned) | Uses structured data from the map for AI-assisted personalization |

---

## Existence Criteria

| Criterion | Check |
|-----------|-------|
| **Written document** | The map exists as a file, not just in the learner's head |
| **Version date** | The map version has a date |
| **At least one assessed dimension** | The minimal map contains an assessment for at least one dimension |
| **Named primary constraint** | The map explicitly names one current primary constraint |
| **Subjective rating** | The map marks each assessed dimension as satisfactory or unsatisfactory |

The existence criteria match the minimal map in PD.METHOD.074: a date, at least one assessed dimension, and one named primary constraint. An example from a record, friction points with recorded causes, and a next step are quality criteria for the version after the first cycle.

**Existence check**: After reading the map, can a Mentor tell (1) where the learner stands now and (2) what limits them most?

---

## Quality Criteria

The quality criteria apply to the version after the first cycle. A minimal map does not need to meet them.

| Criterion | Description | How to check |
|-----------|-------------|--------------|
| **Hierarchical order** | Check lower-level constraints before higher-level ones | The map assesses states before characteristics |
| **Grounded in observations** | Ratings refer to observable data (behavior or artifacts), not an abstract self-image | Each rating has a concrete example from a record, such as a self-observation entry or a Day Close or Week Close record |
| **One primary constraint** | Name one primary constraint instead of listing everything that needs work | The "Primary constraint" section names exactly one constraint |
| **Constraint selected from friction points** | Choose the primary constraint from the listed friction points | The primary constraint appears in the list of friction points, and the map assigns it to a dimension |
| **Recorded cause** | Record a cause for every friction point | The cause is a skill gap, an external constraint, or "not yet distinguished" |
| **Next step** | Specify at least one method or action for the named primary constraint | A Mentor can tell from the map what action the learner proposes next |
| **Revisit condition** | Record what would prompt a reassessment of the primary constraint | The primary constraint has a revisit condition |
| **Completeness** | Assess all five dimensions: states, beliefs, habits, environment, and characteristics | Each dimension has at least one assessment. Completeness is not required to start the cycle. |
| **Regular updates** | Update the version monthly and when a trigger event occurs | The map has a version no more than one month old |
| **Honesty** | Include uncomfortable truths, such as unproductive memes and harmful habits | Some items have an "unsatisfactory" rating |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Hierarchical table** | Five rows (states, beliefs, habits, environment, and characteristics) with ratings and a marker for the primary constraint |
| **Structured Markdown** | One section per dimension with a rating, an example from a record, and a recommended action |
| **Exocortex note** | A regularly updated note in the personal strategy Repository |

### Minimal Structure

```
Version date: ...

## Dimensions
### [Dimension: states / beliefs / habits / environment / characteristics]
Rating: [satisfactory / unsatisfactory]
Example from a record: ...
(minimal map: at least one dimension; complete map: all five)

## Friction points
- [Friction point] — records: ... — cause: [skill gap / external constraint / not yet distinguished]

## Primary constraint
Constraint: [friction point] (dimension: ...)
Why: ...
Revisit condition: ...
Next step: ...
```

---

## Antipatterns

| Antipattern | Why it is a problem |
|-------------|---------------------|
| Everything is unsatisfactory | Without priorities, the learner spreads their effort across all dimensions |
| No primary constraint | The map becomes a passive description and does not focus action |
| Only positive ratings | Self-deception hides real constraints |
| One update and no further review | The primary constraint shifts over time, so a stale map misleads the learner |
| Template copied without personal details | Generic assessments miss individual constraints |
| Lower levels skipped | Working on characteristics while states are unstable wastes effort |
| Constraint without a next step | The map names the constraint but does not lead to action or change |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.005 Dissatisfaction List](./PD.WP.005-dissatisfaction-list.md) | Dissatisfactions can indicate which dimension contains the primary constraint |
| [PD.WP.006 Strategy (Document)](./PD.WP.006-strategy.md) | Makes the primary constraint the main focus of development |
| [PD.WP.008 Self-Development Mastery Progress](./PD.WP.008-mastery-progress.md) | Provides Mastery progress data for assessing the characteristics dimension |
| [PD.WP.002 Learner Work](./PD.WP.002-learner-works.md) | Provides records from the period, including entries from Self-Observation in the Moment, as input to the map update |

---

## Failure Modes

| Failure mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |
| High Agency Without Mastery: optimizing something that is not the constraint | PD.FAIL.023 |

---

## Removed Wording Pending Author Review

- Previous wording in the "Produced By" table:
  - "[PD.METHOD.002 Learner Method] — Created as part of systematic learning practice; self-diagnosis"
  - "[PD.METHOD.010 Daily Reflective Role-Product Review] — Updated through daily reflection on what constrained progress"
  - "[PD.METHOD.074 Self-Diagnostics by Map] — Monthly map update" (the current row also specifies an event trigger)
- Previous "References" entry: "Produced by: PD.METHOD.002, PD.METHOD.010."

- Existence criterion "**Five dimensions assessed** — States, beliefs, habits, environment, characteristics -- each has at least one assessment." This is now the "Completeness" quality criterion.

- Existence criterion "**Bottleneck named** — One dimension is explicitly identified as current primary constraint" (now "Named primary constraint": the map names one constraint, not necessarily an entire dimension).
- Existence criterion "**Subjective rating** — Each dimension rated as satisfactory or unsatisfactory" (now applies only to assessed dimensions; one is enough for the minimal map).
- Existence criterion "**Actionable** — For the named bottleneck, at least one method or action is specified" (now the "Next step" quality criterion).
- Existence check "Can a mentor read this map and understand (1) where the learner is now, (2) what constrains them most, and (3) what the proposed next action is?" (item (3) is now part of the "Next step" quality criterion).
- Quality criterion "**Evidence-based** … — Each rating has concrete example" (now specifies which records count as examples).
- Quality criterion "**Single bottleneck** … — Bottleneck section names exactly one dimension" (the current criterion requires exactly one named constraint).

- Quality criterion "**Updated periodically** — Reviewed at least at strategizing sessions — Timestamp of last update present."

- Previous minimal structure:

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

The previous structure treats the primary constraint as an entire dimension ("Primary constraint: [dimension name]"). In PD.METHOD.074, the primary constraint is a friction point assigned to a dimension. The author decides which wording is correct.

---

## References

- Produced by: [PD.METHOD.074 Self-Diagnostics by Map](../03-methods/PD.METHOD.074-self-diagnostics-by-map.md); observation sources: [PD.METHOD.010 Daily Reflective Role-Product Review](../03-methods/PD.METHOD.010-daily-reflective-review.md), [PD.METHOD.002 Learner Method](../03-methods/PD.METHOD.002-learner-method.md)
- Source: [Learner Diagnostic Map](https://systemsworld.club/t/karta-diagnostiki-uchenika/26015)
- [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

> On 11 December 2026, the pilot decided that only PD.METHOD.074 produces the map and that PD.METHOD.010 and PD.METHOD.002 provide observations. The map adopted the method's concepts of dimension, minimal map, friction point, and primary constraint. The existence criteria were reduced to the minimal map requirements: a date, one assessed dimension, and one named primary constraint. An example from a record, a recorded cause, a next step, and a revisit condition became quality criteria. The minimal structure was updated to match the method. Earlier wording appears under "Removed Wording Pending Author Review".
> On 17 December 2026, the author confirmed the text, including the monthly update schedule.

