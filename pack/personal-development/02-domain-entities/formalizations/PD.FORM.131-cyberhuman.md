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
summary: The cyberhuman is a modular system made up of a biological body and an exobody.
  Development uses the operational projection "biological body ↔ IWE".
type: domain-entity
updated: 2026-08-25
---

# Formalization: Cyberhuman

## 1. Definition

A cyberhuman is an agent that integrates biological and technological resources (exobody, exocortex, and AI) to act toward a goal. Synonym: cyberperson. ≠ digital twin, ≠ avatar. Parent concept: U.System.

[PD.FORM.018](./PD.FORM.018-agent-model.md) defines the cyberhuman's boundary by dividing it into two modules:

1. **Biological body**: the biological substrate and the information it carries, including mastery and worldview.
2. **Exobody**: the technological substrates and the programs, models, notes, and other descriptions they contain.

The organism, personality, exoorganism, and exopersonality form a separate functional decomposition. Do not confuse them with these modules. IWE is a specific subsystem of the exobody that performs some of the exopersonality's functions. It is not the entire technological module.

For learning and development, use the narrower operational projection "biological body ↔ IWE". The link between them is not a third module. It is a relation that describes their interfaces, how they divide functions, how they verify results, and what they can do together.

## 2. Unit of Learning and Development

According to [PD.FORM.004](./PD.FORM.004-agent-cognitive-layers.md), learning is a process that changes the agent. The agent's boundary therefore determines which system to check for change. If a program or work session changes only the biological module, the biological human is the unit of learning and development. If the result depends on a persistent IWE configuration and on the person's ability to work with it, the unit is the cyberhuman's operational projection "biological body ↔ IWE".

This does not rule out development of the biological human. It counts as one observable change in the operational projection, alongside changes in IWE and in how well the two work together. Consider other parts of the exobody only when the task under review involves them.

## 3. Input → Action → Output

Represent the cyberhuman's state at a given time as:

```text
CH_IWE(t) = <Bio(t), IWE(t), R_Bio↔IWE(t)>
```

This is the operational projection, not a full decomposition of the cyberhuman. `Bio` is the state of the biological body relevant to the activity under consideration. `IWE` is the state of the specific subsystem of the exobody. `R_Bio↔IWE` is the relation between them, not a separate physical module.

| Element | Content |
|---|---|
| **Input** | New descriptions and information; current project status; personal context; constraints and quality criteria |
| **Action** | The person and IWE work together to interpret information, build models, make decisions, act in the project, verify results, and retain useful changes |
| **Output** | A change in the biological module; a persistent change in IWE; a change in the relation and in what the two can do together; a work product or another observable change in the external world |

The input contains **descriptions and information**, not ready-made knowledge. According to [D.013](../../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge), knowledge is the agent's capability to reliably produce a result. The agent demonstrates it by acting in a task.

The full state change is:

```text
ΔCH_IWE = <ΔBio, ΔIWE, ΔR_Bio↔IWE>
```

The work product is not another component of `CH`. It exists in the external world as an observable result of the action and serves as one piece of evidence of the system's new capability.

## 4. Four Observable Results

| Result | What changes | Observable sign |
|---|---|---|
| **Change in the biological module** | Worldview, criteria, mastery, or a consistent way of acting | The person explains the solution in their own words, reproduces it, and applies it in a different situation |
| **Persistent change in IWE** | A rule, model, data, role, tool, or configuration | The change persists after the conversation ends. The person can find it again and use it in another session |
| **Change in the link** | How the person and IWE divide functions and what they can do together | The system solves a class of tasks it could not solve before, and the person can formulate the task and verify the result |
| **Work product** | The project or the external world | A verifiable artifact exists, or the project shows an observable change in state |

## 5. Testing What the Evidence Supports

| Observation | What the evidence supports |
|---|---|
| The only result is an AI response or a work product | This shows that work took place, not that the cyberhuman developed |
| The biological module changes, but IWE stays the same | This shows development of the biological human |
| Only IWE changes, and no one verifies a new joint capability | This shows a change in the tool or its configuration |
| Both the biological module and IWE change, but no one tests them on a joint task | The link may have changed, but the evidence does not yet confirm it |
| Both the biological module and IWE change, and a task confirms a new joint capability | This shows development of the cyberhuman's operational projection |

The strength of the claim depends on the changes you can observe. A file does not prove that the person changed. Feeling that you understand does not prove a new capability. One successful answer does not prove a persistent change in IWE.

### Order for Reporting a Development Outcome

A hypothesis based on one case: report the results from the outside in.

1. Result in the world — an observable change outside the person and their environment.
2. The team or enterprise works differently — the project change that produced or enabled that result.
3. The link between the person and the AI environment — a new joint capability and a persistent change in the environment.
4. The person — a change in worldview, criteria, or mastery.

The first item does not replace the others. A product without a change in the link shows work, not development. Replace descriptive labels with observable changes by asking "What can you show?" (PD.METHOD.035).

Revisit this hypothesis if later assessment presentations, comparing accounts that follow this order with those that do not, show that the order does not help verify signs of development.

## 6. Epistemic Status

The model is at the `forming` stage. It combines the agent model, the description of how the agent functions, and the "Pilot + Machine" model to define an operational boundary for development. Revisit the model if observations show that changes in the relation `R_Bio↔IWE` are indistinguishable from changes in the biological module and IWE, or that the proposed indicators do not predict reproducible results on new tasks.

## 7. Related Documents

- [ontology.md](../../../../ontology.md)
- [PD.FORM.004 — Agent Cognitive Layers](./PD.FORM.004-agent-cognitive-layers.md)
- [PD.FORM.018 — Agent Model](./PD.FORM.018-agent-model.md)
- [PD.FORM.054 — Agent Functioning Schema](./PD.FORM.054-agent-functioning-schema.md)
- [PD.FORM.088 — Human Potential and the "Human + IWE" Model](./PD.FORM.088-human-potential.md)
- [PD.FORM.089 — Learner RCS](./PD.FORM.089-learner-rcs.md)
- [PD.ARCH.001 — Creator's Transparent Box](../architecture/PD.ARCH.001-transparent-box.md)
- [D.013 — Description ≠ Knowledge](../../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge)
- [D.180 — Two-Component Race Car](../../01-domain-contract/01B-distinctions.md#d180-bolid-two-components)

