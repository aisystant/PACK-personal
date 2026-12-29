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
summary: A method for asynchronous feedback through structured reflection. The practitioner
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

> **The author retired this method on 16 December 2026. The steps the person performs (what they did, what they did not do, what they learned, and what they plan to do tomorrow) are already part of closing the day in [PD.METHOD.012 Day Rhythm](./PD.METHOD.012-day-rhythm.md). Reading the answers is the AI environment's job and belongs in the personal guide documentation, not in the person's method. The question "Why am I doing this?" does not carry over to the day close. The person checks how their tasks support the program in the weekly [Strategizing](./PD.METHOD.008-strategizing.md) session. The author's five-paragraph weekly reflection draft will become a separate method in due course.** The text below remains unchanged for the historical record.

## How the method works

The practitioner completes a structured reflection form (five questions, five minutes). The Tailor agent reads the answers the next time it renders the personal guide and uses them in two places:

- **Answer 3** → check the phase transition gate (PD.FORM.087)
- **Answer 5** → supply context for tomorrow's daily

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Short form (five questions, five minutes) ↔ enough information for the phase transition gate | The form stays short so it is easy to complete. Yet the phase transition gate (PD.FORM.087) relies on answer 3, so a short written answer informs a decision with real consequences. |
| Asynchronous read-back ↔ timely context for tomorrow's daily | The Tailor reads the last seven days of `history/*-reflection.md` at the next render, not when the practitioner submits the form. Answer 5 still needs to provide context for tomorrow's daily, so the delay can make the answer stale. |
| Growing archive (no overwrites) ↔ limited reading window | The archive in `history/` grows without overwriting entries, but the Tailor reads only the last seven days. Older entries remain in the archive but no longer influence the guide. |

## Steps

1. At the first render (step 6.8), copy `reflection-template.md` to `history/<date>-reflection.md`.
2. The practitioner answers the five questions after a session or at the end of the day.
3. At the next render, the Tailor reads the last seven days of `history/*-reflection.md`.
4. The Tailor routes answer 3 to the phase transition gate and answer 5 to tomorrow's daily.

## Key pattern

**"Short form → agent read-back"** = asynchronous feedback without a live conversation. Use it in any recurring process, such as a review or a day close, where the user provides structured input for the agent to use later.

## Invariants

- The practitioner completes the form, not the agent.
- The agent reads the answers in a separate cycle, not while the practitioner fills out the form.
- The history/ archive grows without overwriting entries.

## Applicability

The method is not specific to the personal guide. It also applies to Week Close reviews, month-end self-assessments, and any personal log an agent needs to use.

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. This does not duplicate "Failure Modes": that section describes what can go wrong; this one describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| The practitioner mistakes completing the form for reflecting | The practitioner focuses on finishing the form instead of thinking through the answers. The invariants require the practitioner to complete the form but do not guarantee the quality of the answers. An entry in `history/` starts to count as proof that reflection took place. |
| The practitioner mistakes read-back for a conversation rather than a one-way read | Knowing the agent will read the answers, the practitioner writes to it as if expecting a reply. The invariants say read-back takes place in a separate cycle. No reply comes, but the practitioner's attention shifts to waiting for one. |

---

> 23 July 2026 — The method card moved to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the method. The person's steps belong in PD.METHOD.012, and the agent's read-back belongs in the personal guide documentation.

