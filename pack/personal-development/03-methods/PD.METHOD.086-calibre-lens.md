---
id: PD.METHOD.086
name: Caliber Lens
name_en: Caliber Lens
type: method
status: draft
summary: A submethod for full Strategizing sessions from stage 4 onward. Assign a
  system level to each dissatisfaction to inform the vision field. Determine caliber
  from what the person has created. Assess three scope fields separately (vision,
  action, and documents), compare vision with action, check the Lifework document
  set, and record one recommendation with a reminder schedule. Caliber broadens the
  view of what lies ahead rather than ruling out projects.
sota: hypothesis
created: 2026-12-11
last_updated: 2026-12-16
related:
  follows: []
  precedes: []
  produces: []
  see_also:
  - PD.METHOD.008
  uses:
  - PD.FORM.090
  - PD.FORM.091
  - PD.FORM.080
  - PD.FORM.027
  - PD.CHR.007
  - PD.METHOD.018
tags:
- caliber
- scope
- lifework
- strategizing
---

# PD.METHOD.086 — Caliber Lens

> The Caliber Lens has no separate code in the catalog of lifestyle and work methods for the AI era. It is a submethod of a full [Strategizing](PD.METHOD.008-strategizing.md) session (PD.METHOD.008): part 2b of the weekly session and part 3b of the monthly session. The catalog records the link to the program.

## Definition

The Caliber Lens is a submethod of a full Strategizing session. The person assesses three scope fields separately: what they see (vision), what they do (action), and what their mature Lifework documents establish (documents). They compare vision with action, check the document set for their level, and record one recommendation for the next document. Caliber acts as a lens: it gives the person a clearer view of their current level and what lies ahead. It does not act as a filter that rules out ambitious projects.

## Purpose

When a project exceeds the person's current caliber, the lens helps them identify what is missing (skills, resources, allies, or documents) instead of abandoning the project. Keeping the fields separate prevents the person from mistaking vision for action or the existence of a document for actual scope.

## Method components

### Weekly part (part 2b of the full weekly session)

| Part | What to do | Completion criterion |
|---|---|---|
| System levels of dissatisfactions | Assign a system level to each dissatisfaction ([PD.FORM.027](../02-domain-entities/formalizations/PD.FORM.027-system-levels.md)). Use the system level to inform the vision field, not to calculate caliber | Each dissatisfaction on the list has a recorded system level |
| Caliber | Determine caliber ([PD.CHR.007](../02-domain-entities/characteristics/PD.CHR.007-personality-caliber.md), levels 1–5) from what the person has created. Use the highest level at which a system they created already operates and produces an observable result. Dissatisfactions do not raise caliber | The record gives the caliber and the system that confirms it |
| Vision field (V_scope) | Use the questions in [PD.FORM.091 §6.1](../02-domain-entities/formalizations/PD.FORM.091-creator-growth-map.md) to identify the highest scope category that the list of dissatisfactions consistently supports. Check audience and responsibility. System level informs this assessment but does not replace it. If the category is unclear, record “ambiguous.” If no category has a persistent dissatisfaction, record “unconfirmed” | The record gives a category or one of the two labels |
| Action field (A_scope) | Identify the highest category in which the person has made an observable change or taken on responsibility. A Lifework document is not required, and its absence does not lower the field. If no action is confirmed, record “unconfirmed,” not “zero” | The record gives a category with an example of action, or “unconfirmed” |
| Document field (D_scope) | Identify the highest category with a mature Lifework document under the advancement criteria in [PD.FORM.090 §6.1](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md). The time needed for maturity depends on the transition | The record gives a category |
| Comparing vision and action | Compare the vision and action fields on the same scale. Record a qualitative status: aligned (aligned), vision is in the next category up (adjacent_frontier), vision ahead (vision_ahead), action ahead (action_ahead), unconfirmed (unconfirmed), or ambiguous (ambiguous). Compare the order of categories; do not subtract values from different scales. This comparison examines the gap between vision and caliber, which provides the basis for the action field | The record gives the status |
| Document set check | Check the minimum complete document set from the first scope level through the document field ([PD.FORM.090 §6](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)). Address any gap or problem at these levels first. Recommend a document for the next category up only if the readiness criteria for that transition are met ([PD.FORM.090 §6.1](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)): the lower-level document is mature, and the action field already contains a real example from the target category. The mastery stage ([PD.FORM.080](../02-domain-entities/formalizations/PD.FORM.080-stage-direction-normative-matrix.md)) determines only how much support to provide. It does not determine readiness | The record confirms that the set is intact or identifies the document that needs attention |
| Recommendation | Add one recommendation to the session record. Include the level, document, date, status, and reminder schedule | The session record contains one recommendation with a status |

### Monthly part (part 3b of the monthly session)

| Part | What to do | Completion criterion |
|---|---|---|
| Review the fields | State all three fields and the qualitative status. Record document maturity, changes in the action and vision fields, and the direction of any change in status. Do not subtract values from different scales | The record gives the three fields, the status, and the direction of change |
| Recalculate caliber | Recalculate caliber ([PD.CHR.007](../02-domain-entities/characteristics/PD.CHR.007-personality-caliber.md)) to account for what the person created during the month. Use the highest level supported by everything they have created to date | The record gives the caliber for the new month, how it differs from the previous caliber, and the system that confirms it |
| Check the next scope level | If the document field rises, check the document set for the next scope level up ([PD.FORM.090 §6](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)) | The record confirms that the set for the next scope level is intact or identifies what is missing |

### Recommending the next document and setting reminders

> On 16 December 2026, the pack author decided to move the recommendation mechanism from Composing a Scope-Level Document (PD.METHOD.018) to the Caliber Lens. The pack author confirmed the rest of the Caliber Lens on 15 December 2026 and confirmed the main text of this subsection on 16 December 2026. The implementation details still need to move to the Strategizing session skill description: where the AI environment stores the recommendation in the session record, how many sessions or days it waits before a reminder, and when it withdraws a recommendation that gets no response.

**Recommendation rules.**
- Use only the activity scope categories in [PD.FORM.090](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md) for the vision and action fields. Use system levels ([PD.FORM.027](../02-domain-entities/formalizations/PD.FORM.027-system-levels.md)) as supporting evidence, not as values to subtract across scales.
- Fill lower-level gaps first. If the set is missing a lower-level document, recommend that document instead of the next one up.
- Recommend at most one document from the level immediately above the document field. A high vision field does not justify skipping intermediate documents.
- If the next document is not yet appropriate, recommend an action that strengthens practice at the current level instead.
- The mastery stage determines how much explanation and support to provide. It neither enables nor blocks work on the next-level document.
- For a new participant without documents, record the action field as “unconfirmed” and the document field as “none,” not as zero. Start with a reversible level 1 personal project that leaves an observable result.

**Statuses and reminders.**

| Recommendation status | What the AI environment (or mentor) does in later full sessions |
|---|---|
| Proposed | States the recommendation: “I recommend drafting the level N [document]” |
| Proposed, with no progress for several sessions | Gives a reminder. If the recommendation keeps coming up without progress, asks the person whether to start now, get a monthly reminder, or drop it |
| Remind in a month | Asks once a month: “A month ago, we discussed [document]. Has anything changed?” |
| Declined | Gives no reminders. Revisits the recommendation only when new evidence appears in one of the three fields |
| In progress | Gives no reminders. The person continues working on the document as usual |
| Done (the document has been in use for the required period) | Recalculates the document field. Makes a new recommendation only after checking readiness again |

The person chooses the status and reminder schedule. The AI environment records and follows their choice.

**Common failures in the recommendation process.**
- The recommendation comes too soon: a higher-level document is proposed before the lower-level document matures. Keep the recommendation focused on an action at the current level.
- The comparison mixes scales: a system level number is treated as a document scope level. Use [PD.FORM.091 §6.1](../02-domain-entities/formalizations/PD.FORM.091-creator-growth-map.md) to compare the fields and keep any ambiguity explicit.
- Several higher-level recommendations appear at once. Keep one and drop the others.
- A lower-level gap goes unnoticed: the recommendation calls for a level 4 document while the level 2 document is missing. Recommend the missing lower-level document instead.
- Reminders continue indefinitely: a recommendation stays in “Remind in a month” for months. Ask whether it is still relevant and drop it if the person says no.

### When caliber assessment starts

On 11 December 2026, the pack author decided that caliber assessment starts at mastery stage 4. Assign system levels and calculate or recalculate caliber only when applying the Caliber Lens in a full session. Previously, everyone did these steps in every session.

### Caliber and the three fields

[PD.FORM.027 §3](../02-domain-entities/formalizations/PD.FORM.027-system-levels.md) defines caliber as the highest system level at which a system the person created already operates. The Creator Growth Map also tracks two observations: the scope of vision and the scope of action. On 16 December 2026, the pack author decided that only what the person has created counts toward caliber and that vision remains a separate field. [PD.FORM.091 §8](../02-domain-entities/formalizations/PD.FORM.091-creator-growth-map.md) bases caliber on what the person has created, not on their ability to reason about scope. The Lifework document set records how caliber translates into practice (§7). It provides the basis for the document field.

**How to determine caliber (decision of 16 December 2026).** Use the highest level on the caliber scale at which a system the person created already operates, as specified in [PD.FORM.091 §8](../02-domain-entities/formalizations/PD.FORM.091-creator-growth-map.md). The system levels of the person's dissatisfactions show what they see and inform the vision field. The lens uses the gap between vision and caliber to identify what is missing, not to rule out a project. The pack author rejected the previous approach of deriving caliber from the system levels of dissatisfactions because it substitutes vision for what the person has created.

**Open question for the pack author:** The pack does not define how caliber levels 1–5 map to the four caliber values in [PD.FORM.027 §3](../02-domain-entities/formalizations/PD.FORM.027-system-levels.md) or to the six activity scope categories in [PD.FORM.090](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md). For now, record caliber with the system that supports it and report the three fields using scope categories.

### Who does what

The person determines and confirms the fields. The AI environment (or mentor) asks the check questions, suggests a category based on the records, and carries forward the recommendation from the previous full session. The category and recommendation remain proposals until the person confirms them.

## When to use it

- Use it in a full Strategizing session (the first session of the month or a session the person requests) if the person is at mastery stage 4 or higher.
- Use it when a project exceeds the person's current caliber and they need to identify what is missing.

## When not to use it

- Do not use it in a short weekly session.
- Do not use it at stages 1–3. The lens requires the document set and formal descriptions of scope. Choosing the week's tasks does not require it.
- If the goal is to choose the week's tasks, use the weekly [Strategizing](PD.METHOD.008-strategizing.md) session (PD.METHOD.008).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Dissatisfaction List | Supports the vision field | Yes |
| Records of completed actions and responsibilities taken on | Support the action field | Yes |
| Lifework document set | Documents for the activity scope levels, from the personal charter to the Lifework constitution ([PD.FORM.090](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)). Use [Composing a Scope-Level Document](PD.METHOD.018-lifework-pack-composition.md) (PD.METHOD.018) to assemble the set | Yes |
| Recommendation from the previous full session | The recommendation and its status from the previous full session record | No (there is none on first use) |

## Result and how to check it

| Output | Description |
|---|---|
| Lens entry in the Strategizing session record | The vision, action, and document fields; qualitative status; caliber with supporting evidence; and one recommendation with its level, document, date, status (proposed / in progress / done / remind in a month / declined), and next reminder date. There is no separate recommendation list. The next full session carries forward the recommendation and its status from the previous record, even if the person declined it. The session record has no separate work product card (see the weekly session result in [PD.METHOD.008](PD.METHOD.008-strategizing.md)), so the `produces` field is empty. See “Recommending the next document and setting reminders” above |

**Result check:** The session record lists the three fields separately and provides evidence for each: a dissatisfaction, an action, and a document, respectively. It contains one recommendation with a status. It also records the caliber and the system the person created that confirms it.

**First-use criterion.** The session record names the three scope fields separately, gives the basis for each, and includes one recommendation for the next document.

## Related methods

| Method | Relationship |
|---|---|
| [PD.METHOD.008](PD.METHOD.008-strategizing.md) Strategizing | Parent method: the lens is part 2b of the full weekly session and part 3b of the full monthly session |
| [PD.METHOD.018](PD.METHOD.018-lifework-pack-composition.md) Composing a Scope-Level Document | Comes first: the person creates the documents that the lens checks. See [PD.FORM.090 §6.1](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md) for the advancement criteria |

## Key distinctions

| Distinction | Link | Why it matters |
|---|---|---|
| Caliber as a lens ≠ caliber as a filter | [PD.CHR.007](../02-domain-entities/characteristics/PD.CHR.007-personality-caliber.md) | When a project exceeds the person's caliber, identify what is missing instead of abandoning the project |
| Vision ≠ action ≠ document | [PD.FORM.091 §6.1](../02-domain-entities/formalizations/PD.FORM.091-creator-growth-map.md) | The three fields use different evidence. Do not subtract one field from another |
| Mastery stage ≠ document readiness | [PD.FORM.080](../02-domain-entities/formalizations/PD.FORM.080-stage-direction-normative-matrix.md) | The stage determines how much support to provide, not whether the person is ready for the next-level document |

## Forces

| Force | Tension |
|---|---|
| Caliber as a lens ↔ caliber as a filter | Caliber should broaden the person's view of what lies ahead, not block ambitious projects. A judgment about what is missing can easily turn into a judgment that rules out the project |

## Common failures

- The person drafts a higher-level document before the lower-level document matures. This gives the appearance of advancement without actual progress (see “Signs of apparent advancement” in [PD.FORM.090 §6.1](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).
- The person collapses the fields into one number and treats vision as action.

## SoTA

**Status:** `hypothesis`. The link between activity scope and the corresponding Lifework document comes from the pack author's framework and needs external verification (see [PD.FORM.090](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md) and [PD.METHOD.018](PD.METHOD.018-lifework-pack-composition.md)).

**Revisit criterion:** Revisit the method if other people who apply it find that assessing the fields separately does not change their choice of projects or recommendations compared with a single caliber assessment.

## Status

Draft. The Caliber Lens is a separate submethod of [Strategizing](PD.METHOD.008-strategizing.md) (PD.METHOD.008). In line with PD.FORM.091, `adjacent_frontier` means that vision is in the next category up. On 11 December 2026, the pack author decided that caliber assessment starts at mastery stage 4.

**Work product of the Caliber Lens (decision of 16 December 2026):** The lens entry in the Strategizing session record. There is no separate recommendation list.

> 15 December 2026 — The pack author confirmed the text. The status remained draft pending decisions on how to calculate caliber and what work product the lens produces.
> 16 December 2026 — The recommendation and reminder rules moved from PD.METHOD.018 to this method. The advancement criteria now refer to PD.FORM.090 §6.1.
> 16 December 2026 — The pack author confirmed the recommendation and reminder subsection.
> 16 December 2026 — The pack author resolved both open questions: caliber reflects what the person has created, and the system levels of dissatisfactions inform the vision field. The work product is the lens entry in the session record, with no separate recommendation list.
>
> 17 December 2026 — The pack author confirmed the updated caliber definition.

