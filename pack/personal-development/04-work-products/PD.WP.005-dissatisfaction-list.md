---
created: 2026-02-11
id: PD.WP.005
last_updated: 2026-12-28
name: Dissatisfaction List
related:
  produced_by:
  - PD.METHOD.008
status: active
summary: 'A structured list of dissatisfactions. Each entry captures a triad: problem
  (in the world), dissatisfaction (in me), and emotion (the signal). The list serves
  as input for strategizing.'
---

# [PD.WP.005] Dissatisfaction List

---

## Definition

A **Dissatisfaction List** is a structured inventory of the agent's dissatisfactions. Each entry captures a triad: the **problem** (an objective gap or situation in the world that the agent notices), the **dissatisfaction** (the internal state that arises from the gap between the current and desired situations), and the **emotion** (the signal that indicates priority or urgency). The list is the primary input for strategizing sessions.

Causal chain: **problem in the world → agent becomes aware → dissatisfaction inside the agent → emotion as a conscious signal**. The problem is objective, the dissatisfaction is subjective, and the emotion makes the dissatisfaction consciously noticeable.

A dissatisfaction list is NOT:
- A to-do list (which contains tasks, not dissatisfactions)
- A mood diary (which records emotional states without analyzing problems)
- A complaint list (which expresses frustration without structured analysis)
- A goal list (goals emerge from analyzing dissatisfactions, not the reverse)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Making concerns explicit** | Turns intuitive unease into descriptions the agent can analyze |
| **Strategizing input** | Provides the primary data for selecting priority projects |
| **Anxiety reduction** | Writing down dissatisfactions reduces unstructured worry |
| **Pattern detection** | Reveals recurring problems and persistent patterns of dissatisfaction over time |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | The agent creates and updates the list during weekly strategizing sessions |
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Fleeting notes about negative feelings feed into the list |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | The agent reviews the list weekly to update priorities and select projects |
| [Learner](../02-domain-entities/02A-roles.md#learner) | The learner monitors their state and tracks progress in addressing dissatisfactions |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written artifact** | Another person can open and inspect the list |
| **Structured entries** | Each entry has the triad: problem (in the world), dissatisfaction (in the agent), emotion (signal) |
| **Problem is objective** | Each entry describes a gap or situation in the world, not just an internal state |
| **Regularly updated** | The agent updates the list at least weekly during strategizing sessions |
| **Non-empty** | The list contains at least one entry. An empty list suggests incomplete reflection |

**Existence check**: Can another person read the list and understand what problems the agent faces and how the agent feels about them?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Completeness** | Covers all significant areas of life, not just one domain | Check that the list covers multiple areas |
| **Specificity** | Describes problems in concrete terms | Check that each entry describes an observable problem |
| **Triad integrity** | Each entry has all three: problem (in the world), dissatisfaction (in the agent), emotion (signal) | An entry is incomplete if a component is missing |
| **Emotion differentiation** | Distinguishes emotions (minutes) from feelings (weeks to years) | Check that the labels are specific, not generic |
| **Actionability** | Each entry can lead to a project | Check that no entry is purely a philosophical complaint |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Table** | Columns: problem (in the world), dissatisfaction (in the agent), emotion (signal), system and scope level ([PD.FORM.090](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)), whose interests are affected, priority |
| **Spreadsheet** | Structured data with columns that support sorting and filtering |
| **Exocortex entry** | A note in a personal knowledge base with tags and links |

### Minimal Structure

```
| # | Problem (in the world) | Dissatisfaction (in the agent) | Emotion | System, Scope Level | Whose Interests | Priority |
|---|------------------------|-------------------------------|---------|---------------------|-----------------|----------|
| 1 | [objective gap/situation] | [psychic state it produces] | [specific emotion] | [agent/family/community/etc., level 1-6] | [people affected] | [P0..P3 / root] |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Vague entries | "Something is wrong" gives the agent nothing to analyze or act on |
| Only negative emotions | The list misses opportunities such as "I could be doing X" |
| Never updated | A stale list does not reflect the current state |
| Too many entries without prioritization | The agent feels overwhelmed and does not know where to start |
| Kept in head | Keeping the list in mind does not make concerns explicit or reduce anxiety the way writing does |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> On 28 December 2026, the list gained two fields: scope level and whose interests are affected. The author confirmed the updated text that day.

