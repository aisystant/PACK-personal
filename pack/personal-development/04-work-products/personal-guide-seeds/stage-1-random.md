---
created: 2026-05-15
id: PD.WP.019.stage-1
related:
  uses:
  - PD.FORM.003
  - PD.FORM.087
  - PD.FORM.089
  - PD.CAT.003
stage: 1 (Casual)
status: draft
summary: 'Guide draft for the Casual stage: a safe personal project, claude.ai in
  the browser, and the participant''s own note as the first working piece of IWE from
  day one'
type: work-product-seed
valid_from: 2026-05-15
---

# Draft: Casual (stage 1, PD.FORM.003)

> At this stage, the priority is to **start with real material that is safe to use**. On day one, the participant chooses a small personal project, opens `claude.ai` in the browser, and saves a note in their own words. They do not build the full system yet. Instead, they put the first working piece of IWE to use on an external project.

---

## Block → profile.md

### RCS profile

- **Stage:** Casual (PD.FORM.003, stage 1).
- **RCS snapshot (FORM.089 §4):** cp.wld = `{RCS.cp.wld}`, cp.rhy = `{RCS.cp.rhy}`, cp.skl = `{RCS.cp.skl}`, cp.int = `{RCS.cp.int}`.
- **Bottleneck:** `{bottleneck}` — this is what keeps the participant from getting started.
- **Initial dissatisfaction:** `{dissatisfactions}`.
- **Personal project:** one small, reversible project based on `{dissatisfactions}`. It does not involve other people's personal data, secrets, money transfers, or medical or legal decisions.

### Target rhythm

- **Time investment:** about 2 hours per week (the stage 1 reference point in PD.FORM.003 §2).
- **Slots:** 1–2 pomodoros (25+5 minutes) per week, on any day. The first slot produces an observable result for the personal project.
- **Missed slots:** Any slot can be missed. What matters is resuming the rhythm with a new slot.

### Success metric over 2–3 weeks

The minimum evidence is a record of at least 3 slots over 2 weeks, at least one observable result from the personal project, and at least one note that the participant writes and saves after a conversation in `claude.ai`. This evidence shows that the participant has started. It does not establish the stage on its own.

---

## Block → worldview.md

### Phase of the worldview arc

**Phase: "{phase}" — "I can change."**

At stage 1, the key belief is "I have too much else going on right now." This is a mindset, not a fact. An argument does not change it. Finishing one slot gives the participant concrete evidence: "I did it once, so I can do it again."

**What to reinforce now:**
- "One completed slot is already an observable fact. It does not need to be perfect."
- "Missing a slot is not failure. Failure is deciding it is all over."
- "I started, so I can change" (a first fact, not a belief).

**What NOT to tackle yet:**
- The full pipeline, multiple methods, or a complex IWE architecture. At stage 1, the setup "person ↔ AI in the browser ↔ a note in the person's own words" is enough when applied to a personal project.

---

## Block → methods.md

### One method for the bottleneck `{bottleneck}`

At stage 1, use **one method** at one mastery degree.

**METHOD.001 — Time Investment and Accounting (CAT.003, degree 1).**
Can-do: Start the tracker before one slot and record the slot in the history. Nothing more is required.

This method applies regardless of the bottleneck. It provides the basis for measuring all other methods.

### The first working piece of IWE from day one

- **Environment:** `claude.ai` in the browser, with one named conversation for the chosen personal project.
- **Use:** The conversation helps define one observable result for the next 25-minute slot. The project is what the participant uses IWE for. It is not part of the participant or IWE.
- **Personal record:** After the conversation, the participant saves a note in their own words: what the input was, what they decided, and what action they took or planned.
- **Safety:** Keep other people's personal data, secrets, passwords, and access-restricted material out of the conversation.

### Rule for adding a method

Use one method at mastery degree 1 (knowledge/ability). Add a second method only after at least 3 slots per week become routine for at least 2 weeks.

---

## Block → weekly/<year-week>.md (first week)

### Weekly hypothesis

"If I complete one 25-minute slot this week on a safe personal project, use `claude.ai` in the browser, and save a note in my own words, I will have initial evidence about my rhythm, my project, and how this IWE setup works."

### Slots (draft)

- One slot, at any time on any day.
- Choose a place where you can open the tracker and use `claude.ai` in the browser without disclosing restricted data.

### Expected homework

- A tracker entry with the date and duration.
- One observable result from the chosen personal project.
- A note in your own words: "what the input was / what I decided / what I did next."

### What NOT to do in the first week

- Do not plan a system of methods.
- Do not replace your personal project with content consumption. Do not set "read a book" as a goal in place of a project result.
- Do not assess yourself. Just record what happened.

---

## Block → daily/<date>.md (first day)

### Tactics for the day

- **Window:** 25 minutes, at any time of day.
- **Personal project:** Use `{dissatisfactions}` to choose one safe, reversible result that you can realistically achieve or verify in 25 minutes.
- **Browser environment:** Open `claude.ai`, create a named conversation for the project, and use it to clarify the observable result for the slot.
- **Action:** Start the tracker, carry out the project action, and save a note in your own words in `history/`. Do not copy restricted data.
- **Criterion for closing the day:** You stop the tracker and record the observable project result. Your note includes the input, the decision, and the planned action.

### Question for the browser chat at the end of the day

"What got in the way of completing today's slot, and what helped? Was it something external (circumstances) or internal (my state)?" Save your answers in `history/` and use them to adjust your approach.

---

## Criterion for moving to stage 2

Moving to stage 2 requires both checks in the RCS gate in PD.FORM.089: the Attestor reports `recommended_stage ≥ 2` based on behavioral data, and a current core profile from the Diagnostician shows `core_cp_floor ≥ 2`. Three slots a week and starting the tracker independently provide useful evidence of rhythm, but they do not establish the stage on their own.

The participant stays at stage 1 until both checks pass. If the data is incomplete or out of date, mark the result `indeterminate` rather than inferring it from a single indicator.

---

## Block → README.md (onboarding)

> This block provides starter content for the README.md of a new practitioner's personal guide. It explains how to use IWE at stage 1.

### Guide structure

This repository is your personal development environment. It contains:

- **`daily/YYYY-MM-DD.md`** — today's guide: one action, one practice session, and one reflection question.
- **`weekly/W{N}.md`** — the weekly guide: rhythm, hypothesis, and slots.
- **`history/`** — the reflection archive (files at `history/YYYY-MM/YYYY-MM-DD-reflection.txt`, organized by year and month).
- **`profile.md`** — the current RCS profile: stage, bottleneck, and dissatisfaction.
- **`worldview.md`** — the narrative arc: where you are now and where you are going.
- **`methods.md`** — the active methods for the current bottleneck.

### Guide usage cycle

**Every day** — open `daily/<today>.md`, read it, complete the slot, and add a line to `history/`.
**Every week** (Monday morning) — the guide rebuilds automatically.

### Reflection

Save each reflection as a text file at `history/YYYY-MM/YYYY-MM-DD-reflection.txt`, in the folder for that year and month. One paragraph is enough:
- What you completed and what you did not complete today
- What got in the way and what helped

The Tailor reads the reflections when it next renders the guide and adjusts the content accordingly.

### Rebuilding the guide

The `/personal-guide-render` command in Claude Code rebuilds all 6 guide files using the current RCS profile.

---

## What the domain insert replaces

The domain insert (`domain-knowledge-worker.md` or `domain-generic.md`) adds:
- Wording that describes the first slot in terms of real work.
- Examples of where to fit 25 minutes into a typical workday.

