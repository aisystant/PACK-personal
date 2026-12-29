---
domain: personal-development
epistemic_stage: empirical
id: PD.METHOD.054
last_updated: 2026-12-11
name_en: Deterministic Assignment Routing by Stage (IR=0 Invariant)
related:
  context:
  - PD.METHOD.018
  - PD.METHOD.025
  - PD.FORM.089
  work_product:
  - PD.WP.003
summary: 'Route personal guide assignments across 12 stages using weight tables for
  Personal Development (LR), Work Development (RR), and Research Development (IR).
  Invariant: IR assignments have a weight of 0 at stages 1–11, before specialist (rung
  12). One input (cp.stage + msh_qual) maps to one rung. Sort the candidates by weight
  and select the first suitable assignment without an LLM.'
trust: observed
type: method
valid_from: 2026-06-19
---

# PD.METHOD.054 — Deterministic Assignment Routing by Stage (IR=0 Invariant)

## Description

Route personal guide assignments across three programs: Personal Development (LR), Work Development (RR), and Research Development (IR). Use weight tables based on the mastery stage to select an assignment deterministically without an LLM.

**IR invariant:** The weight for IR assignments is 0 at stages 1–11 and starts to increase only at rung 12 (specialist). Research Development means advancing the state of the art. It requires mastery at the Professional degree or higher. Assigning IR tasks earlier has no effect rather than a negative effect.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Deterministic routing ↔ flexible priorities | Step 4 of IPO sorts candidates by weight and selects the first suitable assignment. This makes selection predictable without relying on LLM judgment, but it can miss exceptions that a review of the context might catch. |
| Protection against ineffective assignments ↔ motivation for advanced participants | The invariant keeps the IR weight at 0 below rung 12 to avoid ineffective assignments (see the rationale in Description). A participant who is ready for research below rung 12 does not get an IR assignment until they formally advance. |
| Weight table stability ↔ keeping the program current | The applicability test enforces the invariant that the IR weight is 0 for cp.stage < 5. The LR/RR/IR weight tables (program_weights.py) can still become outdated even if the invariant holds. |

## IPO

**Input:** cp.stage (1–5) + msh_qualification map to rung_id (1–12) through _MSH_TO_RUNG.

**Processing:**
1. Determine rung_id from cp.stage.
2. Check whether rung >= 12. If not, set the IR weight to 0 and exclude IR assignments.
3. Select candidates with a weight > 0 from the three LR/RR/IR weight tables.
4. Sort the candidates by weight and select the first suitable assignment.

**Output:** One assignment of type LR, RR, or IR, selected deterministically.

## Applicability Test

"Does the IR weight equal 0 when cp.stage < 5?"
- Yes → the invariant holds.
- No → the table violates the invariant.

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. This section does not repeat "Failure Modes": that section covers what can go wrong; this one covers what draws attention away._

| Bias | Direction of distortion |
|------|--------------------------|
| Code over substance | The developer or analyst shifts attention from checking the invariant itself (the applicability test asks whether the IR weight is 0) to checking whether the code runs (assignment_selector.py). A working implementation can leave the underlying question unanswered: is the rung mapping correct? |
| Treating rung 12 as a formality | Attention shifts to whether the weight table exists, rather than whether rung 12 (specialist) is the right threshold for research assignments. |

## Related Items

- PD.METHOD.018 — Composing a Scope-Level Document (context for the three LR/RR/IR programs)
- PD.FORM.089 §6.1 — stage diagnosis (determining cp.stage)
- Implementation: `DS-autonomous-agents/assignment_selector.py` + `program_weights.py`

---

> 23 July 2026 — The card moved to an expanded format with Forces and Bias-Annotation. Reference template: `pack/_template/03-methods/_method-card-template.md`.

