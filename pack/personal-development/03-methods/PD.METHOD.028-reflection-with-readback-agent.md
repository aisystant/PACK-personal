---
created: 2026-05-13
id: PD.METHOD.028
last_updated: 2026-12-16
related:
  see_also:
  - PD.METHOD.025
  supports:
  - PD.FORM.087
  - PD.FORM.089
status: deprecated
summary: An asynchronous feedback method based on structured reflection. The practitioner
  answers five questions in five minutes. The Tailor agent reads the answers the next
  time it renders the personal guide and uses them to update it. Answer 3 → phase
  transition gate (PD.FORM.087). Answer 5 → context for tomorrow's daily.
tags:
- reflection
- read-back
- async-feedback
- tailor
- personal-guide
- phase-gate
- history
type: method
---

# [PD.METHOD.028] Reflection with Agent Read-Back

> **The author retired this method on 16 December 2026. [PD.METHOD.012 Day Rhythm](./PD.METHOD.012-day-rhythm.md) already covers what the practitioner did, what they did not do, what they learned, and what they plan to do tomorrow. Reading the answers is the AI environment's job. It belongs in the personal guide documentation, not in the practitioner's method. The question "Why am I doing this?" does not move to the day close. The practitioner checks how their activities connect to the program during the weekly [Strategizing](./PD.METHOD.008-strategizing.md) session (PD.METHOD.008). The author's five-paragraph weekly reflection template will be added later as a separate method.** The text below remains unchanged as a historical record.

## How the method works

The practitioner fills out a structured reflection form (five questions in five minutes). The Tailor agent reads the answers the next time it renders the personal guide and uses them in two places:

- **Answer 3** → check the phase transition gate (PD.FORM.087)
- **Answer 5** → supply context for tomorrow's daily

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Short form (five questions in five minutes) ↔ enough information for the phase transition gate | The method keeps the form short so it is easy to complete. But the phase transition gate (PD.FORM.087) relies on Answer 3, so a decision with real consequences rests on a short written answer. |
| Asynchronous read-back ↔ timely context for tomorrow's daily | The Tailor reads the last seven days of `history/*-reflection.md` at the next render, so there is a delay. Answer 5 is meant to provide context for tomorrow's daily, but it may no longer apply by the time the Tailor reads it. |
| Growing archive (no overwrites) ↔ limited reading window | The invariants require the `history/` archive to grow without overwriting entries. The Tailor only reads the last seven days, so older entries remain in the archive but no longer affect the guide. |

## Mechanics

1. On the first render (Step 6.8), the Tailor copies `reflection-template.md` to `history/<date>-reflection.md`.
2. The practitioner answers five questions after a session or at the end of the day.
3. At the next render, the Tailor reads the last seven days of `history/*-reflection.md`.
4. The Tailor routes Answer 3 to the phase transition gate and Answer 5 to tomorrow's daily.

## Key pattern

**"Short form → agent read-back"** provides asynchronous feedback without a live conversation. Use this pattern in any recurring process, such as a review or Day Close, where an agent needs to use structured input from a user later.

## Invariants

- The practitioner fills out the form, not the agent.
- The agent reads the answers in a separate cycle, not while the practitioner fills out the form.
- The `history/` archive grows without overwriting existing entries.

## Applicability

The method is not specific to the personal guide. It also works for Week Close reviews, month-end self-assessments, and any personal log whose entries an agent needs to use later.

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. "Failure Modes" describes what goes wrong. This section describes where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| Filling out the form feels like reflection in itself | The practitioner focuses on completing the form rather than thinking through the answers. The invariants require the practitioner to fill out the form, but they do not ensure thoughtful answers. An entry in `history/` can look like proof that reflection took place. |
| Read-back feels like a conversation rather than a one-way reading | Knowing that the agent will read the answers, the practitioner writes as if speaking to someone who will respond. But the agent reads the answers in a separate cycle and does not reply. The practitioner's attention shifts to waiting for a conversation that does not happen. |

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the method. PD.METHOD.012 covers the practitioner's steps, and the personal guide documentation covers how the agent reads the answers.

