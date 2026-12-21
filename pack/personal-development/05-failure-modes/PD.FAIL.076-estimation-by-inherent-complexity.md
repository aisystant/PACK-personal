---
category: distinction-confusion
created: 2026-05-20
id: PD.FAIL.076
last_updated: 2026-05-20
name: Estimation by Inherent Complexity (Broken Under Generalisation)
related:
  applies_to:
  - MIM.M.021
  - MIM.M.022
  violates: []
severity: major
status: active
summary: Failure mode from BORO Methodology.
trust: hypothesis
type: methodological
---

# [PD.FAIL.076] Estimation by Inherent Complexity (Broken Under Generalisation)

> Failure mode from BORO Methodology (Partridge, 1996 onward). Status: **hypothesis**.

---

# PD.FAIL.076: Estimation by Inherent Complexity (Broken Under Generalisation)

## Identifying sign

A manager or architect estimates project effort **directly from the complexity of the requirements**: “10 entity types at about 3 days each → 30 days.” The underlying Assumption is that requirement complexity determines System complexity, which in turn determines effort.

## When it works

In traditional approaches with little generalisation, each Requirement maps to its own piece of the implementation. A complex Requirement leads to complex code. The correlation holds.

## When it breaks

In object-oriented or domain-driven approaches that make extensive use of generalisation:
- **Compaction:** N complex requirements can share one simple pattern. 30 days → 5 days.
- **Reverse correlation:** A seemingly simple Requirement sometimes takes longer because it needs to be generalised together with other, more complex requirements. A seemingly complex Requirement can take less time because it fits an existing general pattern.
- **No linear formula:** An experienced modeller has a feel for compaction but no formula for it.

## Symptoms

- Estimates made before modelling are **consistently too high** (by a factor of 2–5) in a Domain with many similar requirements.
- Estimates made before modelling are **consistently too low** in a Domain where patterns do not overlap.
- The project manager is frustrated by the apparent unpredictability: estimates miss in both directions.

## Root cause

The inherent-complexity Assumption treats the complexity of a Requirement as independent of modelling. In the object-oriented paradigm, this does not hold: modelling **changes** complexity and often reduces it substantially.

## Countermeasures

1. **Do not give a point estimate before an initial modelling pass.** Make a quick pass over 30% of the Domain, assess the degree of compaction, and then estimate the effort.
2. **Track the actual compaction ratio** on completed projects. After 3–5 projects, you have an empirical basis for future estimates.
3. **Give a range** (low/expected/high) and state explicitly that it depends on observed compaction.
4. **Do not use function-point or story-point estimates** in a Domain where you expect extensive generalisation. These estimates rely on the inherent-complexity Assumption.

## Related entries

- [DP.M.095 Cumulative Chunking](../03-methods/DP.M.095-cumulative-chunking.md) — chunking provides intermediate points for revising the estimate
- [DP.SOTA.024 Fruitful patterns extend beyond declared scope](../06-sota/DP.SOTA.024-fruitful-patterns-scope-extension.md) — fruitful patterns can enable further compaction
- [DP.FM.010 Agent Failure Patterns Catalog](DP.FM.010-agent-failure-patterns-catalog.md) — a related class of estimation errors

## Platform example

For the first Onboarding cohort, the initial estimate was 8 hours because the team expected to run SQL manually for each of 50 users. The work took 4 hours because one batch Script replaced all 50 manual operations. The estimate based on inherent complexity was exactly twice the actual effort.

