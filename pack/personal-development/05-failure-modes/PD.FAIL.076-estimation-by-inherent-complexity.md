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

> Failure mode drawn from BORO Methodology (Partridge, 1996 onward). Status: **hypothesis**.

---

# PD.FAIL.076: Estimating effort from the "inherent complexity" of requirements

## Identifying sign

A manager or architect estimates project effort **directly from the complexity of the requirements**: "10 entity types at about 3 days each → 30 days." The assumption is that requirement complexity tracks system complexity, which in turn tracks effort.

## When it works

In traditional approaches that make little use of generalisation, each requirement maps to a separate piece of the implementation. A complex requirement leads to complex code. The correlation holds.

## When it breaks

In object-oriented or domain-driven approaches that make heavy use of generalisation:
- **Compaction:** A single simple pattern can cover N complex requirements. 30 days → 5 days.
- **Reverse correlation:** A seemingly simple requirement sometimes takes longer because it must be combined with other complex requirements. A seemingly complex requirement can take less time because it fits an existing general pattern.
- **No linear formula:** An experienced modeller has a feel for compaction but has no formula for it.

## Symptoms

- Estimates made before modelling **systematically overestimate effort** (by a factor of 2–5) in a domain with many similar requirements.
- Estimates made before modelling **systematically underestimate effort** in a domain where patterns do not overlap.
- The project manager complains about "unpredictability": estimates miss in both directions.

## Root cause

The inherent-complexity assumption says that a requirement's complexity does not depend on the modelling process. In the object-oriented paradigm, this assumption fails: modelling itself **changes** complexity and often reduces it substantially.

## Countermeasures

1. **Do not give a point estimate before an initial modelling pass.** First, model about 30% of the domain. Check how much compaction occurs, then give an estimate.
2. **Track the actual compaction ratio** on completed projects. After 3–5 projects, you have an empirical basis for estimates.
3. **Give a range** (low/expected/high) and state explicitly that it depends on observed compaction.
4. **Do not use function-point or story-point estimates** for domains where you expect extensive generalisation. These estimates rely on the inherent-complexity assumption.

## Related entries

- [DP.M.095 Cumulative Chunking](../03-methods/DP.M.095-cumulative-chunking.md) — chunking provides intermediate points for revising estimates
- [DP.SOTA.024 Fruitful patterns extend beyond declared scope](../06-sota/DP.SOTA.024-fruitful-patterns-scope-extension.md) — fruitful patterns can lead to further compaction
- [DP.FM.010 Agent Failure Patterns Catalog](DP.FM.010-agent-failure-patterns-catalog.md) — a related class of estimation errors

## Platform example

The initial estimate for first-cohort onboarding was 8 hours, based on running SQL manually for each of 50 users. The work took 4 hours because one bulk script replaced 50 manual operations with one. The estimate based on inherent complexity was exactly twice the actual effort.

