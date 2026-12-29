---
created: 2026-07-09
epistemic_stage: hypothesis
id: PD.FORM.143
name: Actor normative profile notation (NORM.axis.state.chr)
related:
  extends:
  - PD.FORM.080
  uses:
  - PD.FORM.003
  - PD.FORM.002
status: draft
summary: '"Notation for actor normative profiles: NORM.<axis>.<state>.<chr>. Nine
  characteristic families (A-I) span eight qualification degrees (Learner-1 through
  Actor-4). The notation applies across six axes; Competence is the primary axis.
  ''At least N'' means the norm sets a lower bound, not a point target. State-of-the-art
  methods use rung-1 levers to achieve the required characteristics. This notation
  extends PD.FORM.080 from normative states to characteristics."'
tags:
- normative-profile
- actor-development
- qualification
- NORM-notation
- characteristics
trust:
  F: 2
  G: domain
  R: 0.5
type: domain-entity
---

# PD.FORM.143 — Actor normative profile notation (NORM.axis.state.chr)

## Purpose

This notation records normative requirements for an actor's characteristics at each qualification degree.

## Notation format

```
NORM.<axis>.<state>.<chr>
```

- `<axis>` — one of six axes of applicability (Competence is the primary axis)
- `<state>` — one of eight qualification degrees (Learner-1, Learner-2, ... Actor-4)
- `<chr>` — the identifier of a characteristic from one of the A-I families

## Structure: nine characteristic families (A-I)

The families cover different aspects of the actor. The draft `characteristics-by-state-draft.md` contains the full registry.

## Semantics of "at least N"

The norm sets a **lower bound** for a characteristic, not a point target:
- An actor at this stage consistently produces results **at least as good as N**.
- There is no upper bound. Exceeding the norm does not require a profile revision.
- The reliability test checks whether results consistently stay above the lower bound rather than swinging between very good and poor.

The SRE analogy: reliability means low variance around the norm, not a high peak value.

See also [D.186]/[D.187] in 01B-distinctions.md, which formalize the same pair, "lower bound / low variance," as separate distinctions.

## State-of-the-art methods for achieving the required characteristics

Actors use rung-1 levers they already master to achieve the required characteristics. They improve using familiar tools without redefining the levers.

## Relation to PD.FORM.080

PD.FORM.080 describes normative **states** by stage and six directions in a stage × direction matrix.

PD.FORM.143 adds detail: each state contains a set of **characteristics** from the nine families, written in NORM.axis.state.chr notation. The two descriptions operate at different levels and do not compete.

