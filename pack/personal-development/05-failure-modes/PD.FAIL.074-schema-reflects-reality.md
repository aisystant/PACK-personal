---
category: distinction-confusion
created: 2026-05-20
id: PD.FAIL.074
last_updated: 2026-05-20
name: Schema Reflects Reality Directly (False Reflection Assumption)
related:
  applies_to:
  - MIM.M.021
  - MIM.M.022
  violates: []
severity: major
status: active
summary: Failure mode from the BORO Methodology.
trust: hypothesis
type: methodological
---

# [PD.FAIL.074] Schema Reflects Reality Directly (False Reflection Assumption)

> Failure mode from the BORO Methodology (Partridge, 1996 onward). Status: **hypothesis**.

---

# PD.FAIL.074: Schema Reflects Reality Directly (False Reflection Assumption)

## Signature

A developer assumes that tables, records, and fields directly reflect real-world entities and attributes. They draw conclusions about the Domain from the current schema or, conversely, impose the schema on the Domain.

## Symptoms

- In Architecture discussions, someone argues: "The `staff` table has a `salesperson_flag` column, so Salesperson is an attribute in the Domain, not an entity."
- Two teams disagree. One models Salesperson as an entity in a separate table. The other models it as a Boolean flag in Staff. Both teams believe their schema reflects the Domain "correctly."
- Teams try to unify the model by choosing the "correct" schema instead of discussing their goals.

## Mechanism

Files, records, and fields are **operational** constructs: they reflect what we want to **do** with the data. Entities and attributes are **Domain** constructs: they describe what **exists** in reality.

BORO shows that two designs can represent the same real-world concept (Salesperson):
- As an entity in a separate table if we want to send different emails to salespeople and account managers.
- As an attribute, a Boolean flag in Staff, if we want to send the same email to all staff.

**Neither schema is the "correct" reflection of reality. They serve different purposes.**

## Diagnostic Test

Before debating "entity or attribute?":

1. Ask: "What Operations do we plan to perform?"
2. If the answer is "different Operations for different subsets," choose an entity. A separate table simplifies queries.
3. If the answer is "the same Operations, with filters for different subsets," choose an attribute. A flag simplifies queries.

Arguments about "how the Domain really works" are a warning sign: the discussion conflates the Domain model with the Operations it supports.

## Antipattern → Pattern

| Antipattern | Pattern |
|-------------|---------|
| Unify schemas based on which one "correctly reflects the Domain" | Unify schemas based on agreed Operations |
| Copy a schema from one System to another without examining their goals | Design each System's schema for its own Operations and separate its read models from its write model |
| Debate "entity vs. attribute" in a design Review | Ask "What Operations does this support?" and decide based on the answer |

## Application in the Current Platform

- **Event tables** (`subscription.contract_event`, `learning.activity_log`): Their structure reflects the needs of the Projections (`subscription_state`, `cp_assessments`), not "real events" in the Platonic sense. Multiple Projections can use different read schemas for the same write source.
- **Dual-write Migrations**: A difference between the legacy and new schemas does not prove that the new one is more correct. Evaluate each schema by the Operations it supports.
- **MCP tools**: The input and output schemas reflect the invocation Protocol, not the "true nature of the entity."

## Relation to SoTA

- **DP.SOTA.024** (BORO fundamental particles) provides the theoretical basis.
- **DDD Strategic** (SOTA.001): Bounded Contexts allow different models of the same Domain to serve different purposes. Ignoring their boundaries leads directly to this failure mode.
- **CQRS** explicitly separates read models from write models. This separation guards against the failure mode.

## Source

BORO (Chris Partridge), *Business Objects: Re-Engineering for Re-Use*, Chapter 3, §5, Salesperson/Account Manager/Staff case.

