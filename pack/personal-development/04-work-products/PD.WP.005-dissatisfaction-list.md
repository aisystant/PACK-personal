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

The **Dissatisfaction List** is a structured inventory of the agent's dissatisfactions. Each entry captures a triad: the **problem** (an objective gap or situation in the world that the agent notices), the **dissatisfaction** it produces (an internal state that reflects the gap between what is and what the agent wants), and the **emotion** that signals the dissatisfaction and indicates its priority or urgency. The list is the primary input for strategizing sessions.

Causal chain: **problem in the world → agent becomes aware → dissatisfaction inside the agent → emotion as a conscious signal**. The problem is objective. The dissatisfaction is subjective. The emotion makes the dissatisfaction noticeable.

A dissatisfaction list is NOT:
- A to-do list (which contains tasks, not dissatisfactions)
- A mood diary (which records emotional states without analyzing problems)
- A complaint list (which expresses frustration without structured analysis)
- A goal list (goals emerge from analyzing dissatisfactions, not the reverse)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Making concerns explicit** | Turns vague unease into written descriptions that the agent can analyze |
| **Strategizing input** | Provides the primary input for selecting priority projects |
| **Anxiety reduction** | Reduces unstructured worry by putting dissatisfactions into words |
| **Pattern detection** | Reveals recurring problems and persistent patterns of dissatisfaction over time |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | The agent creates and updates the list during weekly strategizing sessions |
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Fleeting Notes about negative feelings feed into the list |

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
| **Structured entries** | Each entry includes the triad: problem (in the world), dissatisfaction (in the agent), and emotion (the signal) |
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
| **Triad integrity** | Includes all three components in each entry: problem (in the world), dissatisfaction (in the agent), and emotion (the signal) | An entry is incomplete if any component is missing |
| **Emotion differentiation** | Distinguishes emotions (minutes) from feelings (weeks to years) | Check that labels are specific, not generic |
| **Actionability** | Each entry can lead to a project | Check that entries point to possible action rather than merely expressing philosophical concerns |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Table** | Columns: problem (in the world), dissatisfaction (in the agent), emotion (the signal), system and activity scale ([PD.FORM.090](../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)), whose interests are affected, priority |
| **Spreadsheet** | Structured data with columns that support sorting and filtering |
| **Exocortex entry** | A note in the personal knowledge base with tags and links |

### Minimal Structure

```
| # | Problem (in the world) | Dissatisfaction (in the agent) | Emotion | System, Activity Scale | Whose Interests | Priority |
|---|------------------------|-------------------------------|---------|---------------------|-----------------|----------|
| 1 | [objective gap/situation] | [psychic state it produces] | [specific emotion] | [agent/family/community/etc., level 1-6] | [people affected] | [P0..P3 / root] |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Vague entries | "Something is wrong" gives the agent nothing concrete to analyze or act on |
| Only negative emotions | The agent misses opportunities signaled by positive dissatisfactions, such as "I could be doing X" |
| Never updated | The list no longer reflects the current state |
| Too many entries without prioritization | The agent feels overwhelmed and does not know where to start |
| Kept in head | The agent misses the benefits of making concerns explicit and reducing anxiety |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> 28 December 2026 — The pack author confirmed the addition of the activity scope level and the field for whose interests are affected.

