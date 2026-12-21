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
summary: 'Routes personal guide assignments using LR/RR/IR weight tables across 12
  mastery stages. Invariant: IR assignments have zero weight on rungs 1–11, below
  the specialist stage (rung 12). One input (cp.stage + msh_qual) maps to one rung.
  The method sorts the candidates and selects the first suitable assignment without
  an LLM.'
trust: observed
type: method
valid_from: 2026-06-19
---

# PD.METHOD.054 — Deterministic Assignment Routing by Stage (IR=0 Invariant)

## Description

The method routes personal guide assignments across three development programs (LR/RR/IR). It uses weight tables based on the mastery stage to select an assignment deterministically, without an LLM.

**IR invariant:** IR assignments (research development, which creates new SoTA) have zero weight on rungs 1–11. Their weight starts to increase only at rung 12 (specialist). IR requires mastery at the Professional level or higher. Assigning IR work earlier has no effect rather than a negative effect.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Deterministic routing ↔ flexible priorities | Step 4 of the IPO sorts candidates by weight and selects the first suitable assignment. This removes LLM judgment and makes the selection predictable, but it cannot account for exceptions that a review of the context might catch. |
| Avoiding assignments with no effect ↔ motivating advanced participants | The invariant keeps IR weight at 0 below rung 12 to avoid assignments that have no effect (see Description). However, a participant below rung 12 who is already ready for research work does not get that opportunity until they formally advance. |
| Stable weight tables ↔ up-to-date programs | The applicability test requires IR weight to be 0 when cp.stage < 5. The LR/RR/IR weight tables themselves (program_weights.py) can become outdated even if the invariant still holds. |

## IPO

**Input:** cp.stage (1–5) + msh_qualification → rung_id (1–12) via the _MSH_TO_RUNG mapping

**Processing:**
1. Determine rung_id from cp.stage.
2. Check whether rung >= 12. If not, set IR weight to 0 and exclude IR assignments.
3. Select candidates with a weight > 0 from the three LR/RR/IR weight tables.
4. Sort the candidates by weight → select the first suitable assignment.

**Output:** One deterministically selected assignment of type LR, RR, or IR.

## Applicability Test

“For cp.stage < 5, does IR weight equal 0?”
- Yes → the invariant holds.
- No → the table violates the invariant.

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. “Failure Modes” describes what can go wrong. This section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Code over substance | The developer or analyst shifts from checking the invariant (“Does IR weight equal 0?”) to checking whether the code (assignment_selector.py) works. A working implementation can obscure the question of whether the rung mapping is correct. |
| Treating rung 12 as a formality | The reviewer checks that the weight table exists but gives too little attention to whether the specialist stage (rung 12) is the right threshold. |

## Related Items

- PD.METHOD.018 — Composing a Scope-Level Document (context for the three LR/RR/IR programs)
- PD.FORM.089 §6.1 — Mastery stage diagnosis (determines cp.stage)
- Implementation: `DS-autonomous-agents/assignment_selector.py` + `program_weights.py`

---

> Format template: `pack/_template/03-methods/_method-card-template.md`.

