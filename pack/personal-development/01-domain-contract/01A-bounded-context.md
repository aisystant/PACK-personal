# Bounded Context: Characteristics and States of Creator

---

## Domain Name

**Characteristics and States of Creator**

---

## Object of Description

**Creator** as an object of engineering description.

| Creator IS | Creator IS NOT |
|------------|----------------|
| An object of description with characteristics | A specific person |
| A bearer of measurable attributes | A learner |
| An instance of a type, like a car or a building | A person with a biography |

The Pack describes a Creator **as it would an engineering object**: in terms of characteristics, states, test methods, and assessment Work Products.

---

## Scope (What Is Included)

| Element | Description | Example |
|---------|-------------|---------|
| **Characteristics** | Stable attributes of a Creator | Agency, personality caliber |
| **States** | Temporary modes of functioning | Learner states |
| **Roles** | Positions in an activity, understood as modes of participation | Agent, analyst, Mentor Coach |
| **Indicators** | Observable signs of characteristics or states | Quantitative and qualitative indicators |
| **Assessment and test methods** | Methods for determining characteristics | Assessment methods |
| **Assessment Work Products** | Verifiable assessment results | Assessment results |
| **Failure modes** | Common errors in interpretation | Confusion patterns |
| **SoTA** | Status of claims | current/hypothesis/deprecated |

---

## Non-Goals (What Is Not Included)

| Excluded | Reason | Where It Belongs |
|----------|--------|------------------|
| Learning in the form of courses, lessons, and programs | Instructional design is downstream | Learning systems |
| Development paths | Development Trajectories are downstream | Development programs |
| Scenarios for transitions between states | Scenarios are downstream | Guides, coaching |
| Therapy and clinical practice | A different Domain | Mental health Pack |
| AI indexes as a source of truth | Embeddings ≠ Knowledge | AI implementations |
| “30-day programs” | Instructional design | Learning platforms |
| Motivational content | Downstream engagement | Content marketing |

---

## Truth Criteria

The Pack treats claims as supported if they meet the following criteria:

| Criterion | Test |
|-----------|------|
| **Observable indicators** | The characteristic has explicitly defined indicators that can be observed |
| **Verifiable Work Products** | The assessment method produces a verifiable Artifact |
| **Distinction test** | Each Distinction has a test that shows how to tell X from Y |
| **SoTA + revision criterion** | Each status has a condition for revisiting it |

**Not allowed**:
- Claims without observable indicators
- Methods without Work Products
- SoTA without a revision criterion

---

## Scope Clarification: Learning

**Learning as a process** of change in an agent is in scope for this Pack. This is a meta-concept that explains how an agent turns descriptions into capabilities through Practice and feedback. See [PD.FORM.004](../02-domain-entities/formalizations/PD.FORM.004-agent-cognitive-layers.md).

**Learning as curricula** (courses and programs) is outside the scope. It is a downstream implementation.

| In Scope | Out of Scope |
|----------|--------------|
| Learning as a process of change in an agent | Courses, lessons, programs |
| Ontology: description → Knowledge → Skill | Teaching methods |
| Transition failure modes | Learning materials |

---

## Downstream Note

A specific person's **Development Trajectories** (their plan and path through programs) are outside the scope of this Pack. The Pack does define a Development Trajectory as a path to expanding personality caliber: [PD.CHR.007](../02-domain-entities/characteristics/PD.CHR.007-personality-caliber.md) §4.

| The Pack Describes | Downstream Implementations Address |
|--------------------|------------------------------------|
| What agency is | How to develop agency |
| What states exist | How to move between states |
| Assessment methods | Assessment and development programs |
| Indicators | Progress criteria |

The Pack is the **source of truth** (what exists).
Downstream work provides the **implementation** (how to use it).

---

## Key Distinctions

The following Distinctions are critical to this Bounded Context:

| Distinction | In This Pack |
|-------------|--------------|
| Characteristic vs. State | Core distinction |
| Characteristic vs. Assessment Method | Core distinction |
| Indicator vs. Criterion | Core distinction |
| Test vs. Observation | Core distinction |
| Work Product vs. Description | [D.005](01B-distinctions.md#d005-work-product-vs-description) |
| Method vs. Tool | [D.001](01B-distinctions.md#d001-method-vs-tool) |
| Role vs. Person | [D.002](01B-distinctions.md#d002-role-vs-person) |

---

## Relationship to FPF

This Pack draws on these FPF Distinctions:

- **Object / description / carrier**: The Creator (object) ≠ the characteristic card (description)
- **Method / scenario**: Assessment methods are not step-by-step instructions
- **Knowledge / representation**: The Pack provides Knowledge; downstream implementations provide representations

---

## Version

| Attribute | Value |
|-----------|-------|
| Bounded context version | 1.0.0 |
| Created | 5 February 2025 |
| Last updated | 5 February 2025 |
| Pack ID | PD |

