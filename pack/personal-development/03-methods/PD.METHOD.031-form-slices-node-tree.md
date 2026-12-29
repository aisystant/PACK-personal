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
summary: The method separates the tree of nodes to develop, automatically observed
  bh characteristics, and diagnostic cp slices. The W/M1–M4 teaching labels do not
  replace RCS fields.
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

The method keeps three views of the same development system independent:

| View | Question |
|---|---|
| Node tree | What develops? |
| `bh.*` characteristics | What behavior does the Attestor observe automatically? |
| `cp.*` slices | What potential does the diagnostician assess at a given time? |

Use the W/M1–M4 teaching labels from PD.FORM.094 to design learning content. These labels are not fields in the current RCS and do not replace `bh.*` or `cp.*`.

## Purpose

Use this method to:

- keep the program's teaching structure from becoming a second way to calculate the stage;
- identify the node to develop from observations without confusing an event with a diagnostic assessment;
- design the guide around what develops, not around the name of a data field.

## Inputs

| Input | Description | Required? |
|---|---|:---:|
| Normative schema | PD.FORM.089 v5.0.1 with 7 `bh.*` characteristics and 13 `cp.*` slices | Yes |
| Behavioral events | Canonical Activity Hub events | For automated calculation |
| Diagnostic dialogue | Answers, artifacts, assessment date, and confidence | For `cp.*` |
| Learning task | What needs to change in a practice or project | For learning content design |

## Node Tree

```
Person (Practitioner)
├── Organism
└── Personality
    ├── Thinking mastery
    └── Applied mastery
        ├── Self-development mastery
        ├── IWE management mastery
        ├── IWE creation mastery
        └── Professional and other forms of mastery

IWE (IWE machine)
├── Repositories
├── Environment
└── Agents
```

The Personal Development (LR) program focuses on thinking mastery, self-development mastery, IWE management mastery, and IWE creation mastery. The personal project remains an external task where the learner applies what they learn and leaves verifiable evidence. It does not become a fifth internal IWE node.

## Two Measurement Views

### Behavior: 7 `bh.*`

The Attestor calculates `bh.sys/inv/met/awr/agn/scl/stb` from events. These characteristics show frequency, volume, stability, and other observable aspects of behavior. They provide a recommended stage but do not replace the diagnostician.

### Potential: 13 `cp.*`

The diagnostician assesses `cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj` using rubrics. The core slices for stages 1–4 are `cp.rhy/wld/skl/int`. Only the transition from stage 4 to stage 5 can be blocked by `cp.agt`. The remaining slices are informational.

**Do not project directly between views:** an event does not create a `cp.*` value, and an answer in a dialogue does not create a `bh.*` value. A discrepancy between the two views lowers confidence or calls for clarification.

## Usage Contract

| Relationship | Constraint |
|---|---|
| Real task → node to develop | Name the node by what develops, not by an indicator code |
| Node to develop → `bh.*` | Behavior must be observable over time |
| Node to develop → `cp.*` | The diagnostician uses a rubric to assess quality or potential |
| Node → method and work product | Applying the method to a real task leaves evidence that the learner can show |
| Profile → stage | Only the composition rule in PD.FORM.089 applies. This method does not use a local formula to calculate the stage |

## Outputs (Work Products)

| Output | Reference | Description |
|---|---|---|
| Learner Diagnostic Map | [PD.WP.017](../04-work-products/PD.WP.017-learner-diagnostic-map.md) | Node, independent `bh.*` and `cp.*` values, confidence, bottleneck, and transition blocker |

## Roles Involved

| Role | Responsibility |
|---|---|
| Diagnostician | Assesses `cp.*` and records how recent the assessment is and how much confidence it warrants |
| Attestor | Calculates `bh.*` only from permitted events |
| Navigator | Chooses the quarterly focus based on the confirmed profile |
| Tailor | Selects a method and a work product for the node to develop |

## Key Distinctions

- [D.152](../01-domain-contract/01B-distinctions.md#d152-node-axis-slice-characteristic): a node, an axis, a `bh` characteristic, and a `cp` slice answer different questions.
- [D.151](../01-domain-contract/01B-distinctions.md#d151-slice-vs-slot): `cp.*` denotes slices in the current RCS. The term “W/M1–M4 slot” comes from an earlier schema or from teaching materials.
- [D.153](../01-domain-contract/01B-distinctions.md#d153-agency-as-gate-vs-developmental-node): agency is a condition for transition, not a separate category of learning content.

## Failure Modes

| Failure mode | Reference |
|---|---|
| A list of letter codes passes for architecture without showing the questions they answer or how they relate | [PD.FAIL.077: Listing Methods Instead of Presenting an Architecture Concept](../05-failure-modes/PD.FAIL.077-enumeration-not-architecture.md) |
| Someone automatically copies `bh.*` values into `cp.*` | This violates the independence of the Attestor and the diagnostician under PD.FORM.089 |
| Someone treats the M1–M4 teaching labels as current RCS fields | This brings back a superseded schema and causes consumers to diverge |

## SoTA Status

**Status:** `hypothesis`.

**Basis:** The structure aligns with PD.FORM.089 v5.0.1, but a series of independent assessments has yet to confirm that the structure helps the diagnostician, navigator, and tailor work together.

**Review criterion:** After two assessors carry out at least five assessments, check whether they distinguish nodes, `bh.*`, and `cp.*` in the same way. Raise the status if they can reproduce the distinction. Revise the method if users still substitute one layer for another.

## Bias-Annotation

| Bias | Direction of distortion |
|---|---|
| An indicator code takes the place of what develops | A ready-made label such as `cp.rhy` can look like the substance of the rubric, even though it only identifies a way to assess it |
| Visible events carry too much weight | An assessor mistakes a commit or a count of hours for evidence of depth and automatically raises a `cp.*` score |
| Old teaching labels pass for the runtime schema | W/M1–M4 make learning content easy to discuss, so they slip back into stage formulas unnoticed |

---

> Migration from Node Tree + W/M1–M4/IT/A to independent `bh.*` and `cp.*` views: 25 August 2026.

