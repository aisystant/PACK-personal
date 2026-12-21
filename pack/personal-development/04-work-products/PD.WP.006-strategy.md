---
created: 2026-02-11
id: PD.WP.006
last_updated: 2026-04-01
name: Strategy (Document)
related:
  produced_by:
  - PD.METHOD.008
status: active
summary: 'A document that records hypotheses about how to achieve goals and resolve
  dissatisfactions. It quickly becomes outdated and needs weekly review. Structure:
  year → monthly focus → next month''s draft'
---

# [PD.WP.006] Strategy (Document)

---

## Definition

**Strategy** (as a document) records hypotheses about which methods, projects, and resource allocations can resolve the agent's dissatisfactions and achieve its goals. Treat the document as a short-lived artifact: it can become outdated within days, so Strategizing (PD.METHOD.008) is continuous.

A strategy document is NOT:
- A permanent plan (it is a hypothesis, not a commitment)
- A to-do list (which contains tasks, not strategic choices)
- A vision statement (which is aspirational, not actionable)
- The Strategizing method itself (the document is a snapshot; the method is the process)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Hypothesis externalization** | Makes strategic choices easy to examine and revise |
| **Decision record** | Explains why the agent chooses some projects over others |
| **Immune system** | "Either you set your own strategy, or others make plans for you" — an explicit strategy protects the agent's attention |
| **Communication tool** | Gives mentors or peers something concrete to review and comment on |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Create and update the document during weekly Strategizing sessions |
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Use Thinking in Writing to develop the strategy |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [Learner](../02-domain-entities/02A-roles.md#learner) | Reviews the strategy weekly to stay focused on priorities |
| Planning method | Translates strategic priorities into task schedules |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written artifact** | A reader can locate, open, and read it |
| **Contains hypotheses** | States which methods or projects the agent expects to resolve each dissatisfaction |
| **Contains reasoning** | Explains the criteria the agent uses to make choices |
| **Dated** | Shows when the agent created or last updated it so readers can tell how current it is |
| **Actionable** | Leads to specific priority projects |

**Existence check**: Can another person read this document and understand what the agent is pursuing and why?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Freshness** | The agent updates the document at least once a week | Check the date of the last update |
| **Hypothesis framing** | The document presents choices as testable hypotheses, not commitments | Look for wording such as "if...then" or "testing" |
| **Explicit selection criteria** | The document states the criteria for choosing projects | Look for a section that lists the criteria |
| **Pivot readiness** | The document states when the strategy would change | Look for wording such as "Would change if..." |
| **Linked to dissatisfactions** | Every strategic choice traces back to a dissatisfaction | Check that each choice identifies the dissatisfaction it addresses |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Exocortex post** | Draft or published post outlining current priorities |
| **Structured document** | Year → monthly focus → next month's draft → (mission/vision, rarely) |
| **Table** | Columns: project, method, dissatisfaction addressed, budgeted hours, status |

### Canonical Structure (Strategy.md)

Three active horizons — no quarterly level:

```markdown
# Strategy

## 2026 — aspirations and hypotheses
[Free text: desired states + "if... then..."]
[Each monthly result (R) links to a line in this section]

## Focus: [month] [year]
### Monthly Constraint (what blocks everything else)
### Practitioner State (Development / Chaos / Ceiling / Pivot)
### Monthly results (R1–RN)
| R | Description | Completion criterion | Budget (h) | DEP | Work Product |

## Draft: [next month] [year]
[Ideas without budgets. Start writing around the 15th of the current month]
```

**Year → month link:** Each monthly result (R) links to a line in the annual aspirations. If a result has no link, ask: "Why are we doing this?"

**Next month's draft:** Start with a list of ideas without estimates. Turn the draft into the monthly focus during the Monthly Session.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Strategy as permanent plan | Resists change and becomes outdated |
| Strategy in the head | Others cannot examine or challenge it |
| Strategy without selection criteria | Choices are arbitrary |
| Strategy without links to dissatisfactions | Projects may not address actual problems |
| No review | The strategy loses relevance within days |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

