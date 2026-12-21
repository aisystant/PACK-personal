---
category: distinction-confusion
created: 2025-02-04
id: PD.FAIL.006
last_updated: 2025-02-04
name: Work Product Confused with Description
related:
  applies_to:
  - PD.WP.001
  violates:
  - D.005
severity: critical
status: active
summary: '"The error of substituting a description (a narrative about the product)
  for a Work Product (an observable Artifact)"'
type: ontological
---

# [PD.FAIL.006] Work Product Confused with Description

---

## Definition

This failure mode occurs when someone treats a description, summary, or narrative about a Work Product as the Work Product itself. The agent assumes that describing the Artifact is equivalent to having it.

---

## Error Type

**Type**: `ontological` — confusing two types of entities: an Artifact and a representation of it

---

## Detection Test

**How this error appears in speech or writing:**

| Symptom | Example |
|---------|---------|
| Narrative instead of Artifact | "My Time Budget is that I work a lot and sleep very little." |
| Verbal substitution | Someone describes what the Work Product would contain but does not produce it. |
| Unverifiable claims | Someone says, "I have a Time Budget," but cannot show it. |
| Summary without source | "I spend about 40% of my time working," with no data to support the estimate. |
| Intention as Work Product | "My budget will have these categories." The budget does not yet exist. |

**Test question**: Can you show the Work Product to another person as a distinct Artifact?

---

## Why This Is an Error

| Aspect | Work Product | Description of Work Product |
|--------|--------------|----------------------------|
| **Ontological type** | Artifact | Representation |
| **Existence** | Exists independently of what people say about it | Exists as speech or text about the Work Product |
| **Verifiability** | You can inspect the Artifact itself | You can inspect the description, but it does not give you the Artifact to inspect |
| **Persistence** | Remains available after the conversation | May be lost when the conversation ends unless someone records it |
| **Precision** | Contains the actual data | May report impressions without showing the data |

A Time Budget is a structured Artifact. A sentence about time use is not a Time Budget, even if it mentions the same categories.

---

## Correct Distinction

**Reference**: [D.005 Work Product vs. Description](../01-domain-contract/01B-distinctions.md#d005-work-product-vs-description)

- **Work Product**: An observable, verifiable Artifact that exists independently of its description
- **Description**: A spoken or written account of a planned or existing Work Product

Test: Can you hand the Work Product to someone without explaining what it would contain? If you can only tell them about it, you have a description, not the Work Product.

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Phantom artifacts** | You believe the Work Product exists when it does not. |
| **Ungrounded decisions** | You make choices based on impressions rather than data. |
| **Accountability gap** | You cannot review a Work Product that does not exist. |
| **Illusion of progress** | You feel productive without producing the Work Product. |
| **Incomplete Method execution** | The Method requires an output. A description does not satisfy that Requirement. |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Work Product | [PD.WP.001](../04-work-products/PD.WP.001-time-budget.md) — Time Budget | The Artifact itself, not a description of it |
| Distinction | [D.005](../01-domain-contract/01B-distinctions.md#d005-work-product-vs-description) | The Distinction this error violates |
| Method | [PD.METHOD.001](../03-methods/PD.METHOD.001-time-accounting.md) — Time Accounting | Requires the Work Product itself, not a description |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Artifact request | "Show me your Time Budget." Check whether the person can produce it. |
| Format probe | "What format is it in?" A vague answer may indicate that the person only has a description. |
| Handoff test | Can another person use the Artifact directly? |
| Update trace | "Show me last week's version." Check whether the person can show an earlier version of the Work Product, not just describe it. |

---

## Generalization

This failure mode applies to any Work Product:

| Claimed Work Product | Description (Not the Work Product) |
|-----------------|---------------------------|
| Time Budget | "I generally work eight hours." |
| Project plan | "The plan is to finish by June." |
| Analysis | "I have thought about this a lot." |
| Strategy document | "Our strategy is growth." |
| Design | "The design is minimal." |

In each case: A sentence about the Work Product ≠ the Work Product itself.

