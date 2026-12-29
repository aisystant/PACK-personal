---
id: PD.WP.020
name: Personal Guide Planning Horizon Documents
aliases:
- Personal Guide Horizon Documents
status: active
summary: 'The personal guide draws on three documents with different planning horizons:
  Global (quarter), Strategic (month), and Tactical (week). This entry specifies the
  inputs (data types 2.1–2.4), update frequency, rebuild triggers, approval process,
  and weight in daily guide generation for each document.'
created: 2026-07-11
last_updated: 2026-12-28
related:
  uses:
  - PD.FORM.089
  - PD.FORM.090
  - PD.QUAL.001
---

# [PD.WP.020] Personal Guide Planning Horizon Documents

The personal guide draws on three documents with different planning horizons instead of a flat set of overnight data. The pipeline creates each document once in its own period and updates it once per period or when a trigger occurs. The documents are in the `horizons/` directory of the user's personal guide repository. The user can view them, and any edit the user makes becomes the new approved version.

Data types 2.1–2.4 follow the IWE data residency model (`FMT-exocortex-template/docs/DATA-RESIDENCY.md`): 2.1 — stable facts about the user (profile, goals, qualification); 2.2 — operational event stream (activity, health, work time); 2.3 — formalized personal knowledge (personal Pack, Lifework documents); 2.4 — personal practice that cannot be formalized (a record of decisions and reflections).

## 1. Global Document

| Characteristic | Value |
|---|---|
| Horizon | Quarter (or less often) |
| Rebuild triggers | The user earns the Strategist qualification degree. This also enables the global layer: the pipeline does not build the document before then. The user can also choose to rebuild it. |
| Inputs | Personal characteristics from the digital twin (2.1); a summary of formalized Lifework documents: personal charter, mission, and principles (2.3); the personal Pack, if available (2.3); the practice record as background (2.4) |
| Content | “Who this person is and where they are going”: values, constraints, long-term goals, and characteristics. A summary for the guide, not the full Lifework text. |
| Approval | The user approves the document. If the user does not respond, the pipeline accepts it automatically after a timeout. The response window is longer than for shorter horizons. |
| Weight in daily generation | Background (~0.1): informs tone, values, and constraints but does not supply topics. |

## 2. Strategic Document

| Characteristic | Value |
|---|---|
| Horizon | Month |
| Rebuild triggers | A change in qualification degree, a change in learner stage, or a decision by the user |
| Inputs | The approved Global Document, if available. Until it exists, the pipeline builds the Strategic Document without the global layer and explicitly marks it as missing. Other inputs are the current qualification degree and stage and the month's goals from the digital twin and strategic context (2.1); the **qualification seed** — platform knowledge about how to work at this qualification degree (Pack, `personal-guide-seeds/qualification-*.md`), used once and only at this step; dissatisfactions and the practice record (2.4); and the previous Strategic Document (carry-over). |
| Content | Direction for the month: how the user advances in their qualification, how their worldview develops, what the programs emphasize, and what counts as progress that month. |
| Approval | The user approves the document. If the user does not respond within N days, the pipeline accepts it automatically. |
| Weight in daily generation | Direction (~0.3): sets priorities, links topics to monthly goals, and guides qualification progress. |

## 3. Tactical Document

| Characteristic | Value |
|---|---|
| Horizon | Week |
| Rebuild triggers | An adjustment by the user |
| Inputs | The approved Strategic Document (direction for the month); the week's activity, reflections, and guide history (2.2, 2.4); and the previous week's structure, with adjustments (carry-over) |
| Content | Weekly STRUCTURE, not prose: a weekly topic and 7 daily slots (topic, lever, source program) that target the bottleneck. |
| Approval | The user approves the document. If the user does not respond, the pipeline accepts it automatically after a timeout. This does not block delivery. |
| Weight in daily generation | Framework (1.0): required; sets the topic and lever for each day. |

## Invariants

- Each document has one horizon and one creation period. The pipeline rebuilds it outside the schedule only when a specified trigger occurs or the user decides to rebuild it.
- A lack of response does not block the pipeline. The pipeline automatically accepts each document after its horizon-specific timeout. Longer horizons have longer response windows.
- The qualification seed is platform knowledge from the Pack. The overnight generation process does not use it directly. It is part of the Strategic Document.
- The daily guide header shows each document's freshness (ok / stale / missing). A stale document does not block delivery, but the header marks it as stale.
- Weights are tunable pipeline parameters, not fixed values in the knowledge base. The pipeline specification in the DS repository holds the current values. This document describes only their roles (framework / direction / background).

