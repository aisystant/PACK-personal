---
created: 2026-02-19
id: PD.WP.012
last_updated: 2026-02-19
name: Communication Errors List
related:
  produced_by:
  - PD.METHOD.005
status: active
summary: A list of communication errors detected during Thinking by Speaking, including
  misuse of concepts, incorrect connections between terms, and inconsistencies in
  reasoning
---

# [PD.WP.012] Communication Errors List

---

## Definition

The **Communication Errors List** tracks errors detected during Thinking by Speaking: misuse of concepts, incorrect connections between terms, and inconsistencies in reasoning. This internal Work Product guides further learning. It relates to "ontological noise" (ontological jitter): the gap between what an agent intends to say and what their words convey.

A Communication Errors List is NOT:
- A grammar correction log (which tracks syntax, not conceptual errors)
- A record of lost debates (which tracks persuasion outcomes, not reasoning quality)
- A self-criticism journal (which records emotional reactions, not specific misuses of concepts)
- A terminology glossary (which defines terms rather than tracking their misuse)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Error awareness** | Makes misuse of concepts explicit |
| **Learning feedback** | Identifies which concepts need deeper study |
| **Pattern detection** | Reveals recurring errors, such as repeatedly confusing X and Y |
| **Quality improvement** | Focuses study on gaps in conceptual understanding |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.005 Thinking by Speaking](../03-methods/PD.METHOD.005-thinking-by-speaking.md) | Speaking ideas aloud helps reveal errors |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.002 Learner Method](../03-methods/PD.METHOD.002-learner-method.md) | Uses the errors to decide what to study next |
| [PD.METHOD.003 Systematic Slow Reading](../03-methods/PD.METHOD.003-systematic-slow-reading.md) | Focuses reading on concepts that cause confusion |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Uses the list to check the clarity of their own thinking |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written Artifact** | A reader can open and inspect the list in the exocortex |
| **Specific concept errors** | Entries describe specific misuses of concepts rather than vague statements such as "I was unclear" |
| **Error tracking** | Each error has a date, and the list tracks errors over time |
| **Resolution status** | Each entry shows whether the error persists or is resolved |

**Existence check**: Can another person read the list and identify which concepts the agent misuses and how?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Specificity** | Each entry names the exact concept and describes the specific misuse | A reader can reproduce the error from the description |
| **Correct usage** | Each entry shows how to use the concept correctly or how it relates to other concepts | The entry includes a correction |
| **Source identified** | Each entry identifies the speaking session where the error surfaced | The entry includes the session date and context |
| **Resolution tracking** | The list marks an error as resolved only when it includes evidence of correction | The entry shows the current status and, for resolved errors, the evidence |
| **Pattern grouping** | The list groups similar errors to reveal recurring gaps | The list uses categories to group related errors |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Table** | Columns: date, concept, error description, correct usage, status |
| **Exocortex note** | A structured note that groups entries by concept area |
| **Annotated transcript** | A transcript of a speaking session that marks specific errors |

### Minimal Structure

```
| # | Date | Concept | Error | Correct Usage | Status |
|---|------|---------|-------|---------------|--------|
| 1 | [date] | [concept name] | [what I said/implied wrong] | [what it should be] | open/resolved |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Vague entries | "I was confused about systems" does not identify what to correct |
| Only recording, never resolving | The list grows, but the errors persist |
| Emotional framing | "I am bad at this" judges the person instead of naming the error: "I confused A with B" |
| No pattern analysis | The list tracks individual errors but misses recurring patterns |
| Ignoring the list | Without review, the list does not guide learning |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.008 Self-Development Mastery Progress](./PD.WP.008-mastery-progress.md) | Communication errors inform Mastery Assessment for relevant practices |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.005 Thinking by Speaking](../03-methods/PD.METHOD.005-thinking-by-speaking.md)
- Distinction: PD.D.029 (Form vs Content in Communication)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

