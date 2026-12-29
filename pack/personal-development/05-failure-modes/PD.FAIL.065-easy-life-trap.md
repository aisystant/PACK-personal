---
category: distinction-confusion
created: 2026-03-21
id: PD.FAIL.065
last_updated: 2026-03-21
name: Easy Life Trap
related:
  applies_to:
  - PD.METHOD.008
  - PD.WP.005
  violates:
  - PD.FORM.071
severity: major
status: active
summary: '"Easy Life Trap: choosing convenience now at the cost of greater difficulty
  later. Ease ≠ absence of problems; ease = clarity about what to do."'
---

# [PD.FAIL.065] Easy Life Trap

## Definition

The agent repeatedly takes the easy path now, letting problems build up over time. The agent mistakes ease for the absence of problems, but real ease comes from knowing what to do. Choosing convenience *now* costs more than doing what it takes to succeed *later*.

## Error Type

**Type**: `distinction-confusion` -- confusing short-term comfort with long-term simplicity

## Observable Symptoms

- [ ] Putting off unpleasant but important tasks in favor of urgent, easy ones
- [ ] Rationalizing: "I will clear my routine tasks first, then focus on development."
- [ ] Facing the same unresolved problems month after month
- [ ] Letting technical debt or personal obligations pile up while appearing busy

## Root Causes

| Cause | Description |
|---------|----------|
| Hyperbolic discounting | Future losses feel less burdensome than present discomfort. |
| No strategy | Without a clear priority, the agent has no criterion for rejecting the easy option. |
| Marathoner mode | The agent sees development as a sacrifice (PD.FORM.071) and the easy path as "well-earned rest." |

## Consequences

- Stagnation despite the appearance of progress
- A growing backlog of unresolved dissatisfactions (PD.WP.005, Dissatisfaction List)
- Missed opportunities that require advance preparation

## Detection Methods

| Method | When to apply |
|-------|----------------|
| Weekly review: "What did I choose NOT to do, and why?" | Day Close / Week Close |
| Compare the plan with what actually happened: what share of the important but unpleasant tasks did you put off? | Week Close |

## Correction

Distinction: ease is not the absence of problems. It comes from knowing what to do and why. When you know both, even a difficult action can feel easy. When you do not, even a simple action can feel hard to start.

## Related Items

| Type | Document | Relationship |
|-----|----------|-------|
| Formalization | [PD.FORM.071](../02-domain-entities/formalizations/PD.FORM.071-marathoner-vs-sprinter.md) | Marathoner mode makes this trap more likely. |
| Failure Mode | [PD.FAIL.044](./PD.FAIL.044-development-as-sacrifice-framing.md) | Development-as-Sacrifice Framing is the belief behind the trap. |
| Failure Mode | [PD.FAIL.018](./PD.FAIL.018-urgent-displaces-important.md) | Too Much Urgent Displacing Important is how the trap plays out. |
| Method | [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md) | Strategizing helps counter the trap. |

---

*Pack: PD | Kind: FM | SPF.SPEC.001 compliant*

