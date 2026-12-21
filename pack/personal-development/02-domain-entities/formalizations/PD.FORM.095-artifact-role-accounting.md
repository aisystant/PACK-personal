---
created: 2026-05-04
epistemic_stage: hypothesis
id: PD.FORM.095
related:
  informs:
  - PD.METHOD.025
  - MIM.SOP.001
  see_also:
  - PD.FORM.091
  - PD.FORM.093
  uses:
  - PD.FORM.089
  - PD.FORM.090
  - PD.FORM.087
  - PD.FORM.003
status: active
subtype: formalization
summary: 'Event Model for Creator Artifacts: personal Repository × Artifact type ×
  Role Performer role. An Artifact becomes an Activity Hub event and can contribute
  to the behavioral characteristics that FORM.089 permits. Only the Diagnostician
  determines cp slices, using rubrics and evidence. Direct W/M1–M4 weights and automatic
  writes to cp are prohibited.'
trust:
  F: 2
  G: domain
  R: 0.4
type: domain-entity
updated: 2026-08-25
valid_from: 2026-05-04
version: v2
---

# Formalization: Creator Artifact Tracking

## 1. Definition

A **Creator Artifact** is a recorded result of a user's learning or creation activity: a file, Work Product, publication, or Change to formalized Knowledge. A commit confirms that the record changed. On its own, it does not establish quality, time spent, Method Mastery, or Mastery stage.

Artifacts serve three purposes:

1. **Behavioral telemetry.** A classified Artifact becomes a canonical Activity Hub event. Only then can the PD.FORM.089 rules count it toward one or more `bh.*` characteristics.
2. **Diagnostic evidence.** The Diagnostician can open an Artifact to verify a `cp.*` response, refine the confidence Assessment, or investigate a discrepancy. The Artifact does not automatically write a `cp.*` value.
3. **Development history.** The sequence of events shows which Roles and projects the user worked in.

**Hard boundary:** Artifact count ≠ quality of development. Neither commit count, Repository type, nor Role classification assigns a Mastery stage.

---

## 2. Storage contexts

| User Repository | Contents | Possible Roles | How it is observed |
|---|---|---|---|
| `personal-strategy/` | Dissatisfactions, strategy, Lifework Package, plans | Learner, Strategist | A document Change; Work Product completion is a separate event |
| `personal-knowledge-index/` | Notes, drafts, posts | Learner, Educator | A commit; publication is a separate, confirmed event |
| `PACK-personal/` | Formalizations, Methods, Distinctions | Learner, Researcher | A Change to a Pack entity after review |
| `personal-guide/` | Personal guides and completed assignments | Learner | Completion of an assignment or lesson, not the presence of a Template |

The Repository provides context but does not determine the Role. A draft in the Knowledge Index records activity in the Learner Role. Confirmed publication of the same text separately records activity in the Educator Role.

---

## 3. Classification: Artifact → Role

| Artifact type | Indicators | Possible Role | Constraint |
|---|---|---|---|
| Completed assignment | Has a response and a completion criterion | Learner | A Template without a response does not count as completion |
| Note / draft | Personal material that remains unpublished | Learner | Does not count as sharing with others |
| Strategy document | Records a decision about the planning horizon, Role, or projects | Learner / Strategist | The content confirms the Role, not the path |
| Publication | Has an intended recipient and a record of publication | Educator | Always requires manual confirmation |
| Pack entity | New or substantively changed formalization | Researcher | A mechanical edit does not establish the Researcher Role |
| Plan / Review | Plans work or reviews what happened | Learner | Intent does not establish execution |
| Systems analysis | Applies Distinctions to a real situation | Intellectual / Researcher | Review the content and what the Distinctions apply to |
| Project Work Product | Completed result with acceptance | Professional / another project Role | Keep it separate from a learning exercise |

When indicators overlap, the classifier stores the primary Role and additional evidence tags. It does not choose a "higher" Role to raise the Mastery stage.

---

## 4. Event Model

The related Activity Hub work defines the physical location of the `artifact_events` table. The normative logical contract is:

```
artifact_events
────────────────────────────────────────────────────────────────────
artifact_id                  UUID, PK
user_id                      UUID
repo                         TEXT
file_path                    TEXT
artifact_type                ENUM
primary_role                 ENUM
evidence_tags                TEXT[]
activity_domain              ENUM
source_event_id              UUID | NULL
current_stage_at_creation    INT 1..5 | NULL
attained_stage_at_creation   INT 1..5 | NULL
stage_evaluation_status      ENUM confirmed | indeterminate
classifier_source            ENUM deterministic | model | manual | confirmed
confidence                   FLOAT [0,1]
created_at                   TIMESTAMPTZ
indexed_at                   TIMESTAMPTZ
```

`current_stage_at_creation` is a historical snapshot of the Assessment at the time of creation. It can be `NULL` if the weekly bh window, telemetry, or core cp Profile is incomplete or out of date. `attained_stage_at_creation` stores the Learner's previously confirmed Mastery stage and can also be `NULL` before the first full Assessment. Neither administrative enrollment nor the Stage 1 learning narrative sets either field to 1 by default.

Minimum consistency Constraints for the snapshot:

```sql
CHECK (current_stage_at_creation IS NULL OR current_stage_at_creation BETWEEN 1 AND 5)
CHECK (attained_stage_at_creation IS NULL OR attained_stage_at_creation BETWEEN 1 AND 5)
CHECK (
  (stage_evaluation_status = 'confirmed' AND current_stage_at_creation IS NOT NULL)
  OR
  (stage_evaluation_status = 'indeterminate' AND current_stage_at_creation IS NULL)
)
CHECK (
  current_stage_at_creation IS NULL
  OR (attained_stage_at_creation IS NOT NULL
      AND attained_stage_at_creation >= current_stage_at_creation)
)
```

Both fields provide context only. An event cannot retroactively change them, confirm a Mastery stage, or use a stage from the learning narrative to qualify itself. `attained_stage_at_creation` records the Learner's Mastery stage, not a qualification level.

The table has no `w_weight`, `m1_weight` … `m4_weight` or `cp.*` fields. The old weights mixed the FORM.094 learning directions with the current RCS schema and let events bypass the Diagnostician.

---

## 5. Classifier

### 5.1 Three Steps

```
STEP 1. Deterministic indicators
  path + change type + publication/acceptance metadata
  → artifact_type, candidate_role, evidence_tags

STEP 2. Model for ambiguous content
  input: path, minimum necessary excerpt, diff-stat
  output: {type, role, evidence_tags, activity_domain, confidence}

STEP 3. Manual review
  if confidence < 0.7,
  or type ∈ {publication, completed-work-product},
  or the Role affects a critical decision
```

The model classifies the observation. It does not assess the Mastery stage or create `bh.*` or `cp.*` values.

### 5.2 Fail-closed

- No publication confirmation → `draft`, not `publication`.
- No acceptance criterion → `work-product-draft`, not a completed Work Product.
- No explicit duration → the event does not add hours to `bh.inv`.
- Unknown initiator → the event does not confirm `bh.agn`.
- Unclear whether the activity qualifies as substantive Practice → lower `confidence` and queue the event for review.

---

## 6. Routing into the current RCS

```
Artifact
  → classified Activity Hub event
  → permitted bh.* Aggregates from the Attester
  → independent cp.* dialogue and Audit by the Diagnostician
  → composition rule PD.FORM.089
```

| Observation | Possible behavioral consumer | What it cannot establish directly |
|---|---|---|
| Days of confirmed Practice in a Domain | `bh.sys`, `bh.stb` | `cp.rhy` |
| Explicit `slot_logged` or `lesson_completed` event | `bh.inv` under FORM.089 | Method Mastery (`cp.skl`) |
| Confirmed use of a Method | `bh.met` | Quality or depth of application |
| Reflection event with a specified weight | `bh.awr` | Maturity in `cp.wld` or `cp.int` |
| Explicitly identified initiator | `bh.agn` | `cp.agt` |
| Completed Work Product with `actual_hours` | `bh.scl` | Activity scope level or actual Change under FORM.093 |

PD.FORM.089 §12 specifies the exact event types and formulas. FORM.095 does not introduce parallel weights or promise a fixed ratio of automatic signals to self-reports.

### How the Diagnostician uses Artifacts

The Diagnostician uses an Artifact as verifiable evidence:

- asks the Learner to explain the choice of Method;
- checks whether the result addresses a real task;
- compares the account with the timeline;
- records the confidence level and Assessment date.

A `bh ↔ cp` discrepancy calls for clarification or an `indeterminate` status, not a `max()` rule or an automatic increase in Mastery stage.

---

## 7. Learning Artifact ≠ Creation Artifact

| | Learning Artifact | Creation Artifact |
|---|---|---|
| Purpose | Master or test a Method | Change a project, System, or recipient's Experience |
| Primary recipient | The user or instructor | An external user, team, or community |
| Examples | Assignment response, personal note, analysis for a learning exercise | Accepted Work Product, published material, formalization put into use |
| What it confirms | A learning action took place | A result was presented |
| What it does not confirm | Mastery stage or quality of Mastery | Stage 5 or actual Change without a separate check |

"Could this help someone else?" is a useful classification question, but it is not enough. The Artifact needs an actual recipient or acceptance.

---

## 8. Related documents

| Document | Relationship |
|---|---|
| **PD.FORM.089** | The only normative specification for routing events to the seven `bh.*` characteristics and assessing the thirteen `cp.*` characteristics |
| **PD.FORM.090** | Separate evidence determines the activity scope level. The Artifact name does not determine it |
| **PD.FORM.091** | Artifacts show movement on the map but do not calculate the user's position |
| **PD.FORM.093** | Actual Change requires separate confirmation. A publication or commit does not replace the gate |
| **PD.METHOD.025 — Learner Planning Cascade** | Plans and Reviews produce telemetry on how the Learner acts on the weekly hypothesis |
| **Related Activity Hub work** | Defines the physical schema and event catalog and implements Activity Hub |

---

*Created on 4 May 2026. Migrated to RCS v5.0.1 on 25 August 2026.*

