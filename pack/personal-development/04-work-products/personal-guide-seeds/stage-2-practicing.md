---
created: 2026-04-22
id: PD.WP.019.stage-2
related:
  uses:
  - PD.FORM.003
  - PD.FORM.087
  - PD.FORM.089
  - PD.CAT.003
stage: 2 (Practitioner)
status: draft
summary: 'Guide draft for the Practitioner stage: getting organized, using the first
  two methods, and building an intermittent routine'
type: work-product-seed
valid_from: 2026-04-22
---

# Draft: Practitioner (stage 2, PD.FORM.003)

> The main object of attention at this stage is **the learner and their capacity**. The goal is consistency, not depth: establish a rhythm, even if it is intermittent, put two basic methods into practice, and schedule the first slots.

---

## Block → profile.md

### RCS profile

- **Stage:** Practitioner (PD.FORM.003, stage 2).
- **RCS snapshot (FORM.089 §4):** cp.wld = `{RCS.cp.wld}`, cp.rhy = `{RCS.cp.rhy}`, cp.skl = `{RCS.cp.skl}`, cp.int = `{RCS.cp.int}`.
- **Bottleneck:** `{bottleneck}` — this keeps the learner at the current stage.
- **Initial Dissatisfaction:** `{dissatisfactions}`.

### Target rhythm

- **Invested time:** ~4 h/week (stage 2 anchor in PD.FORM.089 §12.3a).
- **Calendar slots:** 5–7 Pomodoros (25+5 min) per week, spread over at least 3 days.
- **Acceptable gaps:** 1–2 consecutive days without a slot are normal. A week without slots is a signal to talk to the Navigator.

### Success metric over 2–3 weeks

Choose one characteristic from the Persona Snapshot (PD.D.140) to improve at this stage. The typical choice is **Composure** (PD.CHR.007): raise the `baseline` one level from its current position on the rubric in PD.FORM.089 §4. The measure is how consistently the learner completes slots, not how fast they work or how much they do.

---

## Block → worldview.md

### Worldview arc phase

**Phase: “{phase}” — “I can change” → “I am a system”.**

At stage 2, the learner is just starting to move from “I get pulled in every direction” to “I can pull myself together”. The main meme at this phase is *“I am too busy with work to focus on development right now”*. An argument does not get the learner past it. Evidence does: 2–3 Pomodoros logged in a week let the learner see, “I did it”.

**What to reinforce now:**
- “Setting up a slot is one concrete action, not a matter of ‘finding time’”.
- “Missing a day is not a setback. Going a week without slots is”.
- “I can manage my rhythm in small ways”. Composure is something the learner can manage, not an innate trait.

**What NOT to address yet:**
- The learner's surroundings, memes in the Environment, and Systems Thinking come at stages 3–4. Tackling them now takes capacity away from establishing a rhythm.

---

## Block → methods.md

### Methods for bottleneck `{bottleneck}`

At stage 2, **two methods** at a time are enough. More strains the learner's capacity; fewer do not produce progress. The bottleneck determines which methods to use.

**If the bottleneck is cp.rhy (rhythm and capacity):**
1. **METHOD.001 — Time Investment and Tracking** (CAT.003, level 1→2). Can-do: run the tracker, invest ≥5 h during the week, and use 25+5 Pomodoros. The key is to start the tracker before work, even if you stop using it later. A record of where you stopped is more useful than a blank week.
2. **METHOD.006 — Leisure Planning** (CAT.003, level 1). Can-do: keep a fixed sleep schedule and take screen-free breaks between Pomodoros. This is not a separate project. It is a condition for METHOD.001 to work.

**If the bottleneck is cp.skl (self-development methods):**
1. **METHOD.001** — Time Investment and Tracking, as above. Without it, the learner cannot measure the other methods.
2. **METHOD.003 — Systematic Slow Reading** (CAT.003, level 1). Can-do: take ≥5 learning notes during the week and read at a workstation with two screens.

**If the bottleneck is cp.wld or cp.int (worldview and Systems Thinking):**
1. **METHOD.008 — Strategizing** (CAT.003, level 1). Can-do: capture Fleeting notes, list Dissatisfactions, and identify the 6 stages.
2. **METHOD.001** — Time Investment and Tracking. This is always the foundation, at the stage 0 layer.

### Progression rule

At this stage, aim for **no higher than mastery level 2 (Proficiency)** in each method. Trying to reach level 3 in writing quickly typically disrupts the rhythm: one method takes up the learner's capacity, and the others suffer.

---

## Block → weekly/<year-week>.md (first week)

### Weekly hypothesis

“If I schedule five 25-minute slots with the tracker (METHOD.001) this week and complete three of them, my Composure (PD.CHR.007) stops depending on my mood. The test: can I explain the difference between tracking and planning by the end of the week (METHOD.001 level 1 can-do)?”

### Slots (draft)

- 3 weekday slots before 11:00, when the learner is fresh.
- 2 weekend slots. On one of those days, use a “start-up ritual”: the same place and the same duration.

### Expected homework

- Tracker log (screenshot or export).
- 1 end-of-week reflection draft: what got in the way of completing the slots, and what helped?

### What NOT to do in the first week

- Do not add a third method.
- Do not set goals such as “read a book”.
- Do not try to increase the number of slots to 10. That is a stage 4 goal, not a stage 2 goal.

---

## Block → daily/<date>.md (first day)

### Daily tactics

- **Window:** 25+5 min at one specific time from the weekly slots.
- **Action:** Start the tracker (METHOD.001) and choose one of the two methods to work on, using the bottleneck as a guide.
- **Day completion criterion:** The slot is logged in the tracker. The criterion is “I did it”, not “I did it well”.

### End-of-day question for the Claude Code chat

“Whether I completed the slot or not, which factor best explains what happened today: capacity, Priority, or rhythm?” Do not turn the answer into a conclusion right away. Claude Code uses the answers that accumulate in `history/` to adjust the next day's plan.

---

## Criterion for moving to stage 3

**Dual RCS gate (PD.FORM.089 §§5.1, 12.3):**
- The Assessor's behavioral signal confirms stage 3 over the required 8-week window.
- The latest calculation meets `core_cp_floor = min(cp.rhy, cp.wld, cp.skl, cp.int) ≥ 3`.

If either criterion is unmet, the current Assessment does not confirm the Systematic stage. Self-assessment and completing the material do not, on their own, qualify the learner for the stage.

---

## What the domain insert replaces

The domain insert (`domain-knowledge-worker.md` or `domain-generic.md`) adds:
- Types of work the learner can use for a METHOD.001 slot, so tracking becomes part of their actual work rather than a separate learning activity.
- Examples of drafts and notes in the language of the Domain.
- Language for explaining why this work matters to the Learner Role.

