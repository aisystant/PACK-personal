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
summary: '"Event Model for creator artifacts: personal repository × artifact type
  × role performer’s role. An artifact becomes an Activity Hub event and can feed
  the characteristics that FORM.089 allows. Only the Diagnostician determines cp slices,
  using rubrics and evidence. Direct W/M1–M4 weights and automatic writes to cp are
  prohibited."'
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

A **creator artifact** is a recorded result of a user’s learning or creative activity: a file, a work product, a publication, or a change to formalized knowledge. A commit confirms that the underlying material changed. On its own, it does not establish quality, time spent, mastery of a method, or stage.

Artifacts serve three purposes:

1. **Behavioral telemetry.** A classified artifact becomes a canonical Activity Hub event. Only then can the PD.FORM.089 rules count it toward one or more `bh.*` characteristics.
2. **Diagnostic evidence.** The Diagnostician can open an artifact to verify a `cp.*` answer, refine the confidence assessment, or investigate a discrepancy. An artifact does not automatically write a `cp.*` value.
3. **Development history.** The sequence of events shows which roles the user performed and which projects they worked on.

**Strict boundary:** artifact count ≠ quality of development. Neither the number of commits, the repository type, nor the role classification determines a stage.

---

## 2. Storage contexts

| User repository | Contents | Possible roles | How activity is observed |
|---|---|---|---|
| `personal-strategy/` | Dissatisfactions, strategy, Lifework package, plans | Learner, Strategist | A document changes; completing a work product is a separate event |
| `personal-knowledge-index/` | Notes, drafts, posts | Learner, Educator | A commit; publication is a separate, confirmed event |
| `PACK-personal/` | Formalizations, methods, distinctions | Learner, Researcher | A pack entity changes and passes a check |
| `personal-guide/` | Personal guides and completed assignments | Learner | An assignment or lesson is completed; the presence of a template does not count |

The repository provides context but does not determine the role. A draft in the Knowledge Index shows activity in the learner role. Confirmed publication of the same text is separate evidence of activity in the educator role.

---

## 3. Artifact-to-role classification

| Artifact type | Indicators | Possible role | Constraint |
|---|---|---|---|
| Completed assignment | Includes an answer and a completion criterion | Learner | A template without an answer does not count as completion |
| Note / draft | Unpublished personal material | Learner | Does not count as sharing knowledge with others |
| Strategy document | Records a decision about a planning horizon, roles, or projects | Learner / Strategist | The content, not the path, confirms the role |
| Publication | Has an intended audience and has been published | Educator | Always requires manual confirmation |
| Pack entity | A new or substantially revised formalization | Researcher | A mechanical edit does not establish the researcher role |
| Plan / review | Plans future activity or reviews what happened | Learner | Intent is not execution |
| Systems analysis | Applies distinctions to a real situation | Intellectual / Researcher | Check the content and what it applies to |
| Project work product | A completed result that has been accepted | Professional / another project role | Distinguish it from a learning exercise |

When indicators overlap, the classifier stores the primary role and additional evidence tags. It does not choose a “higher” role to raise the stage.

---

## 4. Event Model

The logical contract below is normative. It does not specify the physical location of the `artifact_events` table:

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

`current_stage_at_creation` records the stage assessment as of the event’s creation. It can be `NULL` if the weekly bh window, telemetry, or core cp profile is incomplete or out of date. `attained_stage_at_creation` records the learner’s previously confirmed stage. It can also be `NULL` before the first complete assessment. Neither administrative enrollment nor the stage 1 learning narrative sets either field to 1 by default.

Minimum snapshot consistency constraints:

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

Both fields provide context only. An event cannot rewrite them retroactively, confirm a stage, or use a narrative stage to qualify itself. `attained_stage_at_creation` records the learner’s stage, not a qualification degree.

The table has no `w_weight`, `m1_weight` … `m4_weight` or `cp.*` fields. The old weights mixed the FORM.094 learning tracks with the current RCS scheme and bypassed the Diagnostician.

---

## 5. Classifier

### 5.1 Three steps

```
STEP 1. Deterministic indicators
  path + change type + publication/acceptance metadata
  → artifact_type, candidate_role, evidence_tags

STEP 2. Model for ambiguous content
  input: path, smallest necessary excerpt, diff-stat
  output: {type, role, evidence_tags, activity_domain, confidence}

STEP 3. Manual review
  if confidence < 0.7,
  or type ∈ {publication, completed-work-product},
  or the role affects a critical decision
```

The model classifies the observation. It does not assess the stage or create `bh.*` or `cp.*` values.

### 5.2 Fail-closed

- No publication confirmation → `draft`, not `publication`.
- No acceptance criterion → `work-product-draft`, not a completed work product.
- No explicit duration → the event adds no hours to `bh.inv`.
- Unknown initiator → the event does not provide evidence for `bh.agn`.
- Unclear whether the activity involved substantive practice → lower `confidence` and queue the event for review.

---

## 6. Route into the current RCS

```
artifact
  → classified Activity Hub event
  → permitted bh.* aggregates maintained by the Attestor
  → independent cp.* dialogue and audit by the Diagnostician
  → composition rule PD.FORM.089
```

| Observation | Possible behavioral consumer | What must not be inferred directly |
|---|---|---|
| Days of confirmed practice in the domain | `bh.sys`, `bh.stb` | `cp.rhy` |
| Explicit `slot_logged` or `lesson_completed` event | `bh.inv` under FORM.089 | Method mastery (`cp.skl`) |
| Confirmed use of a method | `bh.met` | Quality or depth of application |
| Reflection event with a prescribed weight | `bh.awr` | Maturity in `cp.wld`/`cp.int` |
| Explicitly identified initiator | `bh.agn` | `cp.agt` |
| Completed work product with `actual_hours` | `bh.scl` | Scope level or real change under FORM.093 |

PD.FORM.089 §12 lists the exact event types and formulas. FORM.095 does not introduce a separate set of weights or specify a fixed ratio of automated signals to self-reports.

### How the Diagnostician uses artifacts

The Diagnostician uses an artifact as verifiable evidence:

- asks the user to explain why they chose the method;
- checks whether the result addresses a real task;
- compares the user’s account with the timeline;
- records the confidence level and assessment date.

A `bh ↔ cp` discrepancy calls for clarification or an `indeterminate` status, not a `max()` rule or an automatic stage increase.

---

## 7. Learning artifact ≠ creative artifact

| | Learning artifact | Creative artifact |
|---|---|---|
| Purpose | Master or test a method | Change a project, a system, or the recipient’s experience |
| Primary audience | The user or an instructor | An external user, a team, or a community |
| Examples | An assignment answer, a personal note, a practice analysis | An accepted work product, published material, a formalization put into use |
| What it confirms | A learning activity took place | A result was presented |
| What it does not confirm | Stage or how well the learner masters the method | Stage 5 or real change without a separate check |

“Could this help someone else?” is a useful classification question, but it is not enough. The result needs a real recipient or formal acceptance.

---

## 8. Related documents

| Document | Relationship |
|---|---|
| **PD.FORM.089** | The sole governing specification for routing events to the seven `bh.*` characteristics and assessing the thirteen `cp.*` characteristics |
| **PD.FORM.090** | Scope level depends on separate evidence, not the artifact’s name |
| **PD.FORM.091** | Artifacts show movement on the map but do not determine the user’s position on their own |
| **PD.FORM.093** | Real change requires separate confirmation. A publication or commit does not replace the gate |
| **PD.METHOD.025** | In the Learner Planning Cascade, plans and reviews provide telemetry on how the learner follows through on the weekly hypothesis |

---

*Created: 4 May 2026. Migration to RCS v5.0.1: 25 August 2026.*

