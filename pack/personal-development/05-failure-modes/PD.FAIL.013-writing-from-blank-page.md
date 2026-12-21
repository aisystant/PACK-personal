---
category: method-failure
created: 2026-02-19
id: PD.FAIL.013
last_updated: 2026-02-19
name: Writing from Blank Page
related:
  applies_to:
  - PD.METHOD.004
  - PD.FORM.005
  violates: []
severity: major
status: active
summary: Attempting to write a draft or publication without first collecting notes,
  skipping stages of the Creative Pipeline
type: methodological
---

# [PD.FAIL.013] Writing from Blank Page

---

## Definition

This error occurs when an agent tries to write a draft or publication without first collecting notes. The agent faces a blank page because they skip the earlier stages of the Creative Pipeline: reading, taking notes, and sorting them. This can lead to burnout, superficial content, and a breakdown of the pipeline.

---

## Error Type

**Type**: `methodological` — skipping prerequisite stages of the Creative Pipeline

---

## Detection Test

**How this error shows up in speech or writing:**

| Symptom | Example |
|---------|---------|
| Blank page paralysis | "I sat down to write but could not start." |
| Writer's block | "I do not know what to write about." |
| Shallow output | The content lacks depth and reads like a surface-level opinion. |
| No source material | "I need to do research before I can write." (during drafting) |
| Deadline panic | "The deadline is tomorrow, and I have not started." |

**Test question**: Does the agent write from notes they have already collected or start from a blank page? The agent makes this error if they open an empty document and try to write from memory alone.

---

## Why This Is an Error

| Pipeline Stage | Input | Output |
|---------------|-------|--------|
| 1. Reading | Strategic reading list | Notes and highlights |
| 2. Note-taking | Reading highlights | Raw notes |
| 3. Note-sorting | Raw notes | Notes grouped by topic |
| 4. Drafting | **Sorted notes** | Draft |
| 5. Publishing | Edited draft | Publication |

Writing from a blank page means starting stage 4 without the output from stages 1–3. With no notes to synthesize, the agent must generate content from scratch. This takes much more effort and produces worse results.

---

## Root Causes

| Cause | Description |
|-------|-------------|
| No accumulated notes | The agent reads without taking notes. |
| Skipped pipeline stages | The agent skips stages 1–3 or does not keep their outputs. |
| Deadline pressure | An external deadline pushes the agent to start drafting too early. |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Burnout** | Repeatedly facing a blank page makes the agent want to avoid writing. |
| **Superficial content** | Without accumulated notes, the content lacks depth and evidence. |
| **Pipeline collapse** | The agent concludes, "I cannot write," even though the problem starts earlier in the pipeline. |
| **Wasted time** | The agent spends hours staring at a blank page instead of minutes assembling notes. |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Method | [PD.METHOD.004](../03-methods/PD.METHOD.004-tiw.md) | The agent bypasses the pipeline of Thinking in Writing. |
| Formalization | [PD.FORM.005](../02-domain-entities/formalizations/PD.FORM.005-creative-pipeline.md) | Describes the Creative Pipeline stages the agent skips. |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Source material check | Before writing: Does the agent have sorted notes on this topic? |
| Pipeline stage audit | When the agent reports difficulty writing: Which stages did the agent complete? |
| Output quality review | When the content seems shallow: Did the agent assemble it from notes or generate it from scratch? |

