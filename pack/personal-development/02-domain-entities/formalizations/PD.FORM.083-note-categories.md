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
summary: Formalization of eight note categories and their routes from fleeting notes
  to destination documents
type: domain-entity
---

# Formalization: Note Categories

## 1. Definition

A **note category** identifies the type of thought captured in a fleeting note and determines how to route it. Note-Review categorizes notes during review, not at capture. Capture should be frictionless.

Key principle: **one note → one category → one route**. If a note contains more than one type of thought, split it into separate notes.

## 2. Eight categories

| # | Category | What it captures | Destination |
|---|-----------|------|--------------------|
| 1 | **DEP (Dissatisfaction–Emotion–Problem)** | Discomfort or a desire to change something in your life or in a system. An emotional signal | Dissatisfactions.md |
| 2 | **Task** | A specific action: “do X” or “learn Y” | WeekPlan / DayPlan |
| 3 | **Hypothesis** | A prediction about the world that can be tested: “if X, then Y” or “Z should be true.” Unlike a Task, a Hypothesis has an answer to “What could refute it?” | hypotheses-log.md (Note-Review drafts four fields; the pilot confirms them at the check-in) |
| 4 | **Domain Knowledge** | A pattern, rule, or distinction you already understand and can apply beyond a specific implementation | captures.md → Pack |
| 5 | **Implementation Knowledge** | How a specific system works or what architectural choice it makes | DS docs/ (or a Task to document it) |
| 6 | **Draft** | The seed of a post or article that develops one or more concepts. Link it to an existing draft in drafts/ when possible | drafts/ (after checking drafts/index.md) |
| 7 | **Personal Data** | A contact, account, token, or other personal information | personal/ |
| 8 | **Noise** | A duplicate, a test, an accidental entry, something already implemented, or something irrelevant | Archive (delete) |

## 3. Hypothesis — four required fields

The **Hypothesis** category was reinstated on 19 July 2026. Before then, it was part of the Task category, with no documented reason for the merger. The reinstated category requires a structured entry that can be tested, not an action like “think about X.”

| Field | Purpose | Example |
|------|------|--------|
| **Claim** | A testable prediction about the world | “Delivering the personal guide by 1 August will increase the number of IWE subscriptions by 1 September” |
| **Confidence** | Subjective probability at the time of recording, as a percentage | 50% |
| **Falsification Criterion** | What specifically counts as refuting the hypothesis. Include a baseline if the claim is quantitative | “Refuted if the number of subscriptions by 1 September is less than 1.5 times the 1 August baseline, provided at least 80% of new subscribers actually receive the guide” |
| **Check-in Date** | A specific date, not “someday” | 1 September 2026 |

Hypothesis vs Task test: Can you answer “What could refute it?” If yes, it is a Hypothesis. If not, it is a Task (an ordinary action) or a Draft.

**Do not fill in the fields at capture.** As with Domain Knowledge, the pilot does not add structure while capturing a fleeting note. That would get in the way of low-friction capture (see PD.WP.010 §Anti-Patterns). Instead, Note-Review proposes a draft of the four fields, and the pilot confirms or edits them at the check-in.

**Do not edit the original entry retroactively.** Record the check-in verdict in a new entry that links to the original. This preserves the learning history.

### 3.1. The scale of a hypothesis does not change its category

A hypothesis can make a prediction about the body and daily life, a project, a company, society, or humanity. The route stays the same as long as the entry contains a testable claim and identifies an observation that could refute it.

| Scale | Example |
|---------|--------------|
| Body | “If I change my evening routine in way X, measure Y will change by date Z” |
| Project | “If we release Work Product X, the consumer will take observable action Y” |
| Company | “If we change how we assign Role X, observable Constraint Y will ease” |
| Society | “If Practice X becomes more widespread, intermediate indicator Y will change by date Z” |

A broad scope does not justify a claim that cannot be refuted. If the ultimate effect is far off, record the earliest observable sign and the date to check it.

## 4. Merged categories

| Removed category | Route now |
|-----------------|-----------|
| Bot Comment | → Task (type 2) |
| Idea 🔄 | → Task or Noise |

> Until 19 July 2026, the Task category covered hypotheses. Hypothesis is now category 3 in its own right.

## 5. Routing rules

- **DEP (Dissatisfaction–Emotion–Problem)** does not automatically become a Task. Record the Emotion first. The person then decides whether to create a Work Product or leave the entry in Dissatisfactions.md.
- **Hypothesis**: Do not log a hypothesis directly based on someone else's wording. Note-Review drafts the four fields, and the pilot confirms the final wording of the Falsification Criterion.
- **Draft**: Note-Review reads `drafts/index.md` (one line per draft: title plus five words describing it) and suggests a matching draft. Create a new draft only if none matches.
- **Domain Knowledge** goes to captures.md first, then through Capture-to-Pack under the IWE rule.
- **Noise**: Delete it. Keeping it “just in case” is an anti-pattern.

## 6. How Note-Review uses the categories

Note-Review is the agent that classifies notes into these categories and builds a table of suggested routes in the Note Review section of DayPlan. The agent suggests routes; the person decides.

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

- [PD.WP.010 Fleeting Notes](../../04-work-products/PD.WP.010-fleeting-notes.md)
- [PD.METHOD.008 Strategizing](../../03-methods/PD.METHOD.008-strategizing.md) — stage 1 (monitoring DEP)
- [PD.FORM.070 Three Fates of Note](PD.FORM.070-three-fates-of-note.md) — related formalization

