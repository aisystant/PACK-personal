---
created: 2026-05-15
id: PD.METHOD.031
kind: Method
last_updated: 2026-08-25
name: Node Tree and bh/cp Views
name_en: Node Tree and bh/cp Views
related:
  fails_with:
  - PD.FAIL.077
  formalizes:
  - PD.FORM.089
  produces:
  - PD.WP.017
  see_also:
  - PD.D.148
  - PD.D.151
  - PD.D.152
  - PD.D.153
  uses:
  - PD.FORM.089
  - PD.WP.017
sota: hypothesis
sources:
- PD.FORM.089 v5.0.1
status: draft
summary: The method separates the tree of development nodes, automatically observed
  bh characteristics, and diagnostic cp slices. The W/M1–M4 instructional labels do
  not replace RCS fields.
tags:
- model-structure
- node-tree
- bh
- cp
- form-089
- creator-model
- curriculum-design
valid_from: 2026-05-15
---

# [PD.METHOD.031] Node Tree and bh/cp Views

## Definition

The method keeps three independent views of one development system:

| View | Question |
|---|---|
| Node tree | What is being developed? |
| `bh.*` characteristics | What behavior does the Attestor observe automatically? |
| `cp.*` slices | What potential does the Diagnostician assess at a given moment? |

Use the W/M1–M4 instructional labels from PD.FORM.094 to design learning content. They are not fields in the current RCS and do not replace `bh.*` or `cp.*`.

## Purpose

Use the method to:

- Keep the program's instructional structure from becoming a second way to calculate the mastery stage.
- Identify the development node from observations without confusing an event with a diagnostic assessment.
- Design the guide around what the learner develops, not around data field names.

## Inputs

| Input | Description | Required? |
|---|---|:---:|
| Normative schema | PD.FORM.089 v5.0.1 with 7 `bh.*` characteristics and 13 `cp.*` slices | Yes |
| Behavioral events | Canonical Activity Hub events | For automated measurement |
| Diagnostic dialogue | Answers, artifacts, assessment date, and confidence | For `cp.*` |
| Learning task | What needs to change in a practice or project | For content design |

## Node Tree

```
Person (Pilot)
├── Organism
└── Personality
    ├── Thinking Mastery
    └── Applied Mastery
        ├── Self-Development Mastery
        ├── IWE Management Mastery
        ├── IWE Creation Mastery
        └── Professional and Other Masteries

IWE (Machine)
├── Repositories
├── Environment
└── Agents
```

The Personal Development Program focuses on Thinking Mastery, Self-Development Mastery, IWE Management Mastery, and IWE Creation Mastery. A personal project remains an external task where the learner applies these masteries and produces verifiable evidence. It does not become a fifth internal IWE node.

## Two Measurement Views

### Behavior: 7 `bh.*`

The Attestor calculates `bh.sys/inv/met/awr/agn/scl/stb` from events. These characteristics show frequency, volume, stability, and other observable aspects of behavior. They yield a recommended mastery stage but do not replace the Diagnostician.

### Potential: 13 `cp.*`

The Diagnostician uses rubrics to assess `cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj`. The core slices for stages 1–4 are `cp.rhy/wld/skl/int`. The `cp.agt` slice can block only the 4→5 transition. The other slices are informational.

**Do not project directly between views:** An event does not create a `cp.*` value, and an answer in a dialogue does not create a `bh.*` value. If the views disagree, lower confidence or investigate the discrepancy.

## Application Contract

| Mapping | Constraint |
|---|---|
| Real task → development node | Name what the learner develops, not the indicator code. |
| Development node → `bh.*` | The behavior must be observable over time. |
| Development node → `cp.*` | The Diagnostician uses a rubric to assess quality or potential. |
| Node → Method and Work Product | Applying the Method to a real task produces evidence the learner can show. |
| Profile → mastery stage | Only the composition rule in PD.FORM.089 applies. This method does not calculate the stage with a separate formula. |

## Outputs (Work Products)

| Output | Link | Description |
|---|---|---|
| Learner Diagnostic Map | [PD.WP.017](../04-work-products/PD.WP.017-learner-diagnostic-map.md) | Node, independent `bh.*` and `cp.*` values, confidence, bottleneck, and transition blocker |

## Roles Involved

| Role | Responsibility |
|---|---|
| Diagnostician | Assesses `cp.*` and records how recent the assessment is and how confident it is. |
| Attestor | Calculates `bh.*` using only permitted events. |
| Navigator | Selects the focus for the quarter based on the confirmed Profile. |
| Tailor | Selects a Method and Work Product for the development node. |

## Key Distinctions

- [D.152](../01-domain-contract/01B-distinctions.md#d152-node-axis-slice-characteristic): A node, an axis, a `bh` characteristic, and a `cp` slice answer different questions.
- [D.151](../01-domain-contract/01B-distinctions.md#d151-slice-vs-slot): `cp.*` denotes slices in the current RCS. “W/M1–M4 slot” is older or instructional terminology.
- [D.153](../01-domain-contract/01B-distinctions.md#d153-agency-as-gate-vs-developmental-node): Agency is a condition for transition, not a separate category of learning content.

## Failure Modes

| Failure Mode | Reference |
|---|---|
| A list of letter codes passes for an Architecture without explaining the questions or relationships. | [PD.FAIL.077](../05-failure-modes/PD.FAIL.077-enumeration-not-architecture.md) |
| The system automatically copies `bh.*` values into `cp.*`. | This violates the independence of the Attestor and the Diagnostician under PD.FORM.089. |
| The system treats the M1–M4 instructional labels as current RCS fields. | This reintroduces the superseded schema and causes consumers to disagree. |

## SoTA Status

**Status:** `hypothesis`.

**Basis:** The structure aligns with PD.FORM.089 v5.0.1, but independent diagnostic assessments have yet to confirm that it works well for collaboration among the Diagnostician, Navigator, and Tailor.

**Review criterion:** After two assessors complete at least five diagnostic assessments, check whether they distinguish nodes, `bh.*`, and `cp.*` consistently. Upgrade the status if they can reproduce the distinction. Revise the method if users still substitute one layer for another.

## Bias-Annotation

| Bias | Direction of distortion |
|---|---|
| The indicator code replaces what the learner develops. | A ready-made label such as `cp.rhy` can look like the substance of the rubric, even though it only identifies a way to assess it. |
| An observable event carries too much weight. | A commit or a count of hours is mistaken for proof of depth and automatically raises a `cp.*` assessment. |
| Old instructional labels are mistaken for the runtime schema. | W/M1–M4 are useful for discussing content, which makes it easy to slip them back into mastery-stage formulas. |

---

> The model migrated from Node Tree + W/M1–M4/IT/A to independent `bh.*` and `cp.*` views on 25 August 2026.

