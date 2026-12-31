---
id: PD.WP.016
name: Selection Criteria
aliases:
- Selection Criteria
status: active
summary: Personal criteria that reflect values and resources and guide the strategic
  selection of priority projects
created: 2026-02-19
last_updated: 2026-12-28
related:
  produced_by:
  - PD.METHOD.008
  - PD.METHOD.105
---

# [PD.WP.016] Selection Criteria

---

## Definition

**Selection Criteria** are personal criteria for selecting priority projects and making strategic decisions. They reflect the agent's values, resources, and interests. They use a qualitative scale (Excellent/Good/Satisfactory/Unsatisfactory), not numeric weights. They must include what the agent refuses to do ("anti-criteria"). The agent updates them during strategizing sessions. Selection criteria connect values (who I am) to projects (what I do).

Selection criteria are NOT:
- A values list (a values list names values in the abstract; criteria show how to apply them to decisions)
- A scoring rubric that assigns numeric weights (selection criteria use a qualitative scale)
- Goals (goals describe desired outcomes; criteria help decide what to accept or reject)
- Preferences (preferences depend on the situation; criteria remain stable across strategizing sessions)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Decision quality** | Replaces intuition-based selection with explicit criteria |
| **Consistency** | Applying the same criteria across strategizing sessions prevents mood-driven shifts |
| **Values alignment** | Ensures projects serve personal values, not just external demands |
| **Downside protection** | Anti-criteria set a limit on acceptable harm and prevent catastrophic choices |
| **Transparency** | Makes the reasons for a selection easy to inspect and revise |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Create and refine the criteria during strategizing sessions |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Apply the criteria to candidate projects to select priorities |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Consults the criteria when making strategic decisions between sessions |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written list** | Write the criteria in a document rather than keeping them "in my head" |
| **Positive criteria** | Start with 2–3 criteria that describe what makes a project worth pursuing. Two or three core criteria are enough to start. Add more only as needed |
| **Negative criteria** | Include at least one anti-criterion that describes what the agent refuses to do |
| **Qualitative scale** | Use Excellent/Good/Satisfactory/Unsatisfactory, not numbers |
| **Review during strategizing** | Reread and refine the criteria during strategizing sessions. The author's guide sets no fixed frequency |

**Existence check**: Can another person read the criteria, apply them to a candidate project, and justify a decision to accept or reject it?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Discriminating** | Criteria distinguish between projects instead of saying only "must be good" | Apply them to three projects. Do the outcomes differ? |
| **Values-rooted** | Each criterion reflects a personal value or resource constraint | Check that each link to a value or constraint is explicit |
| **Anti-criteria present** | Anti-criteria limit the maximum acceptable harm | Check for at least one anti-criterion |
| **Qualitative scale** | The criteria use no numeric weights or formulas | Check that the scale is Excellent/Good/Satisfactory/Unsatisfactory |
| **Effect on other systems** | When relevant, a criterion covers how a project affects the agent's other roles and systems and whether it lets the agent act at a wider scope | Check that the list includes such a criterion or that the agent deliberately omits it |
| **Stable but evolving** | Core criteria stay in place. The agent refines the details during strategizing sessions | Compare the criteria across sessions |
| **Actually used** | The agent uses the criteria to select priority projects | Check that the selection rationale cites the criteria |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Criteria list** | Named criteria with descriptions and definitions for each qualitative rating |
| **Evaluation table** | Rows: candidate projects. Columns: criteria. Cells: qualitative ratings |
| **Exocortex note** | Structured note with sections for positive and negative criteria |

### Minimal Structure

```
## Positive Criteria
| # | Criterion | Description | Excellent | Good | Satisfactory | Unsatisfactory |
|---|-----------|-------------|-----------|------|--------------|----------------|
| 1 | [name] | [what it measures] | [definition] | [definition] | [definition] | [definition] |

## Anti-Criteria (Refusals)
| # | Anti-Criterion | Description | Red Line |
|---|---------------|-------------|----------|
| 1 | [name] | [what I refuse] | [specific boundary] |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Numeric weights | Create an illusion of precision. The difference between "7.3" and "7.1" is noise, not signal |
| No anti-criteria | Without clear limits, the agent can take on projects with catastrophic downsides |
| Too many criteria | Starting with too many criteria turns the session into a bureaucratic exercise. Two or three working criteria are enough |
| Criteria never applied | The agent writes the criteria once but still selects projects by intuition |
| Borrowed criteria | The agent uses someone else's criteria without adapting them |
| Only positive | "What I want" without "what I refuse" leaves the agent without downside protection |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.007 Priority Projects List](./PD.WP.007-priority-projects-list.md) | Lists the projects the agent selects using these criteria |
| [PD.WP.005 Dissatisfaction List](./PD.WP.005-dissatisfaction-list.md) | Dissatisfactions help determine which criteria to include |
| [PD.WP.006 Strategy (Document)](./PD.WP.006-strategy.md) | Provides context for formulating the criteria |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Fatal Strategic Error — no downside limit | PD.FAIL.022 |
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md); [PD.METHOD.105](../03-methods/PD.METHOD.105-priority-selection-by-criteria-scale.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> 18 December 2026 — In line with section 8 of *Self-Development Methods*, the recommendation changed from "at least 3" and "3–7" to "2–3 to start." The quarterly review requirement was removed because the guide sets no fixed frequency. PD.METHOD.105 was added as a method that produces these criteria.

> 18 December 2026 — The pack author confirmed these changes.

> 28 December 2026 — The pack author confirmed the addition of a criterion covering the project's effect on other systems and whether it lets the agent act at a wider scope.

