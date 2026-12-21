---
category: distinction-confusion
created: 2026-02-10
id: PD.FAIL.007
last_updated: 2026-02-10
name: Description Confused with Knowledge
related:
  applies_to:
  - PD.FORM.004
  violates:
  - D.013
  - D.015
severity: critical
status: active
summary: '"Mistaking a description (text or document) for Knowledge (an agent''s capability
  to achieve results)"'
type: ontological
---

# [PD.FAIL.007] Description Confused with Knowledge

---

## Definition

This failure mode occurs when an agent or observer treats the existence or quality of a description (text, model, or specification) as evidence of Knowledge (the agent's capability to achieve results). They assume that reading, writing, or producing the description gives the agent the corresponding capability.

---

## Error Type

**Type**: `ontological` — confusing two different types of entities (an informational Artifact and an agent capability)

---

## Detection Test

**How this error appears in speech or writing:**

| Symptom | Example |
|---------|---------|
| Reading as knowing | "I read the Pack, so I know the Domain." |
| Text quality as competence | "The AI produced an excellent analysis, so it understands the subject." |
| Possession as capability | "We have the methodology documented, so we can do it." |
| Description as proof | "Here is the strategy document" → treated as proof of strategic capability |
| Transfer by Artifact | "Send them the specification, and they will know what to do." |

**Test question**: Can the agent demonstrate the capability by performing a task, rather than just producing or citing text?

---

## Why This Is an Error

| Aspect | Description | Knowledge |
|--------|-------------|-----------|
| **Ontological type** | Informational Artifact | Agent capability (disposition) |
| **Where it resides** | In Repositories, texts, and files | In the agent |
| **How to verify it** | Read or Review the description | Observe the agent performing a task under specified conditions |
| **Transferability** | Can be copied or sent | Requires learning |
| **What determines quality** | Clarity, structure, and completeness | Consistent results under test conditions |

The same description “compiles” into different capabilities in different agents because they interpret it through different worldviews and act in different contexts.

---

## Correct Distinction

**Reference**: [D.013 Description vs. Knowledge](../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge)

- **Description**: an Artifact expressed through signs (text, formula, diagram, or code)
- **Knowledge**: an agent's capability to achieve results reliably under given conditions

Test: Does the evidence come from task performance or from text quality? Task performance tests Knowledge. Text quality tells you about the description.

---

## Three Points of Loss

Losses occur at transitions. They are not inherent in descriptions:

| Transition | What is lost | Why |
|------------|-------------|-----|
| Description → Interpretation | Context and conditions of applicability | Agents interpret the same description differently depending on their worldviews. |
| Interpretation → Skill | The ability to carry out the procedure | Agents do not turn their interpretation into a Skill without Practice. |
| Skill → Execution | Predictability | The Environment affects the results. |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Phantom competence** | Assuming a capability exists because an Artifact exists |
| **AI substitution risk** | Treating the quality of AI-generated text as evidence of organizational capability |
| **Training-free transfer** | Expecting agents to acquire a capability from a description without learning |
| **Assessment failure** | Assessing agents by the text they produce rather than by how they perform tasks |
| **Undetected Knowledge decay** | Keeping a description even as the capability degrades, making the decline easy to miss |

**Primary AI risk**: Treating the quality of AI-generated text as evidence that the organization has acquired the capability.

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Formalization | [PD.FORM.004](../02-domain-entities/formalizations/PD.FORM.004-agent-cognitive-layers.md) | Ontology with five entities that underpins this Distinction |
| Distinction | [D.013](../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge) | Core Distinction that this failure mode violates |
| Distinction | [D.015](../01-domain-contract/01B-distinctions.md#d015-worldview-vs-description) | An agent's worldview determines how it interprets a description |
| Failure Mode | [PD.FAIL.006](PD.FAIL.006-work-product-is-description.md) | PD.FAIL.006 confuses an Artifact with a description of it; PD.FAIL.007 confuses an Artifact with a capability |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Task test | Ask the agent to demonstrate the capability. Can it perform the task, not just describe it? |
| Transfer test | After sending the description to a new agent, check whether that agent can perform the task. |
| AI output test | After AI generates text, check whether the organization can now perform the task. |
| Degradation test | If the agent has not practiced, check whether it still has the capability. |

---

## Generalization

This failure mode applies to any Domain:

| Claimed Knowledge | Evidence Confused With Knowledge |
|-------------------|----------------------------------|
| "We know systems engineering." | We have the textbook. |
| "The team understands the Architecture." | The Architecture document exists. |
| "I know how to negotiate." | I read a book on negotiation. |
| "AI knows our Domain." | AI produced coherent text about our Domain. |
| "Knowledge was transferred." | We sent the documents. |

In each case: having a description ≠ having the capability.

