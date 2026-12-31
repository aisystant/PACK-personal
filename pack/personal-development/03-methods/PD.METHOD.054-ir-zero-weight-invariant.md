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
summary: 'Routes personal guide assignments across 12 stages using weight tables for
  Personal Development (LR), Work Development (RR), and Research Development (IR).
  Invariant: IR assignments have a weight of 0 at stages 1–11, before specialist (rung
  12). One input (cp.stage + msh_qual) → one rung → a sorted list → the first eligible
  assignment, without an LLM.'
trust: observed
type: method
valid_from: 2026-06-19
---

# PD.METHOD.054 — Deterministic Assignment Routing by Stage (IR=0 Invariant)

## Description

The method routes personal guide assignments across three programs: Personal Development (LR), Work Development (RR), and Research Development (IR). It uses weight tables keyed to the mastery stage to select an assignment deterministically without an LLM.

**IR invariant:** IR assignments (which aim to advance the state of the art) have a weight of 0 at stages 1–11. The weight starts to increase only at rung 12 (specialist). Rationale: IR requires mastery at the Professional degree or higher. Assigning IR tasks earlier has no effect rather than a negative effect.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Deterministic routing ↔ flexibility in priorities | IPO step 4 (sort by weight → pick the first eligible assignment) makes selection predictable by removing LLM judgment. It cannot account for exceptions that a review of the context could catch. |
| Avoiding assignments that have no effect ↔ motivating advanced participants | The invariant keeps the IR weight at 0 before rung 12 to avoid assignments that have no effect (see the rationale under Description). But a participant who is ready for research before rung 12 does not get that opportunity until they formally advance. |
| Stability of the weight tables ↔ keeping the programs current | The applicability test treats an IR weight of 0 for cp.stage < 5 as an invariant. The LR/RR/IR weight tables (program_weights.py) can still become outdated even if the invariant holds. |

## IPO

**Input:** cp.stage (1–5) + msh_qualification → rung_id (1–12) via the _MSH_TO_RUNG mapping

**Processing:**
1. Determine rung_id from cp.stage.
2. Check whether rung >= 12. If not, set the IR weight to 0 and exclude IR assignments.
3. From the three LR/RR/IR weight tables, select candidates with a weight > 0.
4. Sort by weight → select the first eligible assignment.

**Output:** One assignment (LR, RR, or IR), selected deterministically.

## Applicability Test

“Is the IR weight 0 when cp.stage < 5?”
- Yes → the invariant holds.
- No → the table violates the invariant.

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. “Failure Modes” describes what can go wrong. This section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Code over substance | Developers and analysts shift their attention from checking the invariant (applicability test: “Is the IR weight 0?”) to checking whether the code works (assignment_selector.py). Working code can mask the question of whether the rung mapping is correct. |
| Treating rung 12 as a formality | Attention shifts to whether the weight table exists rather than whether the specialist threshold (rung 12) is the right cutoff. |

## Related Entries

- PD.METHOD.018 — Composing an Activity-Scale Document (context for the three LR/RR/IR programs)
- PD.FORM.089 §6.1 — stage diagnosis (determining cp.stage)
- Implementation: `DS-autonomous-agents/assignment_selector.py` + `program_weights.py`

---

> Format reference: `pack/_template/03-methods/_method-card-template.md`.

