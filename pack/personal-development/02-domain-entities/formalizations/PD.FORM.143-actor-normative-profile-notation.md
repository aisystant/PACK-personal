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
summary: 'Notation for actor normative profiles: NORM.<axis>.<state>.<chr>. Nine families
  of characteristics (A–I) span eight qualification levels (Learner-1 through Actor-4).
  The notation applies across six axes, with Competence as the primary axis. “At least
  N” means the norm sets a lower bound, not a single target value. SoTA delivery methods
  use rung-1 levers. The notation extends PD.FORM.080 from normative states to characteristics.'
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

Use this notation to record normative requirements for an actor's characteristics at each qualification level.

## Notation format

```
NORM.<axis>.<state>.<chr>
```

- `<axis>` — one of six applicability axes. The primary axis is Competence.
- `<state>` — one of eight qualification levels: Learner-1, Learner-2, ... Actor-4.
- `<chr>` — the identifier of a characteristic in one of the families A–I.

## Structure: Nine families of characteristics (A–I)

The families cover different aspects of the actor. The draft `characteristics-by-state-draft.md` contains the full registry.

## “At least N” semantics

The norm sets a **lower bound** for the characteristic, not a single target value:
- An actor at this level consistently produces results **at least as good as N**.
- There is no upper bound. Exceeding the norm does not require a profile revision.
- To test reliability, check that results consistently meet or exceed the lower bound rather than alternating between very good and poor results.

In SRE, similarly, reliability means low variance around the norm, not the highest peak value.

See also [D.186]/[D.187] in 01B-distinctions.md. They formalize the same pair, “lower bound / low variance,” as separate Distinctions.

## SoTA delivery methods

Actors develop these characteristics by reusing rung-1 levers they have already mastered, without redefining them.

## Relationship to PD.FORM.080

PD.FORM.080 describes normative **states** in a matrix of qualification levels × six directions.

PD.FORM.143 specifies the **characteristics** within each state. It draws them from nine families and records them using NORM.axis.state.chr. The two levels of description complement each other.

