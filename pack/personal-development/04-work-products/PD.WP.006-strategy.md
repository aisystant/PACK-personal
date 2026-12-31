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

**Strategy** (as a document) records hypotheses about which methods, projects, and resource allocations will resolve the agent's dissatisfactions and achieve its goals. The document can become outdated within days, so strategizing (PD.METHOD.008) is an ongoing process.

A strategy document is NOT:
- A permanent plan (it is a hypothesis, not a commitment)
- A to-do list (which contains tasks, not strategic choices)
- A vision statement (which is aspirational, not actionable)
- The strategizing method itself (the document is a snapshot; the method is the process)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Hypothesis externalization** | Makes strategic choices easy to inspect and revise |
| **Decision record** | Records why the agent chooses some projects over others |
| **Immune system** | "If you do not strategize, others make plans for you." An explicit strategy protects the agent's attention. |
| **Communication tool** | Lets the agent share the strategy with mentors or peers for feedback |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Create and update the document during weekly strategizing sessions |
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Develop the strategy through thinking in writing |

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
| **Written artifact** | A reader can locate, open, and read it |
| **Contains hypotheses** | States which methods or projects are expected to resolve which dissatisfactions |
| **Contains reasoning** | Explains the choices by stating the selection criteria |
| **Dated** | Shows when the agent created or last updated it so readers can tell whether it is current |
| **Actionable** | Leads to specific priority projects |

**Existence check**: Can another person read this document and understand what the agent is pursuing and why?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Freshness** | The agent updates the document at least once a week | Check the date of the last update |
| **Hypothesis framing** | The document treats choices as testable hypotheses, not commitments | Look for wording such as "if...then" or "testing" |
| **Explicit selection criteria** | The document states the criteria for choosing projects | Look for a section on selection criteria |
| **Pivot readiness** | The document states the conditions for changing strategy | Look for wording such as "Would change if..." |
| **Coherent activity scope levels** | The document states the [Creator Activity Scope Levels](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md) at which the agent intends to act now and later, and explains how they fit together | Check that it names the levels and records a decision for each conflict it identifies |
| **Links to dissatisfactions** | Every strategic choice traces back to a dissatisfaction | Check that each choice is linked to a dissatisfaction |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Exocortex post** | Draft or published post outlining current priorities |
| **Structured document** | Year → current month focus → next month draft → (mission/vision, rarely) |
| **Table** | Columns: project, method, dissatisfaction addressed, hours budget, status |

### Canonical Structure (Strategy.md)

Three active horizons, with no quarterly level:

```markdown
# Strategy

## Year 2026 — desired outcomes and hypotheses
[Free text: desired states + "if...then..."]
[Each monthly result (R) points to a line in this section]

## Focus: [month] [year]
### Monthly Constraint (what blocks everything else)
### State (Development / Chaos / Ceiling / Pivot)
### Activity scope levels (where I act now, where I plan to act, and how they fit together)
### Monthly results (R1–RN)
| R | Description | Completion criterion | Budget (h) | DEP | Work product |

## Draft: [next month] [year]
[Ideas without budgets. Start writing around the 15th of the current month]
```

**Year → month link:** Each monthly result (R) points to a line in the year's list of desired outcomes. If the link is missing, ask: "Why are we doing this?"

**Next month draft:** The draft starts as a list of ideas without estimates. It becomes the next month's focus during the monthly session.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Strategy as a permanent plan | Resists change and becomes obsolete |
| Strategy in the head | Others cannot inspect it |
| Strategy without selection criteria | Choices lack a clear basis |
| Strategy without links to dissatisfactions | Projects may not address actual problems |
| Strategy without review | Loses relevance within days |

---

## References

- Produced by: [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

> On 28 December 2026, the document added activity scope levels and how they fit together. The pack author confirmed the change that day.

