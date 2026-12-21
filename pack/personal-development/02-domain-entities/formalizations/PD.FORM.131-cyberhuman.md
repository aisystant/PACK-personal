---
created: 2026-05-19
epistemic_stage: forming
id: PD.FORM.131
related:
  see_also:
  - PD.FORM.089
  - PD.ARCH.001
  uses:
  - PD.FORM.004
  - PD.FORM.018
  - PD.FORM.054
  - PD.FORM.088
  - PD.D.013
status: draft
subtype: formalization
summary: The Cyberhuman is a modular system made up of a biological body and an exobody.
  Development uses the operational projection “biological body ↔ IWE.”
type: domain-entity
updated: 2026-08-25
---

# Formalization: Cyberhuman

## 1. Definition

A Cyberhuman is an agent that integrates biological and technological resources (exobody, exocortex, AI) to act toward a goal. Synonym: Cyberpersonality. ≠ digital twin, ≠ avatar. Parent concept: U.System.

Following [PD.FORM.018](./PD.FORM.018-agent-model.md), the modular decomposition defines the Cyberhuman’s boundary:

1. **Biological body**: the biological substrate and the information it contains, including mastery and worldview.
2. **Exobody**: the technological substrates and the programs, models, notes, and other descriptions they contain.

Organism, Personality, Exoorganism, and Exopersonality belong to a separate functional decomposition. Do not conflate them with these modules. IWE is a designated subsystem of the exobody that performs some Exopersonality functions. It is not the entire technological module.

Learning and development use the narrower operational projection “biological body ↔ IWE.” The link between them is not a third module. It is a relation that describes their interfaces, how they divide functions, how they verify results, and what they can do together.

## 2. Unit of Learning and Development

In [PD.FORM.004](./PD.FORM.004-agent-cognitive-layers.md), learning is a process that changes the agent. The agent’s boundary therefore determines which system you check for change. If a program or work session changes only the biological module, the biological human is the unit of learning and development. If the result depends on a persistent IWE configuration and on the person’s ability to work with it, the unit is the Cyberhuman’s operational projection “biological body ↔ IWE.”

The biological human still develops. That development is one observable change in the operational projection, alongside changes in IWE and in how well the two work together. Consider other parts of the exobody only when the task under verification uses them.

## 3. Input → Action → Output

Represent the Cyberhuman’s state at a given time as:

```text
CH_IWE(t) = <Bio(t), IWE(t), R_Bio↔IWE(t)>
```

This is the operational projection, not the full decomposition of the Cyberhuman. `Bio` is the state of the biological body relevant to the activity. `IWE` is the state of the designated exobody subsystem. `R_Bio↔IWE` is the relation between them, not a separate physical module.

| Element | Content |
|---|---|
| **Input** | New descriptions and information; current project status; personal context; constraints and quality criteria |
| **Action** | The person and IWE work together to interpret information, build models, make decisions, act on the project, verify results, and retain useful changes |
| **Output** | A change in the biological module; a persistent change in IWE; a change in their relation and joint capability; a Work Product or another observable change in the external world |

The input contains **descriptions and information**, not ready-made knowledge. In [D.013](../../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge), knowledge is the agent’s ability to reliably produce a result. The agent demonstrates this ability by acting on a task.

The full state delta is:

```text
ΔCH_IWE = <ΔBio, ΔIWE, ΔR_Bio↔IWE>
```

The Work Product is not another component of `CH`. It exists in the external world as an observable result of the action and provides one piece of evidence of the system’s new capability.

## 4. Four Observable Outcomes

| Outcome | What changes | Observable evidence |
|---|---|---|
| **Change in the biological module** | Worldview, criteria, mastery, or a consistent way of acting | The person explains the solution in their own words, reproduces it, and applies it in a different situation |
| **Persistent change in IWE** | A rule, model, data, role, tool, or configuration | The change persists after the conversation ends and can be found and used again in another session |
| **Change in the link** | The division of functions and the joint capability of the person and IWE | The system solves a class of tasks it could not solve before, and the person can formulate the task and verify the result |
| **Work Product** | The project or the external world | A verifiable artifact exists, or the project state changes in an observable way |

## 5. Test the Limits of the Claim

| Observation | What the evidence supports |
|---|---|
| The only result is an AI response or a Work Product | The result shows that work took place, not that the Cyberhuman developed |
| The biological module changes, but IWE stays the same | The biological human develops |
| Only IWE changes, and no task tests a new joint capability | The tool or its configuration changes |
| Both the biological module and IWE change, but no task tests their joint capability | The link may change, but the evidence does not confirm it |
| Both the biological module and IWE change, and a task confirms a new joint capability | The Cyberhuman’s operational projection develops |

The observable changes limit the strength of the claim. A file does not prove that the person changes. A feeling of understanding does not prove a new capability. One successful response does not prove a persistent change in IWE.

## 6. Epistemic Status

The model is at the `forming` stage. It combines the Agent Model, the Agent Functioning Schema, and the “Pilot + Machine” model to define the operational boundary for development. Revise the model if observations show that you cannot distinguish changes in `R_Bio↔IWE` from changes in the biological module and IWE, or that the proposed indicators do not predict reproducible results on new tasks.

## 7. Related Documents

- [ontology.md](../../../../ontology.md)
- [PD.FORM.004 — Agent Cognitive Layers](./PD.FORM.004-agent-cognitive-layers.md)
- [PD.FORM.018 — Agent Model](./PD.FORM.018-agent-model.md)
- [PD.FORM.054 — Agent Functioning Schema](./PD.FORM.054-agent-functioning-schema.md)
- [PD.FORM.088 — Human Potential and the “Human + IWE” Model](./PD.FORM.088-human-potential.md)
- [PD.FORM.089 — Learner RCS](./PD.FORM.089-learner-rcs.md)
- [PD.ARCH.001 — Creator’s Transparent Box](../architecture/PD.ARCH.001-transparent-box.md)
- [D.013 — Description ≠ Knowledge](../../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge)
- [D.180 — Two-Component Race Car](../../01-domain-contract/01B-distinctions.md#d180-bolid-two-components)

