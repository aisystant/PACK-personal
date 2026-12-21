---
created: 2026-07-11
id: PD.WP.020
last_updated: 2026-07-11
name: Personal Guide Documents by Time Horizon
related:
  uses:
  - PD.FORM.089
  - PD.FORM.090
  - PD.QUAL.001
status: active
summary: 'The personal guide draws on three documents with different time horizons:
  Global (quarterly), Strategic (monthly), and Tactical (weekly). This specification
  defines each document''s inputs (data types 2.1–2.4), cadence, rebuild triggers,
  approval process, and weight in daily guide generation.'
---

# [PD.WP.020] Personal Guide Documents by Time Horizon

The personal guide draws on three documents with different time horizons, not on a flat set of overnight data. The pipeline creates each document once per period and updates it once per period OR when a specified event occurs. The documents live in the `horizons/` directory of the user's personal guide repository. The user can see them, and any file edit by the user becomes a new approved version.

Data types 2.1–2.4 follow the IWE data residency model (`FMT-exocortex-template/docs/DATA-RESIDENCY.md`): 2.1 — stable facts about the user (profile, goals, qualification); 2.2 — operational event stream (activity, health, work time); 2.3 — formalized personal knowledge (personal Pack, Lifework documents); 2.4 — personal practice that cannot be formalized (decision log, reflections).

## 1. Global Document

| Attribute | Value |
|---|---|
| Time horizon | Quarterly (or less often) |
| Rebuild triggers | The user attains the Strategist qualification level, which also activates the Global layer. The pipeline does not build this document before then. The user can also request a rebuild. |
| Inputs | Personal characteristics from the digital twin (2.1); a summary of formalized Lifework documents (personal charter, mission, principles) (2.3); the personal Pack, if one exists (2.3); the practice log for background (2.4) |
| Content | Who the person is and where they are going: values, Constraints, long-term goals, and personal characteristics. Includes a summary tailored to the guide, not the full Lifework text. |
| Approval | The user approves the document. If the user does not respond before the deadline, the pipeline accepts it automatically. The approval window is longer than for shorter horizons. |
| Weight in daily guide generation | Background (~0.1): informs tone, values, and Constraints, but does not supply topics. |

## 2. Strategic Document

| Attribute | Value |
|---|---|
| Time horizon | Monthly |
| Rebuild triggers | A change in qualification level, a change in Learner stage, or a user decision |
| Inputs | The approved Global Document (optional: until it exists, the pipeline builds without the Global layer and explicitly notes its absence); current qualification or stage and monthly goals from the digital twin and strategic context (2.1); the **qualification seed** — Platform Knowledge on how to work with the current qualification (Pack, `personal-guide-seeds/qualification-*.md`), which the pipeline uses once, only at this step; Dissatisfactions and the practice log (2.4); carry-over from the previous Strategic Document |
| Content | Direction for the month: how the user progresses in their qualification, how their worldview develops, what the programs emphasize, and what counts as Progress for the month |
| Approval | The user approves the document. If the user does not respond within N days, the pipeline accepts it automatically. |
| Weight in daily guide generation | Direction (~0.3): sets priorities, links topics to monthly goals, and guides qualification progression. |

## 3. Tactical Document

| Attribute | Value |
|---|---|
| Time horizon | Weekly |
| Rebuild triggers | A user correction |
| Inputs | The approved Strategic Document (direction for the month); weekly inputs: activity, reflections, and guide history (2.2, 2.4); the revised structure from the previous week (carry-over) |
| Content | Weekly STRUCTURE, not prose: a theme for the week plus 7 daily slots (topic, leverage point, and source program) that target the bottleneck |
| Approval | The user approves the document. If the user does not respond before the deadline, the pipeline accepts it automatically. The approval step does not block delivery. |
| Weight in daily guide generation | Required framework (1.0): sets the topic and leverage point for each day. |

## Invariants

- Each document has one time horizon and one creation cadence. The pipeline rebuilds it outside the schedule only when a specified event occurs or the user decides to rebuild it.
- A lack of response from the user does not block the pipeline. It automatically accepts each document when its approval window expires. Longer horizons have longer windows.
- The qualification seed is Platform Knowledge from the Pack. It stays in the Strategic Document and does not feed directly into overnight generation.
- The daily guide header shows the freshness of each document (ok / stale / missing). A stale document does not block delivery, but the header clearly marks it as stale.
- Weights are tunable pipeline parameters, not Knowledge constants. The pipeline specification in the DS repository holds their current values. This document defines only their roles: framework, direction, and background.

