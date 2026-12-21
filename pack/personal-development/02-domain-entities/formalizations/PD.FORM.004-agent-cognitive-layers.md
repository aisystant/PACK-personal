---
created: 2026-02-10
epistemic_stage: hypothesis
fpf_patterns:
- A.7 Strict Distinction
- C.2 KD-CAL
- C.2.1 U.Episteme
id: PD.FORM.004
related:
  uses:
  - PD.FORM.003
status: active
subtype: formalization
summary: 'An ontology of five agent entities: description, knowledge, skill, worldview,
  and learning as a process'
trust:
  F: 3
  G: domain
  R: 0.6
type: domain-entity
---

# Five-Entity Agent Ontology (Agent Cognitive Layers)

## 1. Concept

This minimal ontology distinguishes Artifacts, capabilities, procedures, interpretive frameworks, and processes that change an agent.

**Key claim**: Different agents build different “programs” (Skills) from the same “source” (Description) because their “compilers” (Worldviews) and “runtime Environments” (contexts) differ.

## 2. Five Entities

| # | Entity | Type | Where It Exists | Software Analogy |
|---|--------|------|-----------------|------------------|
| 1 | **Description** | Information Artifact | In Repositories and texts | Source code / documentation |
| 2 | **Knowledge** | Agent disposition (capability) | In the agent | — |
| 3 | **Skill** | Executable procedure | In the agent | Executable program |
| 4 | **Worldview** | Framework that governs interpretation | In the agent | Semantics + type system + build rules |
| 5 | **Learning** | Process that changes the agent | Happens to the agent | Compilation / build |

The **Execution Context** (body, Environment, resources, and social Constraints) corresponds to the “hardware / operating system.”

## 3. Definitions (FPF A.7 Strict Distinction)

### 3.1. Description

An Artifact in symbolic form: text, a formula, a diagram, code, or a Prompt.

- **Properties**: easy to copy, transfer, and read
- **Examples**: FPF, SPF, a Pack, an instructional guide, a code Repository
- **Important**: A Description does nothing on its own. An agent uses it.

### 3.2. Knowledge (Knowledge as Capability)

An agent’s ability to achieve a result reliably under specified conditions and at a specified level of quality.

- **Type**: dispositional property of the agent
- **How to test it**: Assess task performance, not how well the agent describes what it does.
- **Example**: “The agent can negotiate with a conversion rate of ≥ 20% under conditions A, B, and C.”
- **Knowledge is broader than Skill**: It includes models, criteria, and strategies.

### 3.3. Skill

An executable procedure within the agent: an automated sequence of Operations or decisions that a situation triggers.

- **Type**: internal executable procedure
- **Distinction from Knowledge**: Skill is the procedural layer. Knowledge also includes a strategic layer.
- **Example**: “The agent follows a structured interview format, asks clarifying questions, and records signals.”

### 3.4. Worldview

A framework for interpretation and selection that determines:

- what counts as “real” and “causal” (ontological commitments)
- what counts as “evidence” (epistemic norms)
- what counts as “valuable” (objective functions or values)
- which explanations and Methods are acceptable

**A Worldview is not a Description**. It is the “compiler” that determines how the agent turns Descriptions into actions and which actions it considers correct.

### 3.5. Learning

A process that changes the agent by turning Descriptions, Practice, and feedback into capabilities and Skills.

- **Type**: process, not a System, course, or Artifact
- **Result**: changes in capabilities and Skills, and in some aspects of the agent’s Worldview
- **Important**: Learning as a process ≠ learning as a course or program (see the Bounded Context).

## 4. Three Points of Loss (Transition Failure Modes)

| Transition | What Is Lost | Cause | Mitigation |
|------------|--------------|-------|------------|
| Description → Interpretation | Context and conditions for use | Agents with different Worldviews interpret the same Description differently. | Distinctions, failure modes, glossary |
| Interpretation → Skill | Ability to execute the procedure | Without Practice, the agent cannot turn an interpretation into a Skill. | Practice, feedback loops |
| Skill → Execution | Predictability | The Environment changes the outcome. | Testing, adaptation |

## 5. Mapping to FPF/SPF/Pack

| Architecture Layer | Entity Type | Role |
|--------------------|-------------|------|
| FPF | Description (of meta-principles) | The most abstract rules for formalization |
| SPF | Description (of form and process) | Rules for creating Packs |
| Pack | Description (of Domain Knowledge) | Source of truth for the Domain |
| Downstream | Description (of the implementation) + Execution Context | Code, courses, agents |
| **Agent** | **Knowledge + Skills + Worldview** | Where Descriptions become capabilities |

**Conclusion**: FPF, SPF, and Packs are all Descriptions. They contain Knowledge in Artifact form, but Knowledge as a capability resides in the agent.

## 6. Testable Claim

> Different agents can build different “executable programs” (Skills) from the same “source” (Description) because their “semantics and validation rules” (Worldviews) and “runtime Environments” (contexts) differ.

This resolves the paradox: “If we cannot express Knowledge in words, why write anything?” Texts are input Artifacts. Knowledge and Skills result from a successful “build” through Learning.

## 7. Engineering Approach: Contracts Instead of Metaphysics

For engineering discussions, including those about AI, specify the contract:

1. **What counts as a Description?** → the Artifact format (Pack, code, Prompt)
2. **What are the semantics?** → which Distinctions apply (FPF, SPF)
3. **Which tests validate Knowledge?** → tasks, metrics, and conditions
4. **What is the Learning process?** → how the Description becomes a capability

This replaces a debate about whether Knowledge can be expressed with questions you can test.

## 8. Related Documents

- [D.013 Description vs. Knowledge](../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge)
- [D.014 Knowledge vs. Skill](../01-domain-contract/01B-distinctions.md#d014-knowledge-vs-skill)
- [D.015 Worldview vs. Description](../01-domain-contract/01B-distinctions.md#d015-worldview-vs-description)
- [PD.FAIL.007 Description Confused with Knowledge](../05-failure-modes/PD.FAIL.007-description-is-knowledge.md)
- [D.007 Method vs. Skill](../01-domain-contract/01B-distinctions.md#d007-method-vs-skill)

