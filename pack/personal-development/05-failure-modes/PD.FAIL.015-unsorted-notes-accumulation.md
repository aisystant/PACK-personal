---
category: work-product-failure
created: 2026-02-19
id: PD.FAIL.015
last_updated: 2026-02-19
name: Unsorted Notes Accumulation
related:
  applies_to:
  - PD.METHOD.004
  - PD.FORM.005
  violates: []
severity: major
status: active
summary: Notes pile up instead of being sorted into drafts. The agent captures notes
  but does not process them, so the pipeline stalls at stage 1.
type: instrumental
---

# [PD.FAIL.015] Unsorted Notes Accumulation

---

## Definition

Notes pile up instead of being sorted into drafts. The agent captures notes but does not process them. The Creative Pipeline stalls at stage 1 (note-taking): the agent does not group notes by topic or use them to create drafts. As the backlog grows, it becomes harder to process.

---

## Error Type

**Type**: `instrumental` — the agent does not produce the Work Product (sorted notes), so the pipeline stalls.

---

## Detection Test

**How this error shows up in speech or writing:**

| Symptom | Example |
|---------|---------|
| Growing backlog | "I have 200 unsorted notes" |
| Old notes | Notes older than one week remain unsorted |
| Capture fatigue | "Why take more notes if I never process them?" |
| No sorting habit | "I take notes, but I always put off sorting them" |
| Search instead of sorting | "I can just search when I need something" |

**Test question**: Are there unsorted notes older than one week? No unsorted notes should remain after a sorting session. If the backlog only grows, this failure mode is active.

---

## Why This Is an Error

| Pipeline Stage | Status | Consequence |
|---------------|--------|-------------|
| 1. Note-taking | Active (capturing) | Notes accumulate |
| 2. Note-sorting | **Stalled** | The agent does not group notes by topic |
| 3. Drafting | No input | No sorted material to draft from |
| 4. Publishing | Impossible | No drafts to publish |

The pipeline breaks at the sorting stage. Capture without processing is accumulation without synthesis. The agent feels productive while taking notes but produces nothing for later stages.

---

## Root Causes

| Cause | Description |
|-------|-------------|
| No sorting habit | The agent does not sort notes every week |
| Sorting not scheduled | The weekly plan does not include sorting as a concrete task |
| Perfectionism about categorization | The agent puts off sorting while looking for the "perfect" category system |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Pipeline collapse** | Stages 3–5 receive no input and atrophy |
| **Capture abandonment** | The growing backlog makes the agent feel guilty, so the agent stops taking notes |
| **Knowledge loss** | Old unsorted notes lose context and become useless |
| **False productivity** | "I take lots of notes" masks the lack of output beyond note-taking |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Method | [PD.METHOD.004](../03-methods/PD.METHOD.004-tiw.md) | The sorting stage of the Thinking in Writing pipeline stalls |
| Formalization | [PD.FORM.005](../02-domain-entities/formalizations/PD.FORM.005-creative-pipeline.md) | Pipeline model that identifies where the pipeline stalls |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Backlog age check | Weekly — check for unsorted notes older than seven days |
| Sorting frequency audit | Monthly — count how many sorting sessions took place |
| Pipeline flow metric | Compare the counts of notes captured, notes sorted, and drafts produced |

