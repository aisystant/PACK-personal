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
  the browser, and a note in your own words as the first working piece of IWE from
  day one'
type: work-product-seed
valid_from: 2026-05-15
---

# Draft: Casual (stage 1, PD.FORM.003)

> The priority at this stage is to **start with real, safe material**. On day one, the participant chooses a small personal project, opens `claude.ai` in the browser, and saves a note in their own words. They do not build the full system yet. They use the first working piece of IWE on an external project.

---

## Block → profile.md

### RCS profile

- **Mastery stage:** Casual (PD.FORM.003, stage 1).
- **RCS snapshot (FORM.089 §4):** cp.wld = `{RCS.cp.wld}`, cp.rhy = `{RCS.cp.rhy}`, cp.skl = `{RCS.cp.skl}`, cp.int = `{RCS.cp.int}`.
- **Bottleneck:** `{bottleneck}` — this is what keeps the participant from starting.
- **Initial Dissatisfaction:** `{dissatisfactions}`.
- **Personal project:** One small, reversible project based on `{dissatisfactions}`. It does not involve other people's personal data, secrets, money transfers, or medical or legal decisions.

### Target rhythm

- **Time invested:** About 2 hours per week (reference point for stage 1 in PD.FORM.003 §2).
- **Slots:** 1–2 Pomodoro sessions (25+5 minutes) per week, on any day. The first slot produces an observable result for the personal project.
- **Missed slots:** It is fine to miss any slot. What matters is resuming the rhythm with a new slot.

### Success metric for the next 2–3 weeks

The minimum evidence is at least 3 logged slots over 2 weeks, at least one observable result from the personal project, and at least one saved note in the participant's own words after a conversation in `claude.ai`. This shows that the participant has started. It does not establish the mastery stage on its own.

---

## Block → worldview.md

### Phase of the worldview arc

**Phase: “{phase}” — “I can change.”**

At stage 1, the key belief is “I cannot make time for this right now.” This is a mindset, not a fact. An argument does not change it. Completing one slot does: “I did it once, so I can do it again.”

**What we reinforce now:**
- “One completed slot is already an observable fact. It does not have to be perfect.”
- “Missing a slot is not failure. Giving up is.”
- “I started, so I can change” (a first piece of evidence, not a belief).

**What we leave alone for now:**
- The full pipeline, multiple methods, and complex IWE architecture. At stage 1, all you need is the “person ↔ browser-based AI ↔ note in your own words” setup, applied to a personal project.

---

## Block → methods.md

### One method for bottleneck `{bottleneck}`

At stage 1, use **one method** at one level of mastery.

**METHOD.001 — Time Investment and Tracking (CAT.003, level 1).**
Can-do: Start the tracker before a slot and log the slot in the history. Nothing more is required.

This method works regardless of the bottleneck. It provides a foundation for measuring all other methods.

### First working piece of IWE from day one

- **Environment:** `claude.ai` in the browser, with one named conversation for the chosen personal project.
- **Application:** Use the conversation to define one observable result for the next 25-minute slot. The project is where you apply IWE. It is not part of the person or IWE.
- **Your own record:** After the conversation, save a note in your own words. Record the input, the decision, and the action you took or scheduled.
- **Safety:** Keep other people's personal data, secrets, passwords, and access-restricted materials out of the conversation.

### Progression rule

Use one method at mastery level 1 (Knowledge/Ability). Add a second method only after at least 3 slots per week become routine for 2 or more weeks.

---

## Block → weekly/<year-week>.md (first week)

### Weekly hypothesis

“If I complete one 25-minute slot on a safe personal project this week, use `claude.ai` in the browser, and save a note in my own words, I will have my first evidence about my rhythm, my project, and how this IWE setup works.”

### Slots (draft)

- 1 slot, at any time on any day.
- Choose a place where you can open the tracker and `claude.ai` in the browser without disclosing access-restricted data.

### Expected homework

- Tracker entry: date + duration.
- One observable result from the chosen personal project.
- A note in your own words: “what went in / what I decided / what I did next.”

### What we do NOT do in the first week

- Do not plan a system of methods.
- Do not replace the personal project with content consumption or set a goal like “read a book” in place of a result.
- Do not assess yourself. Just record what happened.

---

## Block → daily/<date>.md (first day)

### Daily tactics

- **Time window:** 25 minutes, at any time of day.
- **Personal project:** Use `{dissatisfactions}` to choose one safe, reversible result you can realistically achieve or check in 25 minutes.
- **Browser environment:** Open `claude.ai`, start a named conversation for the project, and use it to clarify the observable result for the slot.
- **Action:** Start the tracker, take the project action, and save a note in your own words in `history/` without copying access-restricted data.
- **Day completion criterion:** Stop the tracker, record the observable project result, and make sure the note includes the input, the decision, and the planned action.

### End-of-day question for the browser chat

“What helped or got in the way of completing today's slot? Was it external (circumstances) or internal (my state)?” Save the answers in `history/` and use them to make adjustments.

---

## Criterion for moving to stage 2

The move to stage 2 requires both checks in the two-part RCS gate in PD.FORM.089. The Assessor returns `recommended_stage ≥ 2` based on behavioral data, and the Diagnostician's up-to-date core profile returns `core_cp_floor ≥ 2`. Three slots per week and starting the tracker without prompting are useful evidence of rhythm, but they do not establish the mastery stage on their own.

Until both checks pass, the current stage remains 1. If the data is incomplete or out of date, mark the result `indeterminate` rather than guessing from a single signal.

---

## Block → README.md (Onboarding)

> This block provides starter content for README.md in a new pilot's personal guide. It explains how to use IWE at stage 1.

### Guide structure

This Repository is your personal development Environment. It contains:

- **`daily/YYYY-MM-DD.md`** — today's guide: one action, one activity, and one Reflection question.
- **`weekly/W{N}.md`** — the weekly guide: rhythm, hypothesis, and slots.
- **`history/`** — Reflection archive (`history/YYYY-MM/YYYY-MM-DD-reflection.txt`, with one folder per year and month).
- **`profile.md`** — current RCS profile (mastery stage, bottleneck, and Dissatisfaction).
- **`worldview.md`** — narrative arc: where you are now and where you are heading.
- **`methods.md`** — active Methods for the current bottleneck.

### How to use the guide

**Every day** — open `daily/<today>.md`, read it, complete the slot, and add a line to `history/`.
**Every week** (Monday morning) — the guide rebuilds automatically.

### Reflection

Save each Reflection as a text file at `history/YYYY-MM/YYYY-MM-DD-reflection.txt` (in the folder for that year and month). One paragraph is enough:
- What you completed today and what you did not
- What got in the way and what helped

The Tailor reads the reflections when it next renders the guide and adapts the content accordingly.

### Rebuilding the guide

The `/personal-guide-render` command (in Claude Code) rebuilds all 6 guide files using the current RCS profile.

---

## What the domain insert replaces

The domain insert (`domain-knowledge-worker.md` or `domain-generic.md`) adds:
- Language for describing the first slot in terms of actual work.
- Examples of where to fit 25 minutes into a typical workday.

