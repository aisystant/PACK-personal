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

This minimal ontology distinguishes artifacts, capabilities, procedures, interpretive frameworks, and processes that change an agent.

**Key claim**: Different agents build different “programs” (skills) from the same “source code” (description) because their “compilers” (worldviews) and “runtime environments” (contexts) differ.

## 2. Five Entities

| # | Entity | Type | Where it resides | Software analogy |
|---|--------|------|------------------|------------------|
| 1 | **Description** | Information artifact | In repositories and texts | Source code / documentation |
| 2 | **Knowledge** | Agent disposition (capability) | In the agent | — |
| 3 | **Skill** | Executable agent procedure | In the agent | Executable program |
| 4 | **Worldview** | Higher-level framework for interpretation | In the agent | Semantics + type system + build rules |
| 5 | **Learning** | Process that changes the agent | Happens to the agent | Compilation / build |

The **execution context** (body, environment, resources, and social constraints) corresponds to the “hardware / OS.”

## 3. Definitions (FPF A.7 Strict Distinction)

### 3.1. Description

An artifact in symbolic form: text, a formula, a diagram, code, or a prompt.

- **Properties**: You can copy, transfer, and read it.
- **Examples**: FPF, SPF, a pack, a guide, a code repository.
- **Important**: A description does nothing on its own. An agent uses it.

### 3.2. Knowledge as Capability

An agent's capability to achieve a result reliably, under specified conditions and at a specified level of quality.

- **Type**: A dispositional property of the agent.
- **How to verify it**: Check task performance, not the quality of the wording.
- **Example**: “Can negotiate with a conversion rate of ≥ 20% under conditions A, B, and C.”
- **Knowledge is broader than skill**: It includes models, criteria, and strategies.

### 3.3. Skill

An executable procedure within the agent: an automated sequence of operations or decisions that a situation triggers.

- **Type**: An executable procedure within the agent.
- **Distinction from knowledge**: Skill is the procedural layer. Knowledge also includes a strategic layer.
- **Example**: “Follows an interview structure, asks follow-up questions, and records signals.”

### 3.4. Worldview

A framework for interpretation and selection that determines:

- what counts as “real” and “causal” (ontological commitments)
- what counts as “evidence” (epistemic norms)
- what counts as “valuable” (objective functions or values)
- which explanations and methods are acceptable

**A worldview is not a description**. It is the “compiler” that determines how an agent turns descriptions into actions and which actions the agent considers correct.

### 3.5. Learning

A process that changes the agent by turning descriptions, practice, and feedback into capabilities and skills.

- **Type**: A process, not a system, course, or artifact.
- **Result**: Changes in capabilities and skills, and some changes in the agent's worldview.
- **Important**: Learning as a process ≠ learning as a course or program (see BoundedContext).

## 4. Three Points of Loss (Transition Failure Modes)

| Transition | What gets lost | Cause | Mitigation |
|------------|----------------|-------|------------|
| Description → Interpretation | Context and conditions for use | Agents with different worldviews interpret the same description differently | Distinctions, failure modes, glossary |
| Interpretation → Skill | The ability to carry out the procedure | Without practice, the “build” does not happen | Practice, feedback loops |
| Skill → Execution | Predictability | The environment changes the result | Testing, adaptation |

## 5. Mapping to FPF/SPF/Pack

| Architecture level | Entity type | Role |
|--------------------|-------------|------|
| FPF | Description (of meta-principles) | Most abstract rules for formalization |
| SPF | Description (of form and process) | Rules for creating packs |
| Pack | Description (of domain knowledge) | Source of truth for the domain |
| Downstream | Description (of the implementation) + execution context | Code, courses, agents |
| **Agent** | **Knowledge + skills + worldview** | Where descriptions become capabilities |

**Conclusion**: FPF, SPF, and packs are all descriptions. They contain knowledge in artifact form. But knowledge as a capability resides in the agent.

## 6. Testable Claim

> Different agents can build different “executable programs” (skills) from the same “source code” (description) because their “semantics and validation” (worldviews) and “runtime environments” (contexts) differ.

This resolves the paradox: “If knowledge cannot be expressed, why write anything?” Texts are input artifacts. Knowledge and skills result when learning “builds” them correctly.

## 7. Engineering Approach: Contracts Instead of Metaphysics

For engineering discussions, including those about AI, specify the contract:

1. **What serves as the description?** → Artifact format (pack, code, prompt)
2. **What are the semantics?** → Which distinctions apply (FPF, SPF)
3. **Which tests validate the knowledge?** → Tasks, metrics, conditions
4. **What is the learning process?** → How the description becomes a capability

This replaces the debate over whether knowledge can be expressed with testable questions.

## 8. Related Documents

- [D.013 Description vs. Knowledge](../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge)
- [D.014 Knowledge vs. Skill](../01-domain-contract/01B-distinctions.md#d014-knowledge-vs-skill)
- [D.015 Worldview vs. Description](../01-domain-contract/01B-distinctions.md#d015-worldview-vs-description)
- [PD.FAIL.007 Description Confused with Knowledge](../05-failure-modes/PD.FAIL.007-description-is-knowledge.md)
- [D.007 Method vs. Skill](../01-domain-contract/01B-distinctions.md#d007-method-vs-skill)

