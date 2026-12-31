---
created: 2026-02-11
id: PD.WP.006
last_updated: 2026-12-28
name: Strategy (Document)
related:
  produced_by:
  - PD.METHOD.008
status: active
summary: 'A document that sets out hypotheses about which methods will achieve goals
  and resolve dissatisfactions. It quickly becomes outdated and needs weekly review.
  Structure: year → monthly focus → next-month draft'
---

# [PD.WP.006] Strategy (Document)

---

## Definition

**Strategy** (as a document) records hypotheses about which methods, projects, and resource allocations will resolve the agent's dissatisfactions and achieve its goals. Treat the strategy document as an artifact that can become outdated within days. This is why strategizing (PD.METHOD.008) must be continuous.

A strategy document is **not**:
- A permanent plan (it is a hypothesis, not a commitment)
- A to-do list (which contains tasks, not strategic choices)
- A vision statement (which is aspirational, not actionable)
- The strategizing method itself (the document is a snapshot; the method is the process)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Hypothesis externalization** | Makes strategic choices visible so people can review and revise them |
| **Decision record** | Records why the agent chooses some projects over others |
| **Immune system** | "Either you strategize, or others plan for you." An explicit strategy protects the agent's attention |
| **Communication tool** | Gives mentors or peers something concrete to review and comment on |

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
| Planning method | Turns strategic priorities into task schedules |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written artifact** | Someone can locate, open, and read it |
| **Contains hypotheses** | States which methods or projects are expected to resolve which dissatisfactions |
| **Contains reasoning** | Explains the choices using selection criteria |
| **Dated** | Shows when it was created or updated so readers can tell how current it is |
| **Actionable** | Identifies specific priority projects |

**Existence check**: Can another person read this document and understand what the agent is pursuing and why?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Freshness** | The document is no more than a week out of date | Check the date |
| **Hypothesis framing** | The document presents choices as testable hypotheses, not commitments | Look for phrases such as "if ... then" and "testing" |
| **Explicit selection criteria** | The document states the criteria for choosing projects | Look for a section on selection criteria |
| **Pivot readiness** | The document states what would trigger a change in strategy | Look for a statement such as "The strategy would change if ..." |
| **Coherent scope levels** | The document names the [scope levels](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md) (PD.FORM.090) at which the agent acts now and intends to act later. It explains how they fit together | Check that the document names the levels and records a decision for each conflict it identifies |
| **Linked to dissatisfactions** | Every strategic choice traces back to a dissatisfaction | Check that each link is visible |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Exocortex post** | Draft or published post outlining current priorities |
| **Structured document** | Year → monthly focus → next-month draft, with an optional mission or vision section in rare cases |
| **Table** | Columns: project, method, dissatisfaction addressed, time budget in hours, status |

### Canonical Structure (Strategy.md)

Three active horizons, with no quarterly level:

```markdown
# Strategy

## Year 2026 — aspirations and hypotheses
[Free text: desired states and "if ... then ..." statements]
[Each monthly result links to a line in this section]

## Focus: [month] [year]
### Monthly Constraint (what blocks everything else)
### State (Development / Chaos / Ceiling / Pivot)
### Activity scope levels (where I act now, where I intend to act, and how the levels fit together)
### Monthly results (R1–RN)
| R | Description | Completion criterion | Budget (h) | DEP | Work product |

## Draft: [next month] [year]
[Ideas without budgets. Start drafting around the 15th of the current month]
```

**Year → month link:** Each monthly result (R) links to a line in the year's aspirations. If a link is missing, ask: "Why are we doing this?"

**Next-month draft:** It starts as a list of ideas without estimates and becomes the monthly focus during the Monthly Session.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Strategy as a permanent plan | Resists change and becomes obsolete |
| Strategy in your head | Others cannot inspect it, and you lose the benefit of writing it down |
| Strategy without selection criteria | Choices are arbitrary |
| Strategy without links to dissatisfactions | Projects may not address actual problems |
| Strategy that no one reviews | Loses relevance within days |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

> On 28 December 2026, the pack author confirmed the addition of scope levels and the requirement that they fit together.

