---
created: 2026-02-19
id: PD.WP.010
last_updated: 2026-07-19
name: Fleeting Notes
related:
  produced_by:
  - PD.METHOD.003
  - PD.METHOD.004
status: active
summary: Fleeting Notes capture raw thoughts and ideas that resonate. You must sort
  the notes and then delete them.
---

# [PD.WP.010] Fleeting Notes

---

## Definition

**Fleeting Notes** (vanishing notes) are the raw capture layer of the creative pipeline. There are two types:

1. **Spontaneous** — notes you capture on your smartphone during the day when ideas arise unexpectedly.
2. **Educational** — notes you take during Systematic Slow Reading when an idea resonates.

The key property is that these notes are temporary: you must sort them into drafts and then delete them. Letting unsorted notes pile up is a failure mode (PD.FAIL.015). Fleeting Notes are not a knowledge base; they are a temporary buffer.

Fleeting Notes are NOT:
- Permanent notes (which you curate and organize)
- Drafts (which have structure and intent and come after sorting Fleeting Notes)
- A journal (which records events chronologically)
- A knowledge base (which stores organized, cross-linked information)

> **Relation to PD.WP.003:** PD.WP.003 (Educational Notes) covers only educational Fleeting Notes. This Work Product covers both spontaneous and educational notes and requires deletion after sorting.

---

## Purpose

| Function | Description |
|----------|-------------|
| **Capture** | Preserves spontaneous ideas and ideas that resonate during reading |
| **Externalization** | Moves thoughts from working memory to a persistent medium |
| **Pipeline entry** | Feeds the creative pipeline (Fleeting Notes → Draft → publication) |
| **Low friction** | Keeps format requirements minimal so you can capture ideas quickly without interrupting your flow |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.003 Systematic Slow Reading](../03-methods/PD.METHOD.003-systematic-slow-reading.md) | Educational Fleeting Notes when an idea resonates |
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Spontaneous Fleeting Notes during the day |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Sort notes into drafts during writing sessions |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Review and sort accumulated notes weekly |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Notes exist in the exocortex inbox** | Find notes in the designated capture location |
| **Content is raw** | Look for unpolished thoughts, not edited prose |
| **Regular sorting** | Check that sorting happens at least once a week |
| **Deletion after sorting** | Check that sorted notes no longer remain in the inbox |
| **Both types are present** | Find both spontaneous and educational notes |

**Existence check**: Can another person find the inbox, see raw notes, and verify that notes are deleted after sorting?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Capture speed** | Capture each thought within minutes | Check that a quick capture tool is available |
| **Sufficient context** | Include enough context to understand each note a week later | Review the note after a week |
| **Inbox stays manageable** | Keep no more than 1–2 weeks of unsorted notes in the inbox | Check the note count and dates |
| **Sorting regularity** | Sort notes at least once a week | Check the date of the last sorting session |
| **No permanent residence** | Keep no note in the inbox for more than 2 weeks | Check the age of the oldest note |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Smartphone note** | Capture an idea quickly in a notes app or in a message to yourself |
| **Margin annotation** | Highlight a passage and add a short note |
| **Voice memo** | Record a thought when writing is impractical |
| **Exocortex inbox entry** | Add a note to the designated inbox folder |

### Minimal Structure

```
[date] [type: spontaneous | educational]
[raw thought / resonance / idea]
[optional: source reference for educational type]
```

### Subtype: Hypothesis Note

A Fleeting Note may contain a prediction about the world that you can test ("if X, then Y," or "it must be true that Z"). Keep it raw at capture: use the minimal structure above and add no extra fields. Over-formatting makes capture harder. During Note-Review, draft the four fields: claim, confidence %, falsification criterion, and review date ([PD.FORM.083](../02-domain-entities/formalizations/PD.FORM.083-note-categories.md) §3). The pilot then confirms the draft. To distinguish a Hypothesis from a Task, ask: "What would prove this wrong?" If you can answer, route the note to hypotheses-log.md as a Hypothesis, not to WeekPlan/DayPlan as a Task.

---

## Anti-Patterns

| Anti-Pattern | Why It Is a Problem |
|--------------|---------------------|
| Accumulating without sorting | The inbox grows to hundreds of notes and becomes unusable (PD.FAIL.015) |
| Over-formatting at capture | Extra formatting makes the capture habit harder to maintain; keep notes raw |
| Treating Fleeting Notes as permanent | Notes stay raw instead of moving through the creative pipeline |
| Capturing only one type | The pipeline misses either spontaneous ideas or ideas from reading |
| Skipping deletion | Keeping sorted notes just in case clutters the inbox; delete them after sorting |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.003 Educational Notes](./PD.WP.003-educational-notes.md) | Subtype — covers only educational Fleeting Notes |
| [PD.WP.004 Draft](./PD.WP.004-draft.md) | Next stage — sorting Fleeting Notes produces drafts |
| [PD.WP.011 Draft List](./PD.WP.011-draft-list.md) | Collection of drafts produced by sorting Fleeting Notes |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Unsorted Notes Accumulation | PD.FAIL.015 |
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.003](../03-methods/PD.METHOD.003-systematic-slow-reading.md), [PD.METHOD.004](../03-methods/PD.METHOD.004-thinking-in-writing.md)
- Creative pipeline: [PD.FORM.005](../02-domain-entities/formalizations/PD.FORM.005-creative-pipeline.md) (stage 1)
- Pack Navigation Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

