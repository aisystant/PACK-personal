---
created: 2026-03-11
epistemic_stage: formed
id: PD.FORM.061
related:
  uses:
  - PD.QUAL.001
  - PD.ROLE.001
  - PD.FORM.003
  - PD.FORM.089
  - PD.FORM.093
status: active
subtype: formalization
summary: '"Learner Stages: five stages from Casual (1) to Proactive (5). These are
  stages within the first qualification role, not five separate qualifications. Transitions
  require a dual RCS gate, except for 4→5, which requires the full triple gate."'
type: domain-entity
updated: 2026-08-25
---

# Formalization: Learner Stages (Five Stages)

## 1. Definition

The Learner role has five stages, from casual content consumption to the Proactive stage. These are not qualification degrees in Work Development (RR). A separate defense confirms the qualification (D.164). Hours and observation windows provide a behavioral signal. This signal and an up-to-date diagnostic profile together determine the current stage. The 4→5 transition also requires a Proactive profile and evidence that a real change has occurred.

## 2. Structure (5 Stages)

| Stage | Name | Rhythm target | bh signal window | Confirmation rule |
|-------|------|---------------|------------------|-------------------|
| 1 | Casual | ~2 h/week | 1 week | A complete 7-day bh window and an up-to-date `core_cp_floor ≥ 1` |
| 2 | Practitioner | ≥4 h/week | 4 weeks | `recommended_stage ≥ 2` and an up-to-date `core_cp_floor ≥ 2` |
| 3 | Systematic | ≥6 h/week | 8 weeks | `recommended_stage ≥ 3` and an up-to-date `core_cp_floor ≥ 3` |
| 4 | Disciplined | ≥10 h/week | 12 weeks | `recommended_stage ≥ 4` and an up-to-date `core_cp_floor ≥ 4` |
| 5 | Proactive | ≥10 h/week | 24 weeks | The transition passes the full 4→5 triple gate (PD.FORM.089 §5.2; PD.FORM.093 §7) |

> The hours and windows summarize `bh.inv` in PD.FORM.089 §12.2–§12.3. They are not sufficient on their own. For stages 1–4, the current assessment is `min(recommended_stage, core_cp_floor)` when the core profile is up to date. The first assessment also requires a complete week of bh observations with no gaps in telemetry.

**Enrollment ≠ `current_stage`.** On enrollment, participants enter the stage 1 narrative and receive their entry assignments. This marks participation, not a diagnostic result. While the one-week bh window or any core cp slice is incomplete, `current_stage = None` and `stage_evaluation_status = indeterminate`. Do not call such a record "confirmed stage 1." After the first complete assessment, the system can record stage 1 as `current_stage` and then as a historical achievement in `attained_stage`.

### Distinctions

| Aspect | Description |
|--------|-------------|
| Stage 1→2 | Transition from content consumption to intentional learning |
| Stage 2→3 | Transition from practice to a system (practitioner → systematic) |
| Stage 3→4 | Transition from a system to discipline (maintaining the rhythm through disruptions) |
| Stage 4→5 | Transition to proactivity, formally confirmed by the full triple gate in PD.FORM.089 and PD.FORM.093 |

Current maturity does not follow a linear path. The assessed stage can drop, for example from 4 to 2 during a personal crisis. The system records the stage previously attained separately as `attained_stage`. It is not a qualification and does not replace the external defense.

## 3. Related Documents

- [PD.QUAL.001](../qualification/PD.QUAL.001-qualification-system.md) — qualification system and external defense; do not confuse qualification degrees with learner stages
- [PD.ROLE.001](../roles/PD.ROLE.001-learner.md) — Learner role
- [PD.FORM.003](./PD.FORM.003-learner-maturity.md) — learning stages

