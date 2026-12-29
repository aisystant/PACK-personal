---
created: 2026-10-31
id: PD.SPEC.002
name: Stage Composition Contract
related:
  applies_distinctions:
  - Source of truth ≠ Derived
  consumed_by: []
  upstream:
  - PD.FORM.089
  - PD.FORM.093
status: draft
summary: Machine-readable inventory of the characteristics, ceilings, and thresholds
  that the production stage calculation (stage_v6) uses, including the two-path rule
  and the conditions for assigning a stage. This specification does not calculate
  a stage or repeat examples. The model and rationale remain in PD.FORM.089, and the
  algorithm remains in the code. The contract makes discrepancies between the documentation,
  code, and mirror test visible.
type: spec
updated: 2026-12-08
---

# PD.SPEC.002 — Stage Composition Contract

> **Owner-Integrity:** `PD.FORM.089` (§5.1, §13) holds the model, definitions, and pilot decisions. This file is the only numeric inventory of the composition, ceilings, and thresholds. The prose in `PD.FORM.089` links here and names the characteristics without repeating the numeric ceilings or thresholds. The algorithm remains in the code (`activity_hub/core/stage_v6.py`). The block contains no examples or calculated stage.

---

## 1. Purpose

This document answers one question: **Which characteristics, ceilings, and thresholds does the production stage calculation use today?** Three readers need the answer: the person who edits the model, the code that runs it, and the test that detects discrepancies between them.

## 2. Statuses

- **“In the catalog”** — all characteristics in `PD.FORM.089` §13.1. The catalog has included curiosity since 21 November 2026, but the stage calculation does not use it. Characteristics appear in the catalog view without necessarily affecting the calculation.
- **“In the profile”** — exactly five personal characteristics.
- **“Gates the stage”** — contributes to the minimum used to calculate the stage. Four of the five characteristics currently gate the stage. Clarity is part of the profile but does not gate the stage while the clarity bridge gives everyone the minimum.
- **“Assigned”** — the system records a stage for everyone who consents to tracking, except those at the Worker qualification degree or above. If no data is available, it records the default stage (`PD.FORM.089` §5.1).

## 3. Machine-readable block

This block is the only place that records the composition, ceilings, and thresholds in numeric form. The `battle_calculation` entry describes what main calculates. Change it only as part of a corresponding change to the code and test.

```yaml
spec_id: PD.SPEC.002
spec_block_version: 2
battle_calculation:
  rule_version: v6.rule.1
  scale: [1, 5]
  composition: [composure, agency, clarity, maturity, systematicity]
  gating: [composure, agency, maturity, systematicity]
  optional_not_gating: [clarity]
  environmental_outside_composition: [equipment]       # phase 2: no source yet
  fold: "min(v2, min_personal + 1)"                    # fold name; the code implements the algorithm
  agency_ceiling_without_cp_agt: 4                     # a score of 5 requires recent confirmation from diagnostics
  composure_met_cap:                                   # composure ceiling based on the bh.met methodicalness index
    0: 2
    1: 3
    2: 4
    3: 4
    4: 5
    5: 5
  clarity_bridge_thresholds:                           # [number of open-loop/problem-framing work products closed in 60 days, clarity index]
    - [7, 5]
    - [5, 4]
    - [3, 3]
    - [2, 2]
    - [1, 1]
  paths:                                               # PD.FORM.089 §5.1
    rule: two_independent_paths
    switch: STAGE_TWO_PATHS                            # on by default; 0 turns it off
    activity_path_set: [composure, agency]
    activity_path_optional: [clarity]
    diagnostics_path_slices: [cp.rhy, cp.wld, cp.skl, cp.int, cp.agt]
    stage_5_assigned_by: diagnostics_only              # also subject to the composite gate in PD.FORM.089 §5.2
  first_qualification_without_stage: 5                 # ordinal number of the Worker qualification degree (PD.FORM.105)
  default_stage: 1                                     # no data to calculate a stage
```

## 4. Connection to the code and test

- Code: `activity_hub/core/stage_v6.py` (`STAGE_V6_COMPOSITION`, `OPTIONAL`, `ENVIRONMENTAL`, `met_cap`, `derive_agency`, `CLARITY_BRIDGE_THRESHOLDS`). Keep v6 constants out of `stage_config.py`. That file holds only the legacy v5 calculation.
- Mirror test: `stage_v6_contract.json` in `activity-hub` holds a copy of the block alongside the code, including its `spec_id` and `spec_block_version`. The standard test always checks the constants in `stage_v6.py` against this copy without requiring any environment setup. A separate script checks the copy against this file when explicitly invoked. It fails visibly if they differ.
- The test separately checks that main uses both paths when the switch variable is unset and returns to the previous calculation when the switch is set to 0.

## 5. What this file does not contain

Calculation examples (`PD.FORM.089` §13.3), the calculated stage, the assignment and rollback procedures (`PD.FORM.089` §5.1), the “time for new things” condition (§13.3a), or the equipment scale (§13.1.5).

