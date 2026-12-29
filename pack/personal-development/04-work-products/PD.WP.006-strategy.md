---
created: 2026-02-11
id: PD.WP.006
last_updated: 2026-12-28
name: Strategy (Document)
related:
  produced_by:
  - PD.METHOD.008
status: active
summary: 'A document that states hypotheses about how to achieve goals and resolve
  dissatisfactions. It quickly becomes outdated and needs weekly review. Structure:
  year → month-focus → month-draft'
---

# [PD.WP.006] Strategy (Document)

---

## Definition

**Strategy** (as a document) records hypotheses about which methods, projects, and resource allocations will resolve the agent's dissatisfactions and help achieve goals. The document can become outdated within days, so strategizing (PD.METHOD.008) is an ongoing process.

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
| **Immune system** | "Either you strategize, or others make plans for you" — an explicit strategy protects the agent's attention |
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
| Planning method | Translates strategic priorities into task schedules |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written artifact** | A reader can locate, open, and read it |
| **Contains hypotheses** | States which methods and projects are expected to resolve which dissatisfactions |
| **Contains reasoning** | Explains the choices and gives the selection criteria |
| **Dated** | Includes the creation date or the date of the latest update so readers can tell how current it is |
| **Actionable** | Leads to specific priority projects |

**Existence check**: Can another person read this document and understand what the agent is pursuing and why?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Freshness** | The last update is no more than a week old | Check the date |
| **Hypothesis framing** | The document frames choices as testable hypotheses, not commitments | Look for language such as "if...then" or "testing" |
| **Explicit selection criteria** | The document states the criteria for choosing projects | Look for a criteria section |
| **Pivot readiness** | The document states what would prompt a change in strategy | Look for statements such as "Would change if..." |
| **Coherent scope levels** | The document states which [scope levels](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md) (PD.FORM.090) the agent intends to act at now and later, and how they fit together | Check that the document names the levels and records a decision for each conflict it identifies |
| **Linked to dissatisfactions** | Every strategic choice traces back to a dissatisfaction | Check that each link is clear |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Exocortex post** | Draft or published post outlining current priorities |
| **Structured document** | Three main sections: year → month-focus → month-draft. A mission or vision section is rare |
| **Table** | Columns: project, method, dissatisfaction addressed, budget in hours, status |

### Canonical Structure (Strategy.md)

Three active horizons, with no quarterly level:

```markdown
# Strategy

## 2026 — desired outcomes and hypotheses
[Free text: desired states + "if...then..."]
[Each monthly result R refers to a line in this section]

## Focus: [month] [year]
### Monthly Constraint (what blocks everything else)
### Practitioner State (Growth / Chaos / Ceiling / Pivot)
### Scope levels (where I act now, where I intend to act, and how the levels fit together)
### Monthly results (R1–RN)
| R | Description | Completion criterion | Budget (h) | DEP (Dissatisfaction–Emotion–Problem) | Work product |

## Draft: [next month] [year]
[Ideas without budgets. Start writing around the 15th of the current month]
```

**Year → month link:** Each monthly result R refers to a line in the year's desired outcomes. If there is no link, ask: "Why are we doing this?"

**Draft for next month:** It starts as a list of ideas without estimates and becomes the monthly focus during the Monthly Session.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Strategy as permanent plan | Resists change and becomes obsolete |
| Strategy in the head | Others cannot inspect it |
| Strategy without selection criteria | Choices are arbitrary |
| Strategy without links to dissatisfactions | Projects may not address actual problems |
| Strategy without review | Loses relevance within days |

---

## References

- Produced by: [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

> On 28 December 2026, the pack author confirmed the addition of scope levels and how they fit together.

