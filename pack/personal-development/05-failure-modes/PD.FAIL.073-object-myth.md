---
category: distinction-confusion
created: 2026-05-20
id: PD.FAIL.073
last_updated: 2026-05-20
name: Object Myth — O-O as 'Natural' Perception
related:
  applies_to:
  - MIM.M.021
  - MIM.M.022
  violates: []
severity: major
status: active
summary: Failure mode from BORO Methodology.
trust: hypothesis
type: methodological
---

# [PD.FAIL.073] Object Myth — O-O as 'Natural' Perception

> Failure mode drawn from BORO Methodology (Partridge, 1996 onward). Status: **hypothesis**.

---

# PD.FAIL.073: Object Myth — O-O as 'Natural' Perception

## Failure mode description

The **Object Myth** is the widespread claim (Jacobson 1994 and others) that people “naturally see the world in terms of objects” and that moving to O-O modelling is therefore “simple.” **This is a mistake.** People typically see the world in terms of **entities with attributes** (the entity paradigm): a “red car” is a “car (entity) + redness (attribute),” not a “red-car (object).”

## Why this is a failure mode

1. **It hides the cognitive work.** When O-O advocates say “it is natural,” they treat the hard part as trivial: unlearning the entity-based way of seeing and building an object-based one. Teams underestimate the training they need, encounter project failures, and blame the technology.
2. **It blocks learning.** If the paradigm is “already obvious,” there is nothing to teach. In practice, the shift requires “substantial re-learning” (Partridge), comparable to moving from arithmetic to algebra.
3. **It creates a “halfway house”** (O-O Halfway House, Figure P.3 in the original source): teams apply O-O tools without changing how they see entities. The code is object-oriented in syntax but entity-based in meaning. The result is an O-O system with an object-oriented exterior and entity-based internals.
4. **It prevents business object re-engineering.** If teams assume the current model is already “object-oriented by nature,” they see no need for re-engineering. As a result, they never achieve real Compacting (DP.SOTA.021).

## Signs

- In pattern discussions: “That is obvious” or “That is natural.”
- In O-O systems: domain objects map one-to-one to relational database tables. Teams treat Active Record as dogma rather than as a pattern.
- In analysis: the model is an ER diagram redrawn as a UML class diagram. The pattern stays the same; only the names change.
- In training: O-O beginners start coding right away and skip modelling. Courses teach syntax, not the paradigm.

## Counterexample (Cook & Daniels)

Physical interactions do not follow an “object.method()” structure: a cup does not invoke drink() on the lips, and a hand does not invoke grasp() on a handle. The claim that “the real world consists of encapsulated resources with predefined access procedures” is a programming convention, not a description of how people perceive the world.

## What to do instead

1. **Recognize the paradigm shift.** Moving from entities to objects means re-engineering how you see the domain, not simply noticing something obvious.
2. **Do Business Modelling before System Modelling** (DP.D.063). Having Java classes does not mean you model the domain using the object paradigm.
3. **Apply DP.M.031** (Re-engineering via Reverse + Forward). It gives you an explicit path from an entity-based view to an object model without assuming the shift is obvious.
4. **Teach the paradigm, not the syntax.** Allow as much time to change how people think as you allow for learning the tools.

## Related entries

- **DP.D.063** Business Modelling ≠ System Modelling — the underlying Distinction.
- **DP.SOTA.022** Modelling Paradigm History — why the entity-based view is so deeply rooted.
- **DP.SOTA.021** Compacting — what the Object Myth prevents.
- **DP.M.031** Re-engineering via Reverse + Forward — a Method for avoiding this failure mode.
- **DP.FM.005** Model-Reality Drift — a related but distinct failure mode: a mature model falls out of step with a changing reality.

## Trust

Verified. O-O critics in the 1990s (Cook & Daniels) provide empirical support. BORO practice independently corroborates it.

