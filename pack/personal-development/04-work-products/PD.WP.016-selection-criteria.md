---
id: PD.WP.016
name: Selection Criteria
aliases:
- Selection Criteria
status: active
summary: Personal criteria for choosing priority projects based on values and resources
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

**Selection Criteria** are personal criteria for choosing priority projects and making strategic decisions. They reflect the agent's values, resources, and interests. They use a qualitative scale (Excellent/Good/Satisfactory/Unsatisfactory), not numeric weights. They include "anti-criteria" that state what the agent refuses to do. The agent reviews and updates them during strategizing sessions. Selection criteria connect values (who I am) to projects (what I do).

Selection criteria are NOT:
- A values list (a values list names values in the abstract; criteria turn them into tests for decisions)
- A scoring rubric (a scoring rubric assigns numeric weights; these criteria use a qualitative scale)
- Goals (goals describe desired outcomes; criteria filter options)
- Preferences (preferences depend on the situation; criteria remain stable across strategizing sessions)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Decision quality** | Replaces intuition-based selection with explicit criteria |
| **Consistency** | Uses the same criteria across strategizing sessions to prevent mood-driven shifts |
| **Values alignment** | Ensures that projects serve personal values, not just external demands |
| **Downside protection** | Uses anti-criteria to rule out projects whose potential harm exceeds an acceptable limit |
| **Transparency** | Makes the reasoning behind choices easy to review and revise |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | The agent creates and refines the criteria during strategizing sessions |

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
| **Written list** | The criteria appear in a document, not just "in my head" |
| **Positive criteria** | Start with 2–3 criteria that describe what makes a project worth pursuing. Add more only as needed. The author's guide advises, "Start with 2–3 and gradually add more if needed" and "2–3 core working criteria are enough" |
| **Negative criteria** | At least one anti-criterion describes what the agent refuses to do |
| **Qualitative scale** | The criteria use Excellent/Good/Satisfactory/Unsatisfactory, not numeric ratings |
| **Review during strategizing** | The agent rereads and refines the criteria during strategizing sessions. The author's guide sets no fixed review frequency |

**Existence check**: Can another person read these criteria, apply them to a candidate project, and justify a decision to accept or reject it?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Discriminating** | The criteria distinguish between projects rather than saying something vague like "must be good" | Apply the criteria to three projects. Do they produce different results? |
| **Values-rooted** | Each criterion reflects a personal value or resource constraint | Check that each criterion states the connection explicitly |
| **Anti-criteria present** | Anti-criteria set a limit on acceptable harm | Check for at least one anti-criterion |
| **Qualitative scale** | The criteria use no numeric weights or formulas | Check that the scale is Excellent/Good/Satisfactory/Unsatisfactory |
| **Effect on other systems** | When relevant, a criterion covers how a project affects the agent's other roles and systems and whether it lets the agent act at a wider scope | Check that the agent includes such a criterion or deliberately omits it |
| **Stable but evolving** | The core criteria stay the same, but the agent refines the details during strategizing sessions | Compare the criteria across sessions |
| **Actually used** | The agent uses the criteria to select priority projects | Check that the selection rationale references the criteria |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Criteria list** | Named criteria with descriptions and definitions for each rating on the qualitative scale |
| **Evaluation table** | Rows: candidate projects. Columns: criteria. Cells: qualitative ratings |
| **Exocortex note** | A structured note with separate sections for positive and negative criteria |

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
| Numeric weights | They create a false sense of precision: "7.3 vs 7.1" is noise, not signal |
| No anti-criteria | Without clear limits, the agent can take on projects with catastrophic downsides |
| Too many criteria | The author's guide advises, "Do not get bogged down in too many criteria at the start." Too many criteria make the session bureaucratic. Two or three working criteria are enough |
| Criteria never applied | The agent writes the criteria once but still selects projects by intuition |
| Borrowed criteria | The agent uses someone else's criteria without adapting them |
| Only positive criteria | "What I want" without "what I refuse" offers no protection against downside risks |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.007 Priority Projects List](./PD.WP.007-priority-projects-list.md) | Lists the projects the agent selects using these criteria |
| [PD.WP.005 Dissatisfaction List](./PD.WP.005-dissatisfaction-list.md) | The dissatisfactions help the agent decide which criteria to include |
| [PD.WP.006 Strategy (Document)](./PD.WP.006-strategy.md) | Provides context for formulating the criteria |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Fatal Strategic Error — no downside limit | PD.FAIL.022 |
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md); [PD.METHOD.105 Choosing Priorities With Criteria and a Rating Scale](../03-methods/PD.METHOD.105-priority-selection-by-criteria-scale.md)
- Map: [PD.MAP.001 Pack Navigation Map](../07-map/PD.MAP.001.md)

> 18 December 2026 — The recommendation changed from "at least 3" and "3–7" criteria to "start with 2–3," in line with section 8 of *Self-Development Methods*. The quarterly review requirement was removed because the guide sets no fixed frequency. PD.METHOD.105 was added to `produced_by`.

> 18 December 2026 — The author confirmed these changes.

> 28 December 2026 — The quality criteria were expanded to cover a project's effect on other systems and whether it lets the agent act at a wider scope. The author confirmed the change that day.

