---
category: distinction-confusion
created: 2026-05-20
id: PD.FAIL.075
last_updated: 2026-05-20
name: Magic Rabbits — Re-engineering by Intuition with Hidden Workings
related:
  applies_to:
  - MIM.M.021
  - MIM.M.022
  violates: []
severity: critical
status: active
summary: Failure mode from the BORO Methodology.
trust: hypothesis
type: methodological
---

# [PD.FAIL.075] Magic Rabbits — Re-engineering by Intuition with Hidden Workings

> Failure mode from the BORO Methodology (Partridge, 1996 onward). Status: **hypothesis**.

---

# PD.FAIL.075 — Magic Rabbits — Re-engineering by Intuition with Hidden Workings

## Pattern

The modeler or re-engineer produces a final schema without showing the intermediate reasoning steps. To the reviewer, it looks like pulling rabbits out of a hat: the results appear, but the reasoning stays hidden.

## Symptoms

- The report does not show the transitions from source object → intermediate hypothesis → check → decision.
- The reviewer cannot identify **which step** contains an error. They can only accept or reject the result as a whole.
- When asked, “Why this entity rather than another?” the modeler answers, “Intuition” or “Experience.”
- Another modeler works through the same case and gets a different result.

## Test

“Can an independent reviewer follow my steps from the source material to the final model and pinpoint any step where I made an error?”

- No → Magic Rabbits
- Yes → sound modeling

## Why it happens

1. An experienced modeler quickly sees the pattern and skips explaining the steps.
2. The old paradigm (entity) shapes the model without the modeler realizing that the shape is already a choice.
3. The author skips intermediate steps because they seem obvious.

## How to prevent it

- When re-engineering, follow **every step** of the systematic method, even when the answer seems clear.
- Record the reasoning in reports using this sequence: source signal → identification → re-engineering → sign in the model.
- During review, require **visible working steps**, not just the final schema.
- Be especially strict when you start working in a new paradigm. Intuition is unreliable there.

## Related items

- DP.FM.013 (conservative-rewrite-failure) produces a similar result through a different mechanism.
- Applies to data migration, legacy re-engineering, Pack modeling, and ArchGate justifications.

