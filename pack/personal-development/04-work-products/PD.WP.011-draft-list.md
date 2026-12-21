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

The **Draft List** collects all drafts and highlights a priority subset for the current period. It sits between fleeting notes and publications in the Creative Pipeline. Organize drafts by context of use, such as a project or concept, rather than by topic. Ask: "When would I want to find this?"

A draft list is NOT:
- A fleeting notes inbox (which holds raw notes, not structured drafts)
- A publication archive (which holds finished work, not work in progress)
- A topic-based filing system (which groups items by subject, not by context of use)
- A task list (which tracks actions, not creative artifacts)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Navigation** | Makes drafts easy to find by context of use |
| **Priority selection** | Highlights the priority subset for the current period |
| **Pipeline visibility** | Shows the state of the Creative Pipeline between capture and publication |
| **Loss prevention** | Keeps drafts from getting lost across scattered locations |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Turns sorted fleeting notes into drafts during writing sessions |
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Selects the priority subset of drafts for the current period |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Uses the list to pick drafts to develop in writing sessions |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews the collection and selects what to publish next |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Navigable collection** | Readers can browse and search the collection in one place |
| **Drafts linked to projects or concepts** | Each draft has at least one context link |
| **Priority subset marked** | Readers can see which drafts are current priorities |
| **Organized by context of use** | The structure answers "When would I want to find this?" |
| **Updated regularly** | New drafts appear in the list, and completed drafts leave it |

**Existence check**: Can another person browse the collection, find a specific draft by its context of use, and tell which drafts are priorities?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Completeness** | The list includes all drafts | Audit for stray drafts |
| **Context links** | Readers can find every draft by context of use, not just by title | Navigate by context |
| **Current priorities** | The priority subset reflects the current strategizing period | Check the date of the last priority review |
| **No abandoned drafts left unmarked** | The list marks abandoned drafts explicitly or removes them | Audit for stale entries |
| **Bounded priority** | The priority subset is small enough to act on (3–7 items) | Count priority items |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Exocortex folder** | Folder with draft files tagged by project or concept |
| **Index note** | Master note that lists all drafts with links, context, and priority marks |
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

| Anti-Pattern | Why It Causes Problems |
|--------------|-----------------|
| Scattered locations | Drafts spread across five apps leave no single collection to browse |
| Topic-based filing | A category like "Philosophy/Ethics/Kant" does not help you decide what to write next |
| No priority marking | All drafts look equally important, so the list does not guide your next choice |
| Unbounded growth | Hundreds of drafts make it harder to choose what to work on if you never prune the list |
| Conflating drafts with fleeting notes | Mixing raw notes with structured drafts obscures their stage in the pipeline |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.004 Draft](./PD.WP.004-draft.md) | An individual item in the collection |
| [PD.WP.010 Fleeting Notes](./PD.WP.010-fleeting-notes.md) | An earlier stage in the pipeline: sorted fleeting notes become drafts |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md), [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md)
- Creative Pipeline: [PD.FORM.005](../02-domain-entities/formalizations/PD.FORM.005-creative-pipeline.md) (stages 2–3)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

