---
created: 2026-03-30
id: PD.SPEC.001
name: Tailor Context Contract
related:
  consumed_by:
  - MIM.SOP.001
  upstream:
  - SA.CAT.001
  - MIM.M.004
  - MIM.WP.003
  - PD.CAT.002
  - PD.CAT.003
  - PD.FORM.003
  - PD.FORM.081
  - PD.FORM.131
status: draft
summary: Specifies the input and observable output of the Tailor (R27 in DP.ROLE.001).
  It defines which fields the Tailor reads from Persona, Memory, and current work,
  what informs the decision, which method the Tailor chooses or whether it chooses
  not to intervene, and which changes the evidence confirms. The contract supports
  choosing a development intervention within a real work product or project. Standalone
  guidance is just one way to deliver it. The contract defines object formats and
  belongs in the pack, which describes what exists. Delivery through a direct psycopg2
  connection or an MCP tool is an implementation detail of the role performer.
type: spec
updated: 2026-08-25
---

# PD.SPEC.001 — Tailor Context Contract

> **Principle of least privilege:** The Tailor reads only the minimum necessary slice of Memory.Derived.
> The user's full Memory.Derived resides in the Neon `indicators` schema. The Tailor receives only the data specified by this contract.
> **Owner-Integrity:** This file specifies the requirements for the **object format**. The owner of the related work handles storage implementation. The current role performer uses `render-pilot-guides.py` and `planner.py`.

---

## 1. Purpose

This document answers two questions: **What is the minimum data format the Tailor needs before making a development intervention in current work, and what observable object does it return after making a decision?** A personal guide is only one way to deliver such an intervention.

SOP.001 describes the algorithm (the "how"). This file describes the input and output (the "what").
The contract defines object formats: fields, types, fallbacks, and evidence. How a role performer retrieves and stores the data is an implementation detail, not part of the contract. The current implementation connects directly to Neon `indicators` through psycopg2. A future implementation uses an MCP tool through the Gateway.

**Principle: role ≠ role performer** (FPF, distinctions.md):
- `DP.ROLE.001` (PACK-digital-platform) defines R27, the Tailor. The role can move between performers.
- The `tailor_context` contract (this file) defines an object format. The format stays the same when the role performer changes.
- Current role performer: the Python script `render-pilot-guides.py` (`DS-autonomous-agents`).
- Future role performer: an AI agent with a tool-use loop. It depends on the Unified MCP Gateway.

---

## 2. Full `tailor_context` format

```yaml
tailor_context:
  schema_version: 2         # int. v2 adds development within current work

  # ── Personal profile consent ───────────────────────────────────────────
  # Covers all personal fields in v2: profile, goals/dissatisfactions,
  # qualification_mim, state_axes, history, and derived assessments.
  # A current work product supplied directly with the task stays in task-context.
  profile_consent:
    status: "granted"       # granted | absent | withdrawn
    scope: "current_work"   # str
    permitted_field_paths:  # list[str]. Only explicitly permitted paths
      - "personal_inputs.goals[0]"
      - "qualification_mim"
      - "state_axes.mastery"
    evidence_ref: "<profile-consent-evidence-ref>" # str

  # ── Profile (L1 declarative, self-assessment) ────────────────────────────
  student_stage: 1          # int 1–5. Learner stage (PD.FORM.003)
  it_level: 1               # int 0–3. IT level (SOP.001 §Scaffolding)
  dominant_role: "learner"  # str. From PD.FORM.087: learner | intellectual |
                            #        professional | researcher | enlightener
  style:
    format: "brief"         # str: brief | detailed | analogies
    duration_min: 20        # int. Target session duration in minutes

  # ── Personal context (Persona, only with user consent) ──────────────────
  # Provide only the slice relevant to current work. Omit a missing field.
  # Its absence does not authorize the Tailor to infer or fill in a personal fact.
  personal_inputs:          # dict | null. Optional
    goals:                  # list[dict]. Only goals the user selects
      - ref: "<goal-declaration-ref>" # str | null. Reference to the Persona declaration
        statement: "Desired change"   # str. Minimum necessary excerpt
    dissatisfactions:       # list[dict]. Gaps between current and desired states
      - ref: "<dissatisfaction-declaration-ref>" # str | null
        statement: "What is unsatisfactory now"  # str

  # ── Community of Engineer-Managers qualification (separate from stage and states) ──
  qualification_mim:       # dict | null. Snapshot based on the community's canonical model
    measurement_type_ref: "MIM.WP.003" # str. Canonical measurement type
    measurement_ref: "<repository/path-or-record-id>" # str. Reference to a measurement instance
    model_ref: "MIM.M.004" # str. Three-scale method; student_stage does not replace it
    dimensions:            # dict. The upstream model defines the keys, not this contract
      "dimension-id":
        level: null         # str | int | null
        source: null        # str | null. Role or system that issues the measurement
        as_of: null         # str YYYY-MM-DD | null

  # ── Six independent user states ─────────────────────────────────────────
  # The legacy state field (chaos/stuck/turn/development) is a session signal.
  # It does NOT replace this vector. An unknown axis stays null.
  state_axes:
    permission:  {state_id: null, source: null, as_of: null}
    belonging:   {state_id: null, source: null, as_of: null}
    engagement:  {state_id: null, source: null, as_of: null}
    mastery:     {state_id: null, source: null, as_of: null}
    community:   {state_id: null, source: null, as_of: null}
    mentorship:  {state_id: null, source: null, as_of: null}

  # ── State (L1 or L3 derived) ─────────────────────────────────────────────
  state: "development"      # str: chaos | stuck | turn | development
                            # L3 takes precedence over L1. Fallback: "development"
  energy: 4                 # int 1–5. Self-assessment. Fallback: 3
  phase: 1                  # int 1–4. Calculated from student_stage (SOP.001 Step 2)
                            # 1→P1, 2→P1/P2, 3→P2/P3, 4→P3/P4, 5→P4

  # ── Mastery by area (L3 derived or L1 fallback) ──────────────────────────
  # Highest depth or degree reached in each area.
  # Bloom 0–5 for memes (worldview). Degree 0–4 for practices (mastery).
  mastery_by_area:
    knowledge: 2            # int 0–5 (Bloom). Area 1
    tools: 1                # int 0–5. Area 2
    constraints: 2          # int 0–5. Area 3
    environment: 1          # int 0–5. Area 4
    organism: 1             # int 0–5. Area 5

  # ── History (L2 collected, last 10 sessions) ─────────────────────────────
  # Database schema mapping: direction(1–6) → area(1–5), topic_id → element_id,
  # bloom_level → depth. The area field is int 1–5 (v3: 5 areas, not 6 directions).
  last_area: 3              # int 1–5. Area from yesterday's session (for rotation)
  recent_history:           # list[dict]. Last 10 records from 2_10.
    - element_id: "M-042"   # str. Meme ID (M-NNN) or practice ID (A1, B2, METHOD.NNN)
      element_type: "meme"  # str: meme | practice
      area: 3               # int 1–5 (mapping: direction 6→5 in the v3 migration)
      depth: 1              # int 1–5 (Bloom) or 1–4 (degree)
      passed: true          # bool. The Assessor confirms the can-do criteria
      errors: []            # list[str]. Error codes from the database (empty = no errors)
      rating: 1             # int | null. 1=👍, -1=👎, null=no rating
      date: "2026-03-28"    # str YYYY-MM-DD

  # ── Gap profile (L3 derived) ────────────────────────────────────────────
  # Elements with gap > 0: current depth is below the target for the current phase.
  # SOP.001 Step 4b (Bottleneck-first) uses this profile.
  worldview_gaps:           # list[dict]. CAT.001 memes with gap > 0
    - id: "M-001"
      area: 1
      current_depth: 0      # int 0–3. Current depth (0 = not started)
      target_depth: 2       # int 1–3. Target for the phase (from PD.FORM.080)
      can_do_passed: false  # bool. Mastery gate: whether the can-do check passes at the current depth

  mastery_gaps:             # list[dict]. CAT.002/CAT.003 practices with gap > 0
    - id: "A1"
      area: 5
      catalog: "CAT.002"    # str: CAT.002 | CAT.003
      current_degree: 0     # int 0–4. Current degree (0 = not started)
      target_degree: 2      # int 1–4. Target for the phase
      can_do_passed: false  # bool. Mastery gate

  # ── Professional domain (L1 declarative) ────────────────────────────────
  domain: "backend development"  # str | null. Adapts examples (SOP.001 Step 6)

  # ── The user's actual work (L3 Context, optional) ────────────────────────
  # Active work products and weekly focus from the user's governance repository, if any.
  # The Tailor shows how the learning topic relates to a current task.
  # If the user does not keep a governance repository (common at early stages),
  # omit the field or use {}. The Tailor works without this signal (legacy mode).
  strategy_inputs:                   # dict | null. Optional
    week_focus: "Resolve architecture decision X"  # str | null. Weekly focus
    projects:                        # list[dict] | []. Active projects
      - id: "PROJECT-NNN"            # str
        title: "Short title"         # str
    active_wp:                       # list[dict] | []. Active work products
      - id: "WP-NNN"                 # str. Work product identifier
        title: "Short title"         # str. ≤80 characters
        phase: "P2"                  # str | null. Current phase, optional
    current_work_product:            # dict | null. What needs to change now
      id: "WP-NNN:artifact"          # str | null
      kind: "concept"                # str | null
      desired_change: "Separate the problem, requirements, and solution"  # str
```

---

## 2a. `tailor_outcome` output object format

`tailor_outcome` records the Tailor's decision and its observable effects without copying personal values from the input context. The result groups correspond to the four observable changes in [PD.FORM.131](./PD.FORM.131-cyberhuman.md): changes to the work product, the person, IWE, and their joint capability.

```yaml
tailor_outcome:
  schema_version: 1
  decision: "intervention"       # intervention | no_intervention
  method_ref: "<MIM.M.NNN>"      # str | null. Existing method; null for no_intervention
  reason:
    code: "qualification_measure_relevant_to_current_work" # str
    qualification_measure_ref: "<same-as-input-measurement-ref>" # str | null
    qualification_field_path: "qualification_mim.dimensions.agency" # str | null
    work_requirement_ref: "strategy_inputs.current_work_product.desired_change" # str
    state_axes_used: ["mastery"]                         # list[str]. Only known axes that are ready
    state_axes_registry:
      ref: "DS-my-strategy/docs/state-axes-registry.yaml"
      revision_ref: "git:<sha-or-tag>"                   # str. Verified source-of-truth revision

  context_usage:
    consent_scope: "current_work"                        # str | null
    consent_status: "granted"                            # granted | absent | withdrawn
    consent_ref: "<profile-consent-evidence-ref>"        # str | null
    field_paths_used:                                    # list[str]. Field paths, not personal values
      - "strategy_inputs.current_work_product"
      - "qualification_mim.dimensions.dimension-id"
      - "personal_inputs.goals[0]"
    personal_updates:
      accepted_refs: []                                  # list[str]. References to accepted records, not values
      acceptance_ref: null                               # str | null. Evidence of user acceptance

  work_product_delta:                                    # dict | null
    work_product_ref: "<work-product-ref>"
    criterion: "Observable criterion stated in advance"
    before_ref: "<before-evidence-ref>"
    after_ref: "<after-evidence-ref>"
    criterion_result: "pass"                             # pass | fail | not_checked

  iwe_delta:                                             # dict | null
    change_ref: "<accepted-iwe-change-ref>"
    accepted_by_user: true                               # bool
    persisted_at: "2026-08-25T00:00:00Z"                 # ISO-8601 | null
    reused_in_session_ref: "<later-session-ref>"         # str | null

  human_transfer:                                        # dict | null
    changed_task_ref: "<changed-task-ref>"
    changed_dimension: "A different object or a significant constraint"
    method_explained_before_new_prompt: true              # bool
    applied_without_reteaching: true                     # bool. No one explained the method again
    explanation_evidence_ref: "<changed-task-explanation-ref>"
    result_evidence_ref: "<changed-task-result-ref>"
    evaluated_by_ref: "<evaluator-ref>"
    result: "confirmed"                                  # confirmed | proxy | failed | not_checked

  joint_capability:                                      # dict | null
    baseline_ref: "<joint-capability-baseline-ref>"
    result_ref: "<joint-capability-result-ref>"
    criterion_result: "pass"                             # pass | fail | not_checked

  evidence_refs:                                         # list[str]
    - "<work-product-diff-ref>"
    - "<iwe-reuse-ref>"
    - "<changed-task-explanation-ref>"
    - "<changed-task-result-ref>"
    - "<joint-capability-baseline-ref>"
    - "<joint-capability-result-ref>"
```

Values such as `<...-ref>` are opaque references to existing records or artifacts of the role performer. The contract does not define a new namespace for them or invent work products, tasks, roles, or URI schemes.

**Output invariants:**

- `decision: no_intervention` is a valid result. `method_ref`, `work_product_delta`, `iwe_delta`, `human_transfer`, and `joint_capability` can be `null`, but `reason` and `context_usage` are required.
- For `intervention`, the qualification basis for the choice must be traceable to an existing `MIM.WP.003` instance. `qualification_measure_ref` matches the input `measurement_ref`. `qualification_field_path` points to a nonempty dimension with `source` and `as_of`. `work_requirement_ref` points to an observable requirement of the current work. Do not invent a separate gap identifier.
- `field_paths_used` contains only field paths. Do not copy personal values or new inferences about the person into `tailor_outcome`. Every personal v2 path used, whether from the profile, `personal_inputs`, `qualification_mim`, `state_axes`, history, or derived assessments, must appear in `profile_consent.permitted_field_paths`. `consent_ref` must match the input `profile_consent.evidence_ref`. A nonempty `personal_updates.accepted_refs` is valid only with `consent_status: granted` and a nonempty `acceptance_ref`. Store the values themselves outside the output.
- With `profile_consent.status: absent|withdrawn`, ignore all personal v2 fields. Omit `personal_inputs`, set `qualification_mim` to `null`, and leave the axes unknown. Do not include the profile, history, or derived assessments in `field_paths_used` or `state_axes_used`. The Tailor can work only with the current work product supplied directly with the task and cannot make personal inferences. The legacy v1 fallback does not authorize use of these fields in work-to-development mode.
- `state_axes_used` contains only axes with `gate_ready: true` in the revision specified in `state_axes_registry`. `DS-my-strategy/docs/state-axes-registry.yaml` is the only source of readiness information. Do not use `community` or `mentorship` while that revision marks them `gate_ready: false`.
- With `iwe_delta.accepted_by_user: false`, `persisted_at` and `reused_in_session_ref` must be `null`. Count an IWE change as a positive result only with `accepted_by_user: true` and nonempty `persisted_at` and `reused_in_session_ref`.
- `human_transfer.result: confirmed` is valid only if the task changes, the person explains the method before receiving a new prompt, and the person applies it without further instruction. The references `changed_task_ref`, `explanation_evidence_ref`, `result_evidence_ref`, and `evaluated_by_ref` substantiate all three claims. Boolean fields alone and `proxy` provide diagnostic information, not confirmation of a change in the person.
- A positive `intervention` result and negative results such as `no_intervention` or `consent_status: absent|withdrawn` provide different kinds of evidence. They do not substitute for one another.

---

## 3. Fallback rules

| Field | Condition | Fallback |
|------|---------|---------|
| `student_stage` | No L3 calculation | Use the L1 self-assessment. If absent, use `1` (Occasional) |
| `it_level` | Missing from the profile | `0` |
| `dominant_role` | Missing from the profile | `"learner"` |
| `style.format` | Missing from the profile | `"detailed"` |
| `style.duration_min` | Missing from the profile | `20` |
| `state` | Missing from Memory.Derived | `"development"` |
| `energy` | Missing from Memory.Derived | `3` |
| `phase` | — | Always calculate from `student_stage` using the table in SOP.001 Step 2 |
| `mastery_by_area.*` | No history | `0` for all areas |
| `last_area` | No history | `null` (no rotation) |
| `recent_history` | No history | `[]` (new user) |
| `worldview_gaps` | No L3 calculation | `[]` — the Tailor filters CAT.001 by phase |
| `mastery_gaps` | No L3 calculation | `[]` — the Tailor filters CAT.002 and CAT.003 by phase |
| `domain` | Missing from the profile | `null` (the Tailor does not adapt examples to the domain) |
| `profile_consent` | Explicit consent is absent or withdrawn | `{status: absent|withdrawn, permitted_field_paths: [], evidence_ref: null}`; do not use the personal fields below |
| `personal_inputs` | No consent or relevant declarations | Omit. Do not infer goals or dissatisfactions from behavior |
| `qualification_mim` | No snapshot with provenance | `null`. Do not substitute `student_stage` or a general assessment |
| `state_axes.*` | The axis is unknown or is not ready to inform a decision | `{state_id: null, source: null, as_of: null}`. Do not substitute the legacy `state` |
| `strategy_inputs` | No governance repository | `{}` or omit — the Tailor works without linking to work tasks (legacy mode) |

**Rule for a new user (student_stage = 1, empty history):**
The Tailor receives `tailor_context` with the full set of fallbacks: all areas are `0`,
`worldview_gaps = []`, and `mastery_gaps = []`. With empty gap lists, the Tailor selects directly from the catalogs by phase (SOP.001 Step 4b). All phase 1 elements have `current_depth = 0`, so all qualify as gaps. This is a valid state, not an error.

> **Distinction: `[]` versus a precomputed list:**
> If L3 is available, the endpoint returns only elements with gap > 0 (fast path).
> If L3 is not available, the endpoint returns `[]` and the Tailor works directly with the catalog (slow path).
> Both paths produce the same result. Once the L3 calculation is available for all users, everyone uses the fast path.

---

## 4. Minimum required data (MVP)

The following is enough to start the first session:

```yaml
tailor_context:
  student_stage: 1
  it_level: 0
  dominant_role: "learner"
  style: {format: "detailed", duration_min: 20}
  state: "development"
  energy: 3
  phase: 1
  mastery_by_area: {knowledge: 0, tools: 0, constraints: 0, environment: 0, organism: 0}
  last_area: null
  recent_history: []
  worldview_gaps: []    # [] = no L3 calculation. The Tailor filters CAT.001 by phase (§3)
  mastery_gaps: []      # [] = no L3 calculation. The Tailor filters CAT.002/003 by phase
  domain: null
```

The Tailor receives this set when the digital twin has no data, such as during onboarding or the first session.

### 4.1. Minimum for development within real work (v2)

A profile alone is not enough for work-to-development mode. The input must contain `schema_version: 2` and `strategy_inputs.current_work_product.desired_change`. To use any personal v2 field, the Tailor needs `profile_consent.status: granted`, a nonempty `evidence_ref`, and an explicit path in `permitted_field_paths`. If consent is absent or withdrawn, the Tailor ignores all personal fields, and `tailor_outcome.context_usage.consent_status` records `absent` or `withdrawn`. Only the task context supplied directly with the task is available. Do not apply a blanket fallback to unknown personal fields.

If the current work is known but the user does not permit access to personal context, the Tailor can help with the work product without making personal inferences. If a development intervention does not improve the current work, `no_intervention` is the correct decision.

Every decision in work-to-development mode returns `tailor_outcome` from §2a. The minimum output is `decision`, `reason`, `context_usage.field_paths_used`, `context_usage.consent_status`, and `evidence_refs`. For `intervention`, `method_ref`, `work_product_delta`, and `iwe_delta` are also required. Populate `human_transfer` and `joint_capability` when a separate check on a changed task is available.

---

## 5. Data source for each field

> The current terminology uses Persona, Memory, and Context instead of digital twin L1/L2/L3 (HD #27, DP.D.052). The `indicators` schema and projection-worker replace `digital_twins/dt_calc.py`.

| Field | Layer | Source in Neon | Writer |
|------|------|-----------------|-----------|
| `student_stage` | Memory.Derived | `indicators.calculated_profile.indicators` (FORM.093 graduate_profile) | projection-worker; B-lite through FORM.093 |
| `it_level` | Persona | Declarative profile (bot onboarding) | Onboarding (bot) |
| `dominant_role` | Persona | Declarative profile | Navigator / onboarding |
| `style.*` | Persona | Declarative profile | Onboarding / settings |
| `state` | Memory.Derived ∨ Persona | `indicators.calculated_profile.state` ∨ declarative profile | Calculation ∨ user |
| `energy` | Persona | Daily check-in | Daily check-in in the bot |
| `mastery_by_area` | Memory.Derived | `indicators.calculated_profile.mastery_by_area` | projection-worker, from `learning.domain_event` |
| `last_area` | Memory (Observed) | `learning.domain_event` (last entry where event_type=lesson_completed) | event-gateway / aist_bot |
| `recent_history` | Memory (Observed) | `learning.domain_event` (last 10 events over 7 days — B2) | event-gateway |
| `worldview_gaps` | Memory.Derived | `indicators.calculated_profile.worldview_gaps` | projection-worker |
| `mastery_gaps` | Memory.Derived | `indicators.calculated_profile.mastery_gaps` | projection-worker |
| `rcs_profile` | Memory.Derived | Required format: 7 `bh.*` characteristics and 13 `cp.*` slices from FORM.089. Until migration, `indicators.calculated_profile.rcs_current` can still hold the legacy 7-slot format. Do not interpret that record as the new profile or use it for the 4→5 gate | projection-worker |
| `domain` | Persona | Declarative profile | Onboarding / settings |
| `personal_inputs.goals` | Persona | Permitted goal declarations | User or agent acting on request, with explicit user acceptance |
| `personal_inputs.dissatisfactions` | Persona | Permitted dissatisfaction declarations | User or agent acting on request, with explicit user acceptance |
| `qualification_mim` | Memory.Derived ∨ Persona | Official qualification snapshot ∨ self-assessment with `source` and `as_of` | Qualification calculation ∨ user |
| `state_axes.*` | Memory.Derived ∨ Persona | Axis snapshot ∨ self-assessment with `source` and `as_of` | Projection service ∨ user |
| `strategy_inputs` | Context | Governance repository: active projects, work products, weekly focus, and current work product | User (strategizing). Optional: use `{}` if there is no repository. The pilot decided this on 29 May 2026 |

---

## 6. Ways to retrieve `tailor_context` (role performers)

> **Principle:** The contract defines the object format (§2). Delivery is an implementation detail of the role performer. The contract stays the same when the role performer changes.

### 6.1. Current role performer: Python script (direct psycopg2 connection)

**Implementation:** The `get_rcs_profile()` and `get_recent_events()` functions in `DS-autonomous-agents/scripts/render-pilot-guides.py`.

**Access:** `psycopg2.connect(NEON_INDICATORS_URL)` opens an unpooled connection. SQL reads from `indicators.calculated_profile`, `indicators.digital_twins`, and `learning.domain_event`. RLS policy: read-only access with a user_id filter in the WHERE clause.

**Triggering:** A server timer runs at 5 a.m. on Mondays and 6 a.m. Tuesday through Sunday (EEST).

**Fallback:** If RCS is empty, use B-lite with the FORM.093 stage and path (worldview_gaps=[], mastery_gaps=[]).

### 6.2. Future role performer: AI agent through the MCP Gateway (planned)

**Implementation:** An AI agent in a Claude tool-use loop. Tools: `dt_read_digital_twin` (Memory.Derived), `personal_search` (PACK-personal), and `knowledge_search` (catalogs in the Community of Engineer-Managers pack (not published in English)).

**Access:** Through `https://mcp.aisystant.com/` (Aisystant MCP / Gateway pattern). OAuth 2.1 and JWT.

**Triggering:** The orchestrator responds to seven types of correction triggers.

**Dependency:** Unified MCP Gateway in VS Code.

### 6.3. Contract requirements (any role performer)

- Return the complete object, never None or 404.
- Apply the fallback from §3 when a field is missing.
- Return the contract atomically in one operation: one SQL batch for the current role performer or one pass of tool calls for the future role performer.
- Include `schema_version: 2` in the payload. A role performer that only supports v1 ignores new optional fields.
- Minimize personal data. Pass only personal profile fields whose paths appear in `profile_consent.permitted_field_paths` and that are relevant to `current_work_product`.
- Preserve provenance. Treat qualification and state values without `source` or `as_of` as unknown.
- Return `tailor_outcome` for every decision. Persist `iwe_delta` only if the user accepts it.
- Do not change `human_transfer.result` from `proxy` to `confirmed` unless the observable conditions in §2a hold.

---

## 6b. Area key mapping

`mastery_by_area` uses named keys. The following table maps them to area numbers (PD.FORM.081):

| Key | Number | Area |
|------|-------|---------|
| `knowledge` | 1 | Knowledge |
| `tools` | 2 | Tools |
| `constraints` | 3 | Constraints |
| `environment` | 4 | Environment |
| `organism` | 5 | Organism |

`last_area`, `recent_history[*].area`, `worldview_gaps[*].area`, and `mastery_gaps[*].area` all use integers 1–5 from the same table.

---

## 7. Mapping to SOP.001 fields

| SOP.001 step | Contract fields |
|-------------|---------------|
| Step 1. Read the profile | `student_stage`, `it_level`, `state`, `energy`, `style`, `domain`, `recent_history` |
| Step 2. Determine the phase | `phase` (calculated from `student_stage`) |
| Step 3. Select an area | `mastery_by_area`, `state`, `energy`, `dominant_role`, `last_area` |
| Step 4. Select an element | `worldview_gaps`, `mastery_gaps`, `recent_history[*].passed` |
| Steps 5–6. Assemble and adapt | `domain`, `style`, `it_level`, `recent_history[*].errors`, `recent_history[*].rating` |

### 7.1. Development within current work (v2)

| Step | Contract fields |
|-----|---------------|
| Clarify the observable work outcome | `strategy_inputs.current_work_product`, `strategy_inputs.active_wp`, `strategy_inputs.projects` |
| Limit personal profile access | `profile_consent`, then only the paths it lists from the profile, `personal_inputs`, `qualification_mim`, `state_axes`, history, and derived assessments |
| Select the nearest gap worth addressing | `qualification_mim`, the requirement from `strategy_inputs.current_work_product`, permitted `state_axes`, `worldview_gaps`, `mastery_gaps` |
| Apply a method within the work or choose not to intervene | All fields above; `no_intervention` is a valid choice |
| Record the decision and its effects | `tailor_outcome.decision`, `reason`, `context_usage`, `work_product_delta`, `iwe_delta` |
| Verify transfer and joint capability | `tailor_outcome.human_transfer`, `tailor_outcome.joint_capability`, `evidence_refs` |

---

## 8. Open questions for the owner of the related work

1. **How many `recent_history` records?** Proposed: the last 10. This is enough for rotation (R1) and retrieval (R2). Add an endpoint parameter if needed.
2. **How does the system calculate `target_depth` for gaps?** It uses PD.FORM.080, the normative stage × area matrix. The gap calculation reads this matrix.
3. **How should the system resolve an L1 versus L3 conflict for `state`?** L3 takes precedence over L1. Use L3 if available, otherwise use L1. If neither is available, use `"development"`.
4. **`lesson_rating` and `completion_status`:** Add these fields to `2_10_learning_history`. Then include `rating` in `recent_history`.

---

*Created: 30 March 2026 | Updated on 25 August 2026: schema v2 supports development within real work. It adds permitted personal context, Community of Engineer-Managers qualification, six independent states, the current work product, and the `tailor_outcome` output object without invented fallbacks.*

