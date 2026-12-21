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
summary: An asynchronous feedback method based on structured Reflection. The pilot
  answers five questions in five minutes. The Tailor agent reads the answers the next
  time it renders the personal guide and incorporates them into the guide. Answer
  3 informs the gate for moving between phases (PD.FORM.087). Answer 5 provides context
  for tomorrow's daily assignment.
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

# [PD.METHOD.028] Reflection with Read-Back Agent

> **The author retired this Method on 16 December 2026. Day Close already covers the pilot's steps: what they did, what they did not do, what they learned, and what they plan to do tomorrow. See [PD.METHOD.012 Day Rhythm](./PD.METHOD.012-day-rhythm.md). Reading the answers is the AI Environment's job, so it belongs in the personal guide description, not in the Method the pilot follows. Day Close does not take on the question “Why am I doing this?” The pilot checks how their work relates to the program during the weekly [Strategizing session (PD.METHOD.008)](./PD.METHOD.008-strategizing.md). The author plans to add a separate Method for weekly Reflection based on a five-paragraph template.** The text below remains unchanged as a historical record.

## Method at a glance

The pilot fills out a structured Reflection form (five questions, five minutes). The Tailor agent reads the answers the next time it renders the personal guide and uses them in two places:

- **Answer 3** → check the gate for moving between phases (PD.FORM.087)
- **Answer 5** → provide context for tomorrow's daily assignment

## Forces

_(Optional) The competing pressures the Method balances._

| Force | Tension |
|-------|---------|
| Short form (five questions, five minutes) ↔ enough information for the phase transition gate | The Method keeps the form short so it is easy to complete. But the gate for moving between phases (PD.FORM.087) uses Answer 3, so a decision with real consequences depends on a short written answer. |
| Asynchronous read-back ↔ timely context for tomorrow's daily assignment | At the next render, the Tailor reads the past seven days of `history/*-reflection.md`, so there is a delay. But Answer 5 is meant to inform tomorrow's daily assignment. The read window can include answers written for an earlier day. |
| Growing archive (no overwrites) ↔ limited read window | The Invariants require the `history/` archive to grow without overwriting entries, but the Mechanics limit reads to seven days. Entries accumulate but stop influencing the guide once they fall outside that window. |

## Mechanics

1. On the first render (Step 6.8), the Tailor copies `reflection-template.md` to `history/<date>-reflection.md`.
2. The pilot answers the five questions after a learning session or at the end of the day.
3. On the next render, the Tailor reads the past seven days of `history/*-reflection.md`.
4. The Tailor uses Answers 3 and 5 at the two routing points.

## Key pattern

**“Short form → agent read-back”** = asynchronous feedback without a live conversation. Use this pattern in any recurring process, such as a Review or Day Close, when the agent needs to act on structured input from the user later.

## Invariants

- The pilot fills out the form, not the agent.
- Read-back happens in a separate cycle, not while the pilot fills out the form.
- The history/ archive grows without overwriting existing entries.

## Applicability

The Method is not specific to the personal guide. It also works for a Week Close Review, a month-end self-assessment, or any personal log that an agent needs to use.

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. “Failure Modes” describes what can go wrong; this section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Filling out the form feels like doing the Reflection itself | The pilot focuses on finishing the form rather than thinking through the answers. The Invariants say who fills out the form, not how well. An entry in `history/` can pass for evidence that Reflection took place. |
| Read-back feels like a conversation rather than a one-way read | Knowing that the agent reads the entry, the pilot writes as if speaking to someone who can reply. The Invariants put read-back in a separate cycle, and the agent reads without replying. The pilot shifts from reflecting to waiting for a reply that does not come. |

---

> 23 July 2026 — The Method card moved to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the Method. The pilot's steps are in PD.METHOD.012. The agent's read-back belongs in the personal guide description.

