---
created: 2026-10-31
id: PD.SPEC.002
name: Stage Composition Contract
related:
  applies_distinctions: []
  consumed_by: []
  realized_by: []
  upstream:
  - PD.FORM.089
  - PD.FORM.093
status: draft
summary: A machine-readable inventory of the characteristics, ceilings, and thresholds
  that the production stage calculation (stage_v6) uses, including the two-path rule
  and the conditions for assigning a stage. This specification does not calculate
  the stage or repeat examples. The model and rationale stay in PD.FORM.089, and the
  algorithm stays in the code. The contract makes disagreements between the text,
  code, and mirror test visible.
type: spec
updated: 2026-12-08
---

# PD.SPEC.002 — Stage Composition Contract

> **Owner-Integrity:** The model, definitions, and pilot decisions stay in `PD.FORM.089` (§5.1, §13). This file is the only numeric inventory of the composition, ceilings, and thresholds. The prose in `PD.FORM.089` links to this file and names the characteristics without repeating the numeric ceilings or thresholds. The calculation algorithm stays in the code (`activity_hub/core/stage_v6.py`). This block contains no examples or calculated stage.

---

## 1. Purpose

This document answers the question: **Which characteristics, ceilings, and thresholds does the production stage calculation use today?** Three readers need the answer: the person who edits the model, the code that implements it, and the test that catches discrepancies between them.

## 2. Statuses

- **"In the catalog"** — all characteristics in `PD.FORM.089` §13.1. The catalog has included curiosity since 21 November 2026, but the stage calculation does not use it. Catalog characteristics appear in the display and do not have to be part of the stage calculation.
- **"In the profile"** — exactly five personal characteristics, as the pilot decided on 15 October 2026.
- **"Gates the stage"** — counts toward the minimum for the stage. Four of the five currently gate the stage. Clarity is part of the profile but does not gate the stage while the clarity bridge gives everyone the minimum, as the pilot decided on 15 October 2026.
- **"Assigned"** — the system records a stage for everyone who consents to tracking, except those with a qualification of Worker or higher. If no data is available, the system records the default stage, as the pilot decided on 8 December 2026 (`PD.FORM.089` §5.1).

## 3. Machine-readable block

This block is the only place that specifies the composition, ceilings, and thresholds in numeric form. `battle_calculation` describes what `main` calculates. Change it only together with the code and the test.

```yaml
spec_id: PD.SPEC.002
spec_block_version: 2
battle_calculation:
  rule_version: v6.rule.1
  scale: [1, 5]
  composition: [composure, agency, clarity, maturity, systematicity]
  gating: [composure, agency, maturity, systematicity]
  optional_not_gating: [clarity]
  environmental_outside_composition: [equipment_level] # stage 2: no data source yet
  fold: "min(v2, min_personal + 1)"                    # aggregation name; the algorithm stays in the code
  agency_ceiling_without_cp_agt: 4                     # a value of 5 requires recent confirmation from diagnostics
  composure_met_cap:                                   # composure ceiling based on the methodicalness index bh.met
    0: 2
    1: 3
    2: 4
    3: 4
    4: 5
    5: 5
  clarity_bridge_thresholds:                           # [number of open-loop/problem-framing Work Products closed in 60 days, clarity index]
    - [7, 5]
    - [5, 4]
    - [3, 3]
    - [2, 2]
    - [1, 1]
  paths:                                               # PD.FORM.089 §5.1
    rule: two_independent_paths
    switch: STAGE_TWO_PATHS                            # enabled by default; 0 disables it
    activity_path_set: [composure, agency]
    activity_path_optional: [clarity]
    diagnostics_path_slices: [cp.rhy, cp.wld, cp.skl, cp.int, cp.agt]
    stage_5_assigned_by: diagnostics_only              # also subject to the composite gate in PD.FORM.089 §5.2
  first_qualification_without_stage: 5                 # ordinal number of the Worker qualification level (PD.FORM.105)
  default_stage: 1                                     # no data for the calculation
```

## 4. Relationship to the code and test

- Code: `activity_hub/core/stage_v6.py` (`STAGE_V6_COMPOSITION`, `OPTIONAL`, `ENVIRONMENTAL`, `met_cap`, `derive_agency`, `CLARITY_BRIDGE_THRESHOLDS`). Keep v6 constants out of `stage_config.py`. That file contains only the legacy v5 calculation.
- Mirror test: A copy of the block sits next to the code in `activity-hub` in `stage_v6_contract.json`. The copy includes the block's `spec_id` and `spec_block_version`. The standard test always checks the constants in `stage_v6.py` against this copy and needs no environment setup. Run a separate script explicitly to check the copy against this file. The script fails with a clear error if they differ.
- The test separately verifies that `main` uses both paths when the switch variable is unset and reverts to the previous calculation when the variable is set to 0.

## 5. What this specification leaves out

Calculation examples (`PD.FORM.089` §13.3), the calculated stage, the assignment and rollback procedure (`PD.FORM.089` §5.1), the "time for new work" condition (§13.3a), and the equipment level scale (§13.1.5).

