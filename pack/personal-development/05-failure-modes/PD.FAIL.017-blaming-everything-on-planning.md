---
category: distinction-confusion
created: 2026-02-19
id: PD.FAIL.017
last_updated: 2026-12-16
name: Blaming Everything on Planning
related:
  applies_to:
  - PD.METHOD.009
  - PD.METHOD.008
  violates:
  - PD.D.043
severity: major
status: active
summary: All execution failures are blamed on "bad planning" when the actual cause
  is poor goal-setting (strategizing) or poor task formulation (modeling)
type: methodological
---

# [PD.FAIL.017] Blaming Everything on Planning

---

## Definition

Attributing all execution failures to "bad planning" when the actual cause is poor goal-setting (strategizing) or poor task formulation (modeling). The agent treats four distinct stages—strategizing, modeling, planning, and execution—as if they were all planning. As a result, the agent repeatedly redesigns the planning system without fixing the actual problem.

---

## Error Type

**Type**: `methodological` — misidentifying which of the four stages of work organization failed

---

## Detection Test

**How this error manifests in speech or writing:**

| Symptom | Example |
|---------|---------|
| Perpetual plan redesign | "I need a better planning system" (for the fifth time) |
| Plans never work | "My plans never work out" |
| Tool switching | "Maybe if I switch from Notion to Obsidian, my planning will improve" |
| Vague tasks | The plan contains vague tasks such as "work on the project." This is a modeling problem blamed on planning. |
| Wrong goals | The agent works on the wrong things. This is a strategizing problem blamed on planning. |

**Test question**: Ask, "Is the problem choosing WHAT to do (strategizing), deciding HOW to describe the task (modeling), deciding WHEN to do it (planning), or actually DOING it (execution)?" If the agent cannot tell and defaults to "planning," this failure mode is active.

---

## Why This Is an Error

| Stage | Function | Failure Looks Like |
|-------|----------|--------------------|
| **Strategizing** | Choose WHAT to do | Work on the wrong things, no clear priorities |
| **Modeling** | Describe HOW to do the work (task formulation) | Vague tasks, unclear Work Product, missing Method |
| **Planning** | Decide WHEN to do the work (scheduling) | Scheduling conflicts, unrealistic estimates |
| **Execution** | DO the work | Procrastination, distraction, fatigue |

Planning is the most visible stage because it produces a plan that the agent can inspect. This makes it easy to blame planning for every failure. But no planning system can fix the wrong goals or poorly formulated tasks.

---

## Root Causes

| Cause | Description |
|-------|-------------|
| No distinction between the four stages | The agent treats work organization as a single stage. |
| Upstream failures are harder to see | The agent notices planning failures more readily than failures in strategizing or modeling. |
| The plan is the most visible Artifact | The agent can inspect the plan directly, but goals and models often remain implicit. |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Endless tool switching** | The agent switches planning tools without fixing the actual problem. |
| **Upstream neglect** | The agent does not improve at strategizing or modeling because it does not recognize them as separate practices. |
| **Learned helplessness** | "I am bad at planning" becomes part of the agent's self-image even though the actual Skill gap lies elsewhere. |
| **Wasted time** | The agent spends hours refining a planning system that cannot solve modeling or strategizing problems. |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Method | [PD.METHOD.009 — Planning](../03-methods/PD.METHOD.009-planning.md) | The Method the agent wrongly blames for every failure |
| Method | [PD.METHOD.008 — Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | The upstream Method where the problem often starts |
| Distinction | [PD.D.043](../01-domain-contract/01B-distinctions.md#d043-goal-setting-vs-strategizing-vs-planning-vs-execution) | The Distinction between the four stages that the agent overlooks |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Four-stage diagnosis | When the agent says "my plan failed," ask which of the four stages failed. |
| Task formulation audit | Check whether the tasks in the plan contain all six components. If not, the problem is modeling. |
| Priority check | Check whether the plan contains the right tasks. If not, the problem is strategizing. |

> 16 December 2026 — Corrected the Distinction code. The previous code, PD.D.046, refers to "transdiscipline / discipline."

