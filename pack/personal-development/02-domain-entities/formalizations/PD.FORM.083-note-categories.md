---
created: 2026-04-01
epistemic_stage: formed
id: PD.FORM.083
related:
  component_of:
  - PD.METHOD.008
  - PD.WP.010
  used_by:
  - PD.METHOD.008
status: active
summary: Formalizes eight note categories and routes them from Fleeting Notes to their
  destination documents
type: domain-entity
---

# Formalization: Note Categories

## 1. Definition

A **note category** describes the type of thought recorded in Fleeting Notes and determines where the note goes. Note-Review categorizes notes after capture. Capture itself should be frictionless.

Key principle: **one note → one category → one route**. If a note contains more than one type of thought, split it into separate notes.

## 2. Eight categories

| # | Category | What it captures | Destination |
|---|----------|------------------|-------------|
| 1 | **DEP (Dissatisfaction–Emotion–Problem)** | Discomfort or a desire to change something in life or in a system. An emotional signal | Dissatisfactions.md |
| 2 | **Task** | A specific action: “do X” or “study Y” | WeekPlan / DayPlan |
| 3 | **Hypothesis** | A prediction about the world that can be checked: “if X, then Y” or “Z should be true.” Unlike a task, it answers “what could disprove this?” | hypotheses-log.md (Note-Review drafts the four fields; the pilot confirms them at the check) |
| 4 | **Domain Knowledge** | A pattern, rule, or distinction that is already understood and applies beyond a specific implementation | captures.md → Pack |
| 5 | **Implementation Knowledge** | How a specific system works or why it uses a particular architecture | DS docs/ (or a task to document it) |
| 6 | **Draft** | The seed of a post or article, with its core concepts. The note links to an existing draft in drafts/ | drafts/ (after checking drafts/index.md) |
| 7 | **Personal Data** | A contact, account, token, or other personal information | personal/ |
| 8 | **Noise** | A duplicate, test, accidental or irrelevant note, or something already implemented in a work product | Archive (delete) |

## 3. Hypothesis: Four required fields

The **Hypothesis** category was restored on 19 July 2026. It had previously been merged into Task without a documented reason. The restored category requires a structured record that supports a verifiable verdict, not an action such as “think about X.”

| Field | Purpose | Example |
|-------|---------|---------|
| **Claim** | A testable prediction about the world | “A personal guide delivered by 1 August will increase the number of IWE subscriptions by 1 September.” |
| **Confidence** | Subjective probability at the time of recording, as a percentage | 50% |
| **Falsification criterion** | The specific result that would disprove the hypothesis. Include a baseline for quantitative claims | “The hypothesis is refuted if the subscription count on 1 September is less than 1.5 times the 1 August baseline, provided at least 80% of new subscribers actually received the guide.” |
| **Check date** | A specific date, not “someday” | 1 September 2026 |

Hypothesis versus Task: Can you answer “what could disprove this?” If yes, it is a hypothesis. If no, it is a task (an ordinary action) or a draft thought.

**Do not fill in the fields at capture.** As with domain knowledge, the pilot does not structure the note at capture. That would add friction (see PD.WP.010 §Anti-Patterns). Note-Review proposes a draft of the four fields. The pilot confirms or edits them at the check.

**Do not edit the original retroactively.** Record the verdict in a new entry that links to the original. This preserves the learning history.

### 3.1. The scope of a hypothesis does not change its category

A hypothesis can make a prediction about the body and daily life, a project, a company, society, or humanity. The route stays the same as long as the note contains a testable claim and specifies what could disprove it.

| Scope | Example wording |
|-------|-----------------|
| Body | “If I change evening routine X, indicator Y will change by date Z.” |
| Project | “If we release work product X, a consumer will take observable action Y.” |
| Company | “If we change how we assign role X, observable constraint Y will become less restrictive.” |
| Society | “If practice X spreads, intermediate indicator Y will change by date Z.” |

A broad scope does not excuse an unfalsifiable claim. If the final effect is far off, record the earliest observable sign and a date to check it.

## 4. Removed categories and where they go

| Removed category | Now goes to |
|------------------|-------------|
| Bot Comment | → Task (type 2) |
| Idea 🔄 | → Task or Noise |

> Task also absorbed Hypothesis until 19 July 2026. Hypothesis was restored as category 3 above and is no longer part of Task.

## 5. Routing rules

- **DEP** does not automatically become a task. Record the emotion first. Then decide whether to create a work product or leave the note in Dissatisfactions.md.
- **Hypothesis**: Do not enter a hypothesis directly in the log based on someone else's account. Note-Review drafts the four fields, and the pilot confirms the final wording of the falsification criterion.
- **Draft**: Note-Review reads `drafts/index.md` (one line = title + a five-word summary) and suggests a matching draft. Create a new draft only if none matches.
- **Domain Knowledge** goes to captures.md first, then follows Capture-to-Pack under the IWE rule.
- **Noise**: Delete it. Keeping it “just in case” is an anti-pattern.

## 6. How Note-Review uses the categories

Note-Review is the agent that classifies notes and builds a table of suggested routes in the “Note Review” section of DayPlan. The agent proposes; the person decides.

```
fleeting-notes.md
  ↓ Note-Review classifies notes into 8 categories
  ↓
DayPlan §Note Review — table of suggested routes
  ↓ User: ✅ / changes the route / leaves the note as is
  ↓
Destination documents (Hypothesis → hypotheses-log.md)
```

## 7. Related documents

- [PD.WP.010 Vanishing Notes](../../04-work-products/PD.WP.010-fleeting-notes.md)
- [PD.METHOD.008 Strategizing](../../03-methods/PD.METHOD.008-strategizing.md) — stage 1 (DEP monitoring)
- [PD.FORM.070 Three Fates of Note](PD.FORM.070-three-fates-of-note.md) — related formalization

