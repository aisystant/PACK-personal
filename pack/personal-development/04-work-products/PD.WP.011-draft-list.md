---
created: 2026-02-19
id: PD.WP.011
last_updated: 2026-02-19
name: Draft List
related:
  produced_by:
  - PD.METHOD.004
  - PD.METHOD.008
status: active
summary: A navigable collection of all drafts, with a priority subset for the current
  period
---

# [PD.WP.011] Draft List

---

## Definition

The **Draft List** is a collection of all drafts, organized by context, project, or concept. It sits between Fleeting Notes and publications in the creative pipeline. It includes the full collection and a priority subset for the current period. Organize drafts by context of use ("When would I want to find this?"), not by topic.

A draft list is not:
- A Fleeting Notes inbox (which holds raw notes, not structured drafts)
- A publication archive (which holds finished work, not work in progress)
- A topic-based filing system (which groups drafts by subject, not by context of use)
- A task list (which tracks actions, not creative artifacts)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Navigation** | Makes every draft easy to find by context of use |
| **Priority selection** | Highlights the drafts to focus on during the current period |
| **Pipeline visibility** | Shows the state of the creative pipeline between capture and publication |
| **Loss prevention** | Keeps drafts from being forgotten across multiple locations |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Turns sorted Fleeting Notes into drafts during writing sessions |
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Selects the priority subset of drafts for the current period |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Uses the list to select drafts to develop further during writing sessions |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews the collection and selects what to publish next |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Navigable collection** | Readers can browse and search all drafts in one place |
| **Drafts linked to projects or concepts** | Each draft has at least one link to its context |
| **Priority subset marked** | The list clearly marks the drafts that are current priorities |
| **Organized by context of use** | The organization answers "When would I want to find this?" |
| **Updated regularly** | The list includes new drafts and no longer includes completed ones |

**Existence check**: Can another person browse the collection, find a specific draft by its context of use, and distinguish priority drafts from the rest?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Completeness** | The list includes every draft, even if the files live elsewhere | Look for drafts that the list does not include |
| **Context links** | Readers can find every draft by its context of use, not just its title | Navigate by context |
| **Current priorities** | The priority subset reflects the current strategizing period | Check the date of the last priority review |
| **No abandoned drafts left unmarked** | The list marks abandoned drafts or omits them | Check for stale entries |
| **Limited priority subset** | The priority subset is small enough to act on (3–7 items) | Count priority items |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Exocortex folder** | A folder of draft files with project or concept tags |
| **Index note** | A single note that lists all drafts with links, context, and priority markers |
| **Kanban board** | Columns: idea, in progress, ready for review, published |

### Minimal Structure

```
## Priority Drafts (current period)
| # | Draft | Context/Project | Status | Last Updated |
|---|-------|-----------------|--------|-------------|
| 1 | [title] | [project/concept] | in progress | [date] |

## Full Collection
| # | Draft | Context/Project | Status | Last Updated |
|---|-------|-----------------|--------|-------------|
| 1 | [title] | [project/concept] | idea | [date] |
| 2 | [title] | [project/concept] | paused | [date] |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Scattered locations | Drafts live in five apps with no single list to navigate them |
| Topic-based filing | A category like "Philosophy/Ethics/Kant" does not help you decide what to write next |
| No priority markers | All drafts look equally important, so the list does not guide your next choice |
| Unbounded growth | Hundreds of drafts accumulate without review, making it harder to choose one |
| Mixing drafts with Fleeting Notes | Mixing raw notes with structured drafts obscures which items are ready to develop |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.004 Draft](./PD.WP.004-draft.md) | An individual item in the collection |
| [PD.WP.010 Vanishing Notes](./PD.WP.010-fleeting-notes.md) | An earlier work product in the pipeline. Sorting these notes provides material for drafts. |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.004](../03-methods/PD.METHOD.004-thinking-in-writing.md), [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md)
- Creative pipeline: [PD.FORM.005](../02-domain-entities/formalizations/PD.FORM.005-creative-pipeline.md) (stages 2–3)
- Pack Navigation Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

