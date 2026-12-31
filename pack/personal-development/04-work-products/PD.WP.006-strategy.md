---
created: 2026-02-11
id: PD.WP.006
last_updated: 2026-12-28
name: Strategy (Document)
related:
  produced_by:
  - PD.METHOD.008
status: active
summary: 'A document that records hypotheses about methods for achieving goals and
  resolving dissatisfactions. It quickly becomes outdated and needs weekly review.
  Structure: year → current-month focus → next-month draft'
---

# [PD.WP.006] Strategy (Document)

---

## Definition

**Strategy** (as a document) records hypotheses about which methods, projects, and resource allocations will resolve the agent's dissatisfactions and help achieve their goals. The document can become outdated within days, so the agent practices Strategizing (PD.METHOD.008) continuously.

A strategy document is not:
- A permanent plan (it is a hypothesis, not a commitment)
- A to-do list (which contains tasks, not strategic choices)
- A vision statement (which describes aspirations rather than actions)
- The strategizing method itself (the document is a snapshot; the method is the process)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Hypothesis externalization** | Makes strategic choices easy to inspect and revise |
| **Decision record** | Records why the agent chooses some projects over others |
| **Immune system** | "Either you strategize, or others plan for you" — an explicit strategy protects the agent's attention |
| **Communication tool** | Lets the agent share the strategy with mentors or peers for feedback |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | The agent creates and updates the document during weekly strategizing sessions |
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | The agent develops the strategy through thinking in writing |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews the document weekly to maintain strategic focus |
| Planning method | Translates strategic priorities into task schedules |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written artifact** | Another person can locate, open, and read it |
| **Contains hypotheses** | States which methods and projects are expected to resolve which dissatisfactions |
| **Contains reasoning** | Explains the choices and lists the Selection Criteria |
| **Dated** | Shows when the agent created or last updated it so readers can tell how current it is |
| **Actionable** | Leads to specific priority projects |

**Existence check**: Can another person read this document and understand what the agent is pursuing and why?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Freshness** | The agent updates the document at least weekly | Check that the last update was within the past week |
| **Hypothesis framing** | The agent treats choices as testable hypotheses, not commitments | Look for wording such as "if...then" or "testing" |
| **Explicit Selection Criteria** | The document states how the agent chooses projects | Look for a criteria section |
| **Pivot readiness** | The document states what would prompt a change in strategy | Look for wording such as "Would change if..." |
| **Coherent activity scope levels** | The document states which activity scope levels ([PD.FORM.090](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)) the agent works at now, which levels they intend to work at later, and how the levels fit together | Check that the document names the levels and records a decision for each conflict it identifies |
| **Linked to dissatisfactions** | Every strategic choice traces back to a dissatisfaction | Check that each choice has an explicit link to a dissatisfaction |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Exocortex post** | Draft or published post outlining current priorities |
| **Structured document** | Year → current-month focus → next-month draft → optional mission or vision (rare) |
| **Table** | Columns: project, method, dissatisfaction addressed, time budget in hours, status |

### Canonical Structure (Strategy.md)

Three active horizons — no quarterly level:

```markdown
# Strategy

## Year 2026 — desired outcomes and hypotheses
[Free text: desired states and "if...then" statements]
[Each monthly R refers to a line in this section]

## Focus: [month] [year]
### Monthly Constraint (what blocks everything else)
### Practitioner State (Development / Chaos / Ceiling / Pivot)
### Activity scope levels (where I act now, where I intend to act, and how the levels fit together)
### Monthly results (R1–RN)
| R | Description | Completion criterion | Budget (h) | DEP | Work product |

## Draft: [next month] [year]
[Ideas without budgets. Start around the 15th of the current month]
```

**Year → month link:** Each monthly result (R) refers to a line in the year's desired outcomes. If the link is missing, ask: "Why are we doing this?"

**Next-month draft:** This draft becomes the next month's focus during the Monthly Session. It starts as a list of ideas without estimates.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Strategy as a permanent plan | Resists change and becomes obsolete |
| Strategy in the head | Others cannot inspect it |
| Strategy without Selection Criteria | Choices lack a clear rationale |
| Strategy without links to dissatisfactions | Projects may not address actual problems |
| Strategy with no review | Loses relevance within days |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> On 28 December 2026, the pack author confirmed the addition of the activity scope levels and how they fit together.

