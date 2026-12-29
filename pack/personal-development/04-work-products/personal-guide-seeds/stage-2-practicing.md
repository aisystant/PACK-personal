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
  two methods, and following a routine intermittently'
type: work-product-seed
valid_from: 2026-04-22
---

# Draft: Practitioner (stage 2, PD.FORM.003)

> The main focus at this stage is **the learner and their available resources**. The goal is consistency, not depth: establish a rhythm, even if it is intermittent, use two basic methods, and schedule the first slots.

---

## Block → profile.md

### RCS profile

- **Stage:** Practitioner (PD.FORM.003, stage 2).
- **RCS snapshot (FORM.089 §4):** cp.wld = `{RCS.cp.wld}`, cp.rhy = `{RCS.cp.rhy}`, cp.skl = `{RCS.cp.skl}`, cp.int = `{RCS.cp.int}`.
- **Bottleneck:** `{bottleneck}` — this is what keeps the learner at the current stage.
- **Initial dissatisfaction:** `{dissatisfactions}`.

### Target rhythm

- **Time invested:** About 4 hours per week (the stage 2 anchor in PD.FORM.089 §12.3a).
- **Calendar slots:** 5–7 pomodoros (25+5 minutes) per week, spread across at least 3 days.
- **Acceptable gaps:** It is normal to go 1–2 days in a row without a slot. A week without slots is a signal to talk to the navigator.

### Success metric for the next 2–3 weeks

Improve one characteristic from the Persona snapshot (PD.D.140). This is typically **composure** (PD.CHR.007): `baseline` moves up one position from its current value on the rubric in PD.FORM.089 §4. What matters is keeping the slots consistently, not how fast you work or how much you get done.

---

## Block → worldview.md

### Phase of the worldview arc

**Phase: "{phase}" — "I can change" → "I am a system".**

At stage 2, the learner is just beginning to move from "I get swept along" to "I can marshal my resources". The main meme in this phase is *"I have too much work to focus on development right now"*. An argument does not dislodge it. Evidence does: logging 2–3 pomodoros in a week lets the learner see, "I did it".

**What to reinforce now:**
- "Setting up a slot is one concrete action. It is not about finding time."
- "Missing a day is not a setback. Going a week without slots is."
- "I can manage my rhythm in small ways." Composure is something you can manage, not an inborn trait.

**What NOT to tackle yet:**
- Your environment, the memes it carries, and systems thinking come at stages 3–4. Taking them on now diverts resources from establishing a rhythm.

---

## Block → methods.md

### Methods for bottleneck `{bottleneck}`

At stage 2, **two methods** at a time are enough. More than two stretch your resources; fewer than two do not move you forward. The bottleneck determines which methods to use.

**If the bottleneck is cp.rhy (rhythm and resources):**
1. **METHOD.001 — Time Investment and Time Accounting** (CAT.003, degree 1→2). Can-do: use the tracker, invest ≥5 hours per week, and work in 25+5-minute pomodoros. Start the tracker before you work, even if you stop early. A record of a slot you did not finish is more useful than an empty week.
2. **METHOD.006 — Leisure Organization (echeloned leisure)** (CAT.003, degree 1). Can-do: keep a fixed sleep schedule and take screen-free breaks between pomodoros. This is not a separate project. It is what makes METHOD.001 work.

**If the bottleneck is cp.skl (Self-Development Methods):**
1. **METHOD.001** — Time Accounting (as above; without it, you cannot measure the other methods).
2. **METHOD.003 — Systematic Slow Reading** (CAT.003, degree 1). Can-do: make ≥5 educational notes per week and read at a workstation with two screens.

**If the bottleneck is cp.wld or cp.int (worldview and systems thinking):**
1. **METHOD.008 — Strategizing** (CAT.003, degree 1). Can-do: capture fleeting notes, keep a Dissatisfaction List, and know the six stages.
2. **METHOD.001** — Time Accounting (always the foundation, starting at stage 0).

### Progression rule

At this stage, go **no higher than mastery degree 2 (Ability)** in any method. Trying to jump to degree 3 in writing usually breaks the rhythm. One method absorbs your resources, and the others suffer.

---

## Block → weekly/<year-week>.md (first week)

### Hypothesis for the week

"If I schedule five 25-minute slots with the tracker this week (METHOD.001) and complete three of them, my composure (PD.CHR.007) will stop depending on my mood. The test: by the end of the week, can I explain the difference between time accounting and planning (the degree 1 can-do for METHOD.001)?"

### Slots (draft)

- 3 weekday slots before 11 a.m., while you are fresh.
- 2 weekend slots. On one of those days, use a start ritual: the same place and the same duration each time.

### Expected homework

- Tracker log (screenshot or export).
- 1 short reflection draft at the end of the week: what got in the way of completing the slots, and what helped?

### What NOT to do in the first week

- Do not add a third method.
- Do not set goals like "read a book".
- Do not try to increase the number of slots to 10. That is a goal for stage 4, not stage 2.

---

## Block → daily/<date>.md (first day)

### Tactics for the day

- **Time window:** 25+5 minutes at a specific time from the weekly slots.
- **Action:** Choose one of the two methods. Start the tracker (METHOD.001) and use the method that addresses the bottleneck.
- **Day completion criterion:** Log the slot in the tracker. The criterion is "I did it", not "I did it well".

### Question for an end-of-day chat with Claude Code

"I completed the slot / I did not complete the slot. What best explains today's outcome: resources, priority, or rhythm?" You do not need to turn the answer into a conclusion right away. Answers accumulate in `history/`, and Claude Code uses them to adjust the next day.

---

## Criterion for moving to stage 3

**Two-part RCS gate (PD.FORM.089 §§5.1, 12.3):**
- The Attestor's behavioral signal confirms stage 3 over the required 8-week window.
- The latest snapshot shows `core_cp_floor = min(cp.rhy, cp.wld, cp.skl, cp.int) ≥ 3`.

The current assessment does not confirm the Systematic stage until both criteria are met. Neither self-assessment nor completing the material confers the stage on its own.

---

## What the domain insert replaces

The domain insert (`domain-knowledge-worker.md` or `domain-generic.md`) adds:
- Types of work the learner can build a METHOD.001 slot into, so using the tracker does not become separate from their everyday work.
- Examples of drafts and notes using the domain's terminology.
- Language for explaining why this particular work matters to the learner role.

