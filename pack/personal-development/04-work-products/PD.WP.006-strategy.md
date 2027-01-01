---
created: 2026-02-11
id: PD.WP.006
last_updated: 2026-12-28
name: Strategy (Document)
related:
  produced_by:
  - PD.METHOD.008
status: active
summary: 'A document that records hypotheses about how to achieve goals and resolve
  dissatisfactions. It quickly becomes outdated and needs weekly review. Structure:
  year → current month focus → next month draft'
---

# [PD.WP.006] Strategy (Document)

---

## Definition

**Strategy** (as a document) records hypotheses about which methods to use, which projects to pursue, and how to allocate resources to resolve the agent's dissatisfactions and achieve goals. Treat the document as a snapshot that can become outdated within days. That is why Strategizing (PD.METHOD.008) is continuous.

A strategy document is NOT:
- A permanent plan (it records hypotheses, not commitments)
- A to-do list (it records strategic choices, not tasks)
- A vision statement (it guides action rather than just stating aspirations)
- The Strategizing method itself (the document is a snapshot; the method is the process)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Written hypotheses** | Makes strategic choices easy to inspect and revise |
| **Decision record** | Explains why the agent chooses some projects over others |
| **Immune system** | "Either you strategize, or others decide what you do" — an explicit strategy protects the agent's attention |
| **Communication tool** | Gives mentors or peers something concrete to review and comment on |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | The learner creates and updates the document in weekly strategizing sessions |
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | The learner develops the strategy through Thinking in Writing |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews the document weekly to maintain strategic focus |
| Planning method | Turns strategic priorities into scheduled tasks |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written artifact** | Someone can locate, open, and read it |
| **Contains hypotheses** | States which methods and projects are expected to resolve which dissatisfactions |
| **Contains reasoning** | Explains the choices by stating the selection criteria |
| **Dated** | Shows when the document was created or last updated so readers can tell how current it is |
| **Actionable** | Identifies specific priority projects |

**Existence check**: Can another person read this document and understand what the agent is pursuing and why?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Freshness** | The last update is no more than a week old | Check the date |
| **Hypothesis framing** | The document frames choices as testable hypotheses, not commitments | Look for wording such as "if...then" or "testing" |
| **Explicit selection criteria** | The document states the criteria for choosing projects | Look for a section on selection criteria |
| **Pivot readiness** | The document states what would prompt a change in strategy | Look for wording such as "Would change if..." |
| **Coherent activity scales** | The document states which [activity scales](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md) (PD.FORM.090) the agent intends to act at now and later, and how they fit together | Check that the document names the scales and records a decision for each conflict it identifies |
| **Linked to dissatisfactions** | Every strategic choice addresses a dissatisfaction | Check that each choice links to a specific dissatisfaction |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Exocortex post** | Draft or published post outlining current priorities |
| **Structured document** | Year → current month focus → next month draft → (mission or vision, rarely) |
| **Table** | Columns: project, method, dissatisfaction addressed, budget in hours, status |

### Canonical Structure (Strategy.md)

Three active horizons, with no quarterly level:

```markdown
# Strategy

## 2026 — desired outcomes and hypotheses
[Free text: desired states and "if...then" hypotheses]
[Each monthly result (R) refers to a line in this section]

## Focus: [month] [year]
### Monthly Constraint (what blocks everything else)
### Practitioner State (Chaos / Ceiling / Pivot / Growth)
### Activity scales (where I act now, where I plan to act, and how the scales fit together)
### Monthly results (R1–RN)
| R | Description | Completion criterion | Budget (h) | DEP | Work Product |

## Draft: [next month] [year]
[Ideas without budgets. Start drafting around the 15th of the current month]
```

**Year-to-month link:** Each monthly result (R) refers to a line in the year's desired outcomes. If the link is missing, ask: "Why are we doing this?"

**Next month draft:** It starts as a list of ideas without estimates and becomes the next month's focus at the Monthly Session.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Strategy as a permanent plan | Resists change and becomes irrelevant |
| Strategy kept in your head | Others cannot inspect it, and you lose the benefit of writing it down |
| Strategy without selection criteria | Choices lack a clear rationale |
| Strategy not linked to dissatisfactions | Projects may not address the actual problems |
| Strategy never reviewed | Loses relevance within days |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> On 28 December 2026, the pack author confirmed the addition of activity scales and the requirement to show how they fit together.

