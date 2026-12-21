---
created: 2026-03-30
id: PD.SPEC.001
name: Tailor Context Contract
related:
  applies_distinctions: []
  consumed_by:
  - MIM.SOP.001
  realized_by: []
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
summary: 'Specifies the input and observable output of the Tailor (R27 in DP.ROLE.001):
  which fields the Tailor reads from Persona, Memory, and current work, what informs
  the decision, which method the Tailor selects or whether it chooses not to intervene,
  and which changes the evidence confirms. The contract supports development interventions
  within actual work, whether in a project or on a work product. Separate coaching
  is just one way to deliver an intervention. The contract defines the data format
  as part of the Pack. The delivery mechanism (direct psycopg2 access or an MCP tool)
  is an implementation detail of the Role Performer.'
type: spec
updated: 2026-08-25
---

# PD.SPEC.001 — Tailor Context Contract

> **Principle of least privilege:** The Tailor reads only the minimum necessary subset of Memory.Derived.
> Neon stores the user's full Memory.Derived in the `indicators` schema. The Tailor receives only the data specified in this contract.
> **Owner-Integrity:** This file specifies the requirements for the **data format**. Storage implementation belongs to the related work. The current Role Performer uses `render-pilot-guides.py` and `planner.py`.

---

## 1. Purpose

This document answers two questions: **What is the minimum data format the Tailor needs before a development intervention in current work, and what observable object does it return after making a decision?** A personal guide is just one way to deliver such an intervention.

SOP.001 describes the algorithm (how it works). This file describes the input and output (what it receives and returns).
The contract defines the data formats: fields, types, fallback rules, and evidence. How the Role Performer retrieves and stores data is an implementation detail, not part of the contract. The current implementation accesses Neon `indicators` directly through psycopg2. The planned implementation uses an MCP tool through the Gateway.

**Principle: Role ≠ Role Performer** (FPF, distinctions.md):
- `DP.ROLE.001` (PACK-digital-platform) defines the Tailor as Role R27. The Role can move from one Role Performer to another.
- This file defines the `tailor_context` data format. It does not change when the Role Performer changes.
- Current Role Performer: the Python script `render-pilot-guides.py` (`DS-autonomous-agents`).
- Planned Role Performer: an AI agent with a tool-use loop. It depends on the Unified MCP Gateway.

---

## 2. Full `tailor_context` format

```yaml
tailor_context:
  schema_version: 2         # int. v2 adds development within current work

  # ── Consent to use the personal profile ────────────────────────────────
  # Covers all personal v2 fields: profile, goals/dissatisfactions,
  # qualification_mim, state_axes, history, and derived assessments.
  # The current work product supplied directly for the task remains task context.
  profile_consent:
    status: "granted"       # granted | absent | withdrawn
    scope: "current_work"   # str
    permitted_field_paths:  # list[str]. Only explicitly permitted paths
      - "personal_inputs.goals[0]"
      - "qualification_mim"
      - "state_axes.mastery"
    evidence_ref: "<profile-consent-evidence-ref>" # str

  # ── Profile (L1 declarative, self-assessment) ──────────────────────────
  student_stage: 1          # int 1–5. Learner stage (PD.FORM.003)
  it_level: 1               # int 0–3. IT level (SOP.001 §Scaffolding)
  dominant_role: "learner"  # str. From PD.FORM.087: learner | intellectual |
                            #        professional | researcher | enlightener
  style:
    format: "brief"         # str: brief | detailed | analogies
    duration_min: 20        # int. Target lesson duration in minutes

  # ── Personal context (Persona, only with user consent) ─────────────────
  # Include only the subset relevant to current work. Omit an absent field.
  # Its absence does not authorize the Tailor to infer or supply a personal fact.
  personal_inputs:          # dict | null. Optional
    goals:                  # list[dict]. Only goals the user selects
      - ref: "<goal-declaration-ref>" # str | null. Reference to a Persona declaration
        statement: "Desired change"  # str. Minimum necessary excerpt
    dissatisfactions:       # list[dict]. Gaps between the current and desired states
      - ref: "<dissatisfaction-declaration-ref>" # str | null
        statement: "What is unsatisfactory now"  # str

  # ── Community of Engineer-Managers qualification (separate from stage and states)
  qualification_mim:       # dict | null. Snapshot based on the community's canonical model
    measurement_type_ref: "MIM.WP.003" # str. Canonical assessment type
    measurement_ref: "<repository/path-or-record-id>" # str. Reference to the assessment instance
    model_ref: "MIM.M.004" # str. Three-scale method; student_stage cannot replace it
    dimensions:            # dict. The upstream model defines the keys
      "dimension-id":
        level: null         # str | int | null
        source: null        # str | null. Role or system that issues the assessment
        as_of: null         # str YYYY-MM-DD | null

  # ── Six independent user states ─────────────────────────────────────────
  # The legacy lesson signal state (chaos/stuck/turn/development) does not replace
  # this vector. Unknown axes remain null.
  state_axes:
    permission:  {state_id: null, source: null, as_of: null}
    belonging:   {state_id: null, source: null, as_of: null}
    engagement:  {state_id: null, source: null, as_of: null}
    mastery:     {state_id: null, source: null, as_of: null}
    community:   {state_id: null, source: null, as_of: null}
    mentorship:  {state_id: null, source: null, as_of: null}

  # ── State (L1 or L3 derived) ────────────────────────────────────────────
  state: "development"      # str: chaos | stuck | turn | development
                            # L3 takes precedence over L1. Fallback: "development"
  energy: 4                 # int 1–5. Self-assessment. Fallback: 3
  phase: 1                  # int 1–4. Derived from student_stage (SOP.001 Step 2)
                            # 1→P1, 2→P1/P2, 3→P2/P3, 4→P3/P4, 5→P4

  # ── Mastery by area (L3 derived or L1 fallback) ─────────────────────────
  # Highest depth or degree reached so far in each area.
  # Bloom levels 0–5 for memes (worldview). Degrees 0–4 for practices (mastery).
  mastery_by_area:
    knowledge: 2            # int 0–5 (Bloom). Area 1
    tools: 1                # int 0–5. Area 2
    constraints: 2          # int 0–5. Area 3
    environment: 1          # int 0–5. Area 4
    organism: 1             # int 0–5. Area 5

  # ── History (L2 collected, last 10 lessons) ─────────────────────────────
  # Database schema mapping: direction(1–6) → area(1–5), topic_id → element_id,
  # bloom_level → depth. The area field is an int from 1 to 5 (v3 has 5 areas, not 6 directions).
  last_area: 3              # int 1–5. Area of yesterday's lesson (for rotation)
  recent_history:           # list[dict]. Last 10 records from 2_10.
    - element_id: "M-042"   # str. Meme ID (M-NNN) or practice ID (A1, B2, METHOD.NNN)
      element_type: "meme"  # str: meme | practice
      area: 3               # int 1–5 (mapping: direction 6→5 during migration to v3)
      depth: 1              # int 1–5 (Bloom) or 1–4 (degree)
      passed: true          # bool. The Evaluator confirms the can-do criteria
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
      can_do_passed: false  # bool. Mastery gate: whether the learner meets the can-do criterion at the current depth

  mastery_gaps:             # list[dict]. CAT.002/CAT.003 practices with gap > 0
    - id: "A1"
      area: 5
      catalog: "CAT.002"    # str: CAT.002 | CAT.003
      current_degree: 0     # int 0–4. Current degree (0 = not started)
      target_degree: 2      # int 1–4. Target for the phase
      can_do_passed: false  # bool. Mastery gate

  # ── Professional domain (L1 declarative) ────────────────────────────────
  domain: "backend development"  # str | null. Used to adapt examples (SOP.001 Step 6)

  # ── Actual user work (L3 Context, optional) ──────────────────────────────
  # Active work products and weekly focus from the pilot's governance repository, if available.
  # The Tailor shows how the lesson topic relates to the pilot's current task.
  # If the pilot does not maintain a governance repository, as is typical at early stages,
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
      desired_change: "Distinguish the problem, requirements, and solution"  # str
```

---

## 2a. `tailor_outcome` output format

`tailor_outcome` records the Tailor's decision and its observable consequences without copying personal values from the input context. The result groups match the four observable deltas in [PD.FORM.131](./PD.FORM.131-cyberhuman.md): the work product, the person, IWE, and their joint capability.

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
    state_axes_used: ["mastery"]                         # list[str]. Only known axes that are ready for use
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
    criterion: "Observable criterion declared in advance"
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
    applied_without_reteaching: true                     # bool. No one explains the method again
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

Values of the form `<...-ref>` are opaque references to existing records or artifacts of the Role Performer. The contract does not define a new namespace for them or create fictitious work products, tasks, roles, or URI schemes.

**Output invariants:**

- `decision: no_intervention` is a valid result. `method_ref`, `work_product_delta`, `iwe_delta`, `human_transfer`, and `joint_capability` can be `null`, but `reason` and `context_usage` are required.
- For `intervention`, the qualification basis for the decision traces back to an existing `MIM.WP.003` instance. `qualification_measure_ref` matches the input `measurement_ref`. `qualification_field_path` points to a non-empty dimension with `source` and `as_of`. `work_requirement_ref` points to an observable requirement of the current work. Do not invent a separate gap identifier.
- `field_paths_used` contains only field paths. Do not copy personal values or add new inferences about the person to `tailor_outcome`. Every personal v2 field path used from the profile, `personal_inputs`, `qualification_mim`, `state_axes`, history, or derived assessments appears in `profile_consent.permitted_field_paths`. `consent_ref` matches the input `profile_consent.evidence_ref`. A non-empty `personal_updates.accepted_refs` is valid only with `consent_status: granted` and a non-empty `acceptance_ref`. Store the values outside the output.
- When `profile_consent.status: absent|withdrawn`, ignore all personal v2 fields. Omit `personal_inputs`, set `qualification_mim` to `null`, and leave the axes unknown. Exclude the profile, history, and derived assessments from `field_paths_used` and `state_axes_used`. The Tailor can work only with the current work product supplied directly in the task, without making personal inferences. The legacy v1 fallback does not authorize use of these fields in work-to-development mode.
- `state_axes_used` contains only axes with `gate_ready: true` in the revision that `state_axes_registry` identifies. `DS-my-strategy/docs/state-axes-registry.yaml` is the sole source of readiness. Do not use `community` or `mentorship` while they have `gate_ready: false` in that revision.
- When `iwe_delta.accepted_by_user: false`, `persisted_at` and `reused_in_session_ref` must be `null`. Count an IWE change as successful only when `accepted_by_user: true` and both `persisted_at` and `reused_in_session_ref` are non-empty.
- `human_transfer.result: confirmed` is valid only if the task changes, the person explains the method before receiving a new prompt, and the person applies it without reteaching. `changed_task_ref`, `explanation_evidence_ref`, `result_evidence_ref`, and `evaluated_by_ref` substantiate these three claims. Boolean fields alone and `proxy` provide diagnostic information, not confirmation that the person has changed.
- A positive `intervention` result and negative results such as `no_intervention` or `consent_status: absent|withdrawn` provide different evidence. They do not substitute for one another.

---

## 3. Fallback rules

| Field | Condition | Fallback |
|------|---------|---------|
| `student_stage` | No L3 calculation | Use the L1 self-assessment. If absent, use `1` (Sporadic). |
| `it_level` | Missing from the profile | `0` |
| `dominant_role` | Missing from the profile | `"learner"` |
| `style.format` | Missing from the profile | `"detailed"` |
| `style.duration_min` | Missing from the profile | `20` |
| `state` | Missing from Memory.Derived | `"development"` |
| `energy` | Missing from Memory.Derived | `3` |
| `phase` | — | Always derive from `student_stage` using the table in SOP.001 Step 2. |
| `mastery_by_area.*` | No history | `0` for all areas |
| `last_area` | No history | `null` (no rotation) |
| `recent_history` | No history | `[]` (new user) |
| `worldview_gaps` | No L3 calculation | `[]` — the Tailor filters CAT.001 by phase. |
| `mastery_gaps` | No L3 calculation | `[]` — the Tailor filters CAT.002 and CAT.003 by phase. |
| `domain` | Missing from the profile | `null` (the Tailor does not adapt examples to the domain). |
| `profile_consent` | Explicit consent is absent or withdrawn | `{status: absent|withdrawn, permitted_field_paths: [], evidence_ref: null}`; do not use the personal fields below. |
| `personal_inputs` | No consent or no relevant declarations | Omit. Do not infer goals or Dissatisfactions from behavior. |
| `qualification_mim` | No snapshot with provenance | `null`. Do not substitute `student_stage` or a general assessment. |
| `state_axes.*` | The axis is unknown or not ready to inform a decision | `{state_id: null, source: null, as_of: null}`. Do not substitute the legacy `state`. |
| `strategy_inputs` | No governance repository | Use `{}` or omit the field. The Tailor works without linking the lesson to work tasks (legacy mode). |

**Rule for a new user (student_stage = 1, empty history):**
The Tailor receives `tailor_context` with the full set of fallback values: all areas are 0,
`worldview_gaps = []`, and `mastery_gaps = []`. When the gap lists are empty, the Tailor selects directly from the catalogs by phase (SOP.001 Step 4b). All phase 1 elements have `current_depth = 0`, so they all count as gaps. This is a valid state, not an error.

> **Distinction: `[]` versus a precomputed list:**
> If L3 is available, the endpoint returns only elements with gap > 0 (fast path).
> If L3 is unavailable, the endpoint returns `[]` and the Tailor works directly with the catalog (slow path).
> Both paths produce the same result. Once precomputation is available for all users, they all use the fast path.

---

## 4. Minimum required fields (MVP)

The following is enough to start the first lesson:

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

The Tailor receives this set when the digital twin has no data, such as during Onboarding for the first lesson.

### 4.1. Minimum for development within actual work (v2)

A profile alone is not enough for work-to-development mode. The contract must contain `schema_version: 2` and `strategy_inputs.current_work_product.desired_change`. Using any personal v2 field requires `profile_consent.status: granted`, a non-empty `evidence_ref`, and an explicit path in `permitted_field_paths`. If consent is absent or withdrawn, ignore all personal fields and record `absent` or `withdrawn` in `tailor_outcome.context_usage.consent_status`. Use only the task context supplied directly. Do not apply a blanket fallback to unknown personal fields.

If the Tailor knows the current work but has no permission to use personal context, it can help with the work product without making personal inferences. If a development intervention does not improve the current work, the correct decision is `no_intervention`.

Each decision in work-to-development mode returns a `tailor_outcome` as defined in §2a. The minimum output is `decision`, `reason`, `context_usage.field_paths_used`, `context_usage.consent_status`, and `evidence_refs`. An `intervention` also requires `method_ref`, `work_product_delta`, and `iwe_delta`. Fill in `human_transfer` and `joint_capability` when a separate check on a changed task provides evidence.

---

## 5. Data source for each field after cutover

> Current terminology: Persona/Memory/Context replaces digital twin L1/L2/L3 (HD #27, DP.D.052). The `indicators` schema and projection worker replace `digital_twins/dt_calc.py`.

| Field | Layer | Source in Neon | Writer |
|------|------|-----------------|-----------|
| `student_stage` | Memory.Derived | `indicators.calculated_profile.indicators` (FORM.093 graduate_profile) | Projection worker; B-lite via FORM.093 |
| `it_level` | Persona | Declarative profile (bot Onboarding) | Onboarding (bot) |
| `dominant_role` | Persona | Declarative profile | Navigator / Onboarding |
| `style.*` | Persona | Declarative profile | Onboarding / settings |
| `state` | Memory.Derived ∨ Persona | `indicators.calculated_profile.state` ∨ declarative profile | Calculation ∨ user |
| `energy` | Persona | Daily check-in | Daily check-in in the bot |
| `mastery_by_area` | Memory.Derived | `indicators.calculated_profile.mastery_by_area` | Projection worker using `learning.domain_event` |
| `last_area` | Memory (Observed) | `learning.domain_event` (last entry where event_type=lesson_completed) | event-gateway / aist_bot |
| `recent_history` | Memory (Observed) | `learning.domain_event` (last 10 events within 7 days — B2) | event-gateway |
| `worldview_gaps` | Memory.Derived | `indicators.calculated_profile.worldview_gaps` | Projection worker |
| `mastery_gaps` | Memory.Derived | `indicators.calculated_profile.mastery_gaps` | Projection worker |
| `rcs_profile` | Memory.Derived | FORM.089 specifies 7 `bh.*` characteristics and 13 `cp.*` slices. Until migration, `indicators.calculated_profile.rcs_current` may contain the legacy 7-slot format. Do not interpret such a record as the new profile or use it for the 4→5 gate. | Projection worker |
| `domain` | Persona | Declarative profile | Onboarding / settings |
| `personal_inputs.goals` | Persona | Permitted goal declarations | User, or an agent acting on the user's instructions with explicit user acceptance |
| `personal_inputs.dissatisfactions` | Persona | Permitted Dissatisfaction declarations | User, or an agent acting on the user's instructions with explicit user acceptance |
| `qualification_mim` | Memory.Derived ∨ Persona | Official qualification snapshot ∨ self-assessment with `source` and `as_of` | Qualification calculation ∨ user |
| `state_axes.*` | Memory.Derived ∨ Persona | Axis snapshot ∨ self-assessment with `source` and `as_of` | Projection service ∨ user |
| `strategy_inputs` | Context | Governance repository: active projects, active work products, weekly focus, and current work product | User (Strategizing). Optional: use `{}` if there is no repository. This decision was made on 29 May 2026. |

---

## 6. Ways to retrieve `tailor_context` (Role Performers)

> **Principle:** The contract defines the data format (§2). The delivery mechanism is an implementation detail. The contract does not change when the Role Performer changes.

### 6.1. Current Role Performer: Python script (direct psycopg2 access)

**Implementation:** `DS-autonomous-agents/scripts/render-pilot-guides.py`, functions `get_rcs_profile()` and `get_recent_events()`.

**Access:** `psycopg2.connect(NEON_INDICATORS_URL)` → unpooled connection → SQL queries against `indicators.calculated_profile`, `indicators.digital_twins`, and `learning.domain_event`. RLS policy: read-only access with a user_id filter in the WHERE clause.

**Trigger:** Server timer (Monday at 05:00; Tuesday–Sunday at 06:00 EEST).

**Fallback:** If RCS is empty, use B-lite with stage and path from FORM.093 (worldview_gaps=[], mastery_gaps=[]).

### 6.2. Planned Role Performer: AI agent through the MCP Gateway

**Implementation:** AI agent in a Claude tool-use loop. Tools: `dt_read_digital_twin` (Memory.Derived), `personal_search` (PACK-personal), and `knowledge_search` (catalogs in the Community of Engineer-Managers pack (not published in English)).

**Access:** Through `https://mcp.aisystant.com/` (Aisystant MCP / Gateway pattern). OAuth 2.1 + JWT.

**Trigger:** The orchestrator responds to seven types of correction triggers.

**Dependency:** Unified MCP Gateway in VS Code.

### 6.3. Contract requirements for all Role Performers

- Return a complete object, never None or 404.
- Apply the fallback from §3 when a field is missing.
- Return the contract atomically in one operation: one batch of SQL queries in the current implementation or one round of tool calls in the planned implementation.
- Include `schema_version: 2` in the payload. A Role Performer that supports only v1 ignores new optional fields.
- Minimize personal data. Include only personal profile fields whose paths appear in `profile_consent.permitted_field_paths` and that are relevant to `current_work_product`.
- Preserve provenance. Treat qualification and states without `source` or `as_of` as unknown.
- Return `tailor_outcome` for every decision. Persist `iwe_delta` only if the user accepts it.
- Do not upgrade `human_transfer.result` from `proxy` to `confirmed` unless the observable conditions in §2a hold.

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

`last_area`, `recent_history[*].area`, `worldview_gaps[*].area`, and `mastery_gaps[*].area` all use integers from 1 to 5 according to the same table.

---

## 7. Mapping to SOP.001 steps

| SOP.001 step | Contract fields |
|-------------|---------------|
| Step 1. Read the profile | `student_stage`, `it_level`, `state`, `energy`, `style`, `domain`, `recent_history` |
| Step 2. Determine the phase | `phase` (derived from `student_stage`) |
| Step 3. Select an area | `mastery_by_area`, `state`, `energy`, `dominant_role`, `last_area` |
| Step 4. Select an element | `worldview_gaps`, `mastery_gaps`, `recent_history[*].passed` |
| Steps 5–6. Assemble and adapt | `domain`, `style`, `it_level`, `recent_history[*].errors`, `recent_history[*].rating` |

### 7.1. Development within work (v2)

| Step | Contract fields |
|-----|---------------|
| Clarify the observable work result | `strategy_inputs.current_work_product`, `strategy_inputs.active_wp`, `strategy_inputs.projects` |
| Limit access to permitted personal fields | `profile_consent`, then only the paths it lists from the profile, `personal_inputs`, `qualification_mim`, `state_axes`, history, and derived assessments |
| Select the nearest gap worth addressing | `qualification_mim`, the requirement from `strategy_inputs.current_work_product`, permitted `state_axes`, `worldview_gaps`, `mastery_gaps` |
| Apply the method within the work or do not intervene | All fields above; `no_intervention` is a valid choice |
| Record the decision and its consequences | `tailor_outcome.decision`, `reason`, `context_usage`, `work_product_delta`, `iwe_delta` |
| Check transfer and joint capability | `tailor_outcome.human_transfer`, `tailor_outcome.joint_capability`, `evidence_refs` |

---

## 8. Open questions for the storage implementation

1. **How many records does `recent_history` contain?** Proposal: the last 10. This is enough for rotation (R1) and retrieval (R2). Add an endpoint parameter if needed.
2. **How does the calculation determine `target_depth` for gaps?** It reads the normative stage-by-area matrix in PD.FORM.080.
3. **How does the Tailor handle an L1 versus L3 conflict for `state`?** L3 takes precedence. Use L3 if available, otherwise use L1. If neither is available, use `"development"`.
4. **How does `recent_history` get its rating?** Add `lesson_rating` and `completion_status` to `2_10_learning_history`. Once those fields are available, include `rating` in `recent_history`.

---

*Created on 30 March 2026. Updated on 25 August 2026: schema v2 added support for development within actual work, including permitted personal context, Community of Engineer-Managers qualification, six independent states, the current work product, and the `tailor_outcome` output object without invented fallback values.*

