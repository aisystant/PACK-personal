---
created: 2026-02-19
epistemic_stage: formed
id: PD.FORM.010
related:
  component_of:
  - PD.METHOD.009
  uses:
  - PD.D.039
  - PD.D.040
  - PD.D.041
status: active
summary: 'Formal task classification along three binary dimensions: important vs current,
  permanent vs temporary, and planned vs urgent'
type: domain-entity
---

# Formalization: Task Classification 3x2

## 1. Definition

**Task Classification 3x2** provides a formal way to classify any task along three binary dimensions. The classification determines the task's priority, how to handle it, and where it fits in the plan.

## 2. Three dimensions

| # | Dimension | Pole A | Pole B |
|---|-----------|--------|--------|
| 1 | Significance | **Important** | **Current** |
| 2 | Duration | **Permanent** | **Temporary** |
| 3 | Source | **Planned** | **Urgent** |

## 3. Dimension descriptions

### Important vs Current (PD.D.039)

| Parameter | Important | Current |
|-----------|-----------|---------|
| **Time horizon** | Long-term impact | Short-term impact |
| **Time in the plan** | Protected morning time | Evening or remaining time |
| **Example** | Studying foundational knowledge | Paying bills |

### Permanent vs Temporary (PD.D.041)

| Parameter | Permanent | Temporary |
|-----------|-----------|-----------|
| **Pattern** | Recurs regularly | Has an end |
| **Planning** | Review the time budget only | Define the work in full |
| **Example** | Reading daily | Writing a report |

### Planned vs Urgent (PD.D.040)

| Parameter | Planned | Urgent |
|-----------|---------|--------|
| **Source** | Strategizing | External trigger |
| **Handling** | On schedule | Between sessions |
| **Example** | Working on a project | An unscheduled meeting |

## 4. Classification examples

| Task | Important/Current | Permanent/Temporary | Planned/Urgent |
|------|-------------------|---------------------|----------------|
| Studying foundational knowledge | Important | Permanent | Planned |
| An unscheduled meeting | Current | Permanent | Urgent |
| Preparing a presentation | Important | Temporary | Planned |
| An urgent bug fix | Current | Temporary | Urgent |

## 5. Prioritization rule

> Always schedule **Important + Planned** tasks in protected morning time. Handle **Urgent + Current** tasks in the remaining time or between blocks of important work.

## 6. Related documents

- [PD.METHOD.009 Planning](../../03-methods/PD.METHOD.009-planning.md)
- [Important vs Current (PD.D.039)](../../01-domain-contract/01B-distinctions.md#d039-important-vs-current-routine)
- [Planned vs Urgent (PD.D.040)](../../01-domain-contract/01B-distinctions.md#d040-planned-vs-urgent)
- [Permanent vs Temporary Tasks (PD.D.041)](../../01-domain-contract/01B-distinctions.md#d041-permanent-vs-temporary-tasks)

