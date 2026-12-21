---
created: 2026-02-19
id: PD.WP.009
last_updated: 2026-02-19
name: Information Resources List
related:
  produced_by:
  - PD.METHOD.003
  - PD.METHOD.008
status: active
summary: Curated list of information resources for Systematic Slow Reading, linked
  to priority projects
---

# [PD.WP.009] Information Resources List

---

## Definition

The **Information Resources List** is a curated list of information resources (books, courses, articles, podcasts) for Systematic Slow Reading. It links resources to priority projects from Strategizing. It groups resources by project or theme and records their priority and reading status. The list connects strategic priorities to daily reading practice. It helps the agent read what serves current projects rather than what the environment suggests.

An information resources list is NOT:
- A "to-read" list that grows without limits or priorities
- A bibliography that catalogs sources after the fact rather than for active use
- A bookmarks folder that accumulates resources without curation or links to projects
- A recommendation list that reflects other people's priorities rather than the agent's

---

## Purpose

| Function | Description |
|----------|-------------|
| **Strategic alignment** | Ensures reading serves priority projects rather than passing interests |
| **Curation** | Limits information intake to a manageable set of relevant sources |
| **Avoiding feed-driven reading** | Keeps reading choices from drifting toward whatever a feed or algorithm suggests |
| **Progress tracking** | Makes reading status visible (not started, in progress, completed) |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.003 Systematic Slow Reading](../03-methods/PD.METHOD.003-systematic-slow-reading.md) | The learner selects and curates resources during reading practice |
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Priority projects determine which resources take precedence |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.003 Systematic Slow Reading](../03-methods/PD.METHOD.003-systematic-slow-reading.md) | Daily reading sessions draw from this list |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Selects the next resource to read based on current project priorities |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written artifact** | Another person can open and inspect the list |
| **Connected to projects** | The list links resources to priority projects from Strategizing |
| **Contains at least 5 resources** | The list contains enough resources to show active curation |
| **Priority marking** | Resources have explicit priority levels |
| **Reading status** | Each resource has a status (not started / in progress / completed) |
| **Updated during Strategizing** | The learner reviews and updates the list during Strategizing sessions |

**Existence check**: Can another person inspect this list and tell what the agent is reading, which project it serves, and how far the agent has progressed?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Project linkage** | Every resource links to a priority project | Check each resource for a project link |
| **Bounded size** | The active list is manageable and does not contain 200 unread items | Count active resources |
| **Diverse types** | The list includes books, courses, and articles rather than a single format | Check for multiple formats |
| **Freshness** | The learner moves completed resources off the active list and adds new ones during Strategizing | Check the date of the last update |
| **No orphans** | The learner links each resource to a project or removes it | Check for unlinked items |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Table** | Columns: resource, type, project, priority, status, notes |
| **Exocortex note** | Structured note with a section for each project and its resources |
| **Spreadsheet** | Filterable by project, status, and priority |

### Minimal Structure

```
| # | Resource | Type | Project | Priority | Status | Notes |
|---|----------|------|---------|----------|--------|-------|
| 1 | [title] | book | [project name] | high | in progress | Ch. 1-3 done |
| 2 | [title] | course | [project name] | medium | not started | — |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Unbounded "to-read" list | The list grows to hundreds of entries, creates guilt, and receives no curation |
| Environment-driven selection | The learner reads what appears in the feed instead of what serves current projects |
| No project linkage | Resources lack a clear connection to strategic priorities |
| Never pruned | Completed and irrelevant items accumulate and obscure active ones |
| Only books | The list omits faster sources, such as articles and podcasts, for immediate needs |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.007 Priority Projects List](./PD.WP.007-priority-projects-list.md) | Determines which projects drive resource selection |
| [PD.WP.003 Educational Notes](./PD.WP.003-educational-notes.md) | Result from reading resources on this list |
| [PD.WP.010 Fleeting Notes](./PD.WP.010-fleeting-notes.md) | Capture thoughts during reading sessions that draw on this list |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Work Product Confused with Description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.003](../03-methods/PD.METHOD.003-systematic-slow-reading.md), [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md)
- Distinction: PD.D.023 (Information Consumption vs SSR)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

