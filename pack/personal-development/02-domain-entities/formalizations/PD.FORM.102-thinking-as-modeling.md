---
created: 2026-05-17
domain: personal-development
epistemic_stage: formed
id: PD.FORM.102
related_distinctions:
- D.158
- D.159
related_failure_modes:
- PD.FAIL.070
related_forms:
- PD.FORM.097
- PD.FORM.101
related_methods:
- PD.METHOD.035
status: stable
subtype: formalization
summary: Thinking in the systems sense means building models of an object, not reciting
  facts. A model consists of concepts and relationships. The modelling techniques
  and concepts you use determine the model you build. Different modellers build different
  models of the same object.
type: domain-entity
valid_from: 2026-05-17
---

# Formalization: Thinking as Modelling

## 1. Thesis

**Thinking in the systems sense means building and rebuilding models of an object.** It does not mean memorizing facts, reciting terms, or following instructions. A model is a coherent structure of concepts and relationships. It lets you ask and answer questions about an object without having to test each question against the object itself.

Distinction D.158 captures the contrast. This formalization explains how you build a model, what shapes its content, and why the same object yields many different models.

## 2. Two inputs to a model

A model requires both inputs:

| Input | What it determines | Without it |
|------|------------|----------|
| **Concepts** | What the model consists of (nodes and node types) | The model is an unstructured set of relationships |
| **Modelling techniques** | How the concepts form a structure (edges, hierarchy, dynamics) | The model is a list of concepts with no explanatory power |

Concepts without techniques are a vocabulary. Techniques without concepts are an empty procedure. Only the combination produces a working model.

## 3. How the model depends on the modeller

**Different modellers build different models of the same object.** This is a feature of modelling, not a flaw.

Example: an early-stage startup. All three modellers consider the same physical object: the team, the product, and the market.

| Modeller | Concepts | Techniques | Model |
|---------|---------|--------|--------|
| Finance specialist | Cash flow, runway, burn rate, unit economics | Financial modelling, sensitivity analysis | "At the current burn rate, the company has 9 months of runway. If CAC rises by 30%, that drops to 5 months." |
| Marketer | PMF, ICP, CAC/LTV, retention | Segmentation, ICP fit analysis | "We do not have PMF in segment A. Retention in segment B is 40%. That is where to investigate." |
| Engineer | Architecture, technical debt, p99 latency, SLO | Architecture Review, load modelling | "The current Architecture can handle 10 times the load, but technical debt in the authentication layer prevents us from serving an enterprise customer." |

Three models of one object. **No model is inherently more correct than the others.** You get a fuller picture by **comparing models across Roles** and seeing where they intersect, not by choosing one as canonical.

**Implication for Practice**: One model is not enough when you work with a System. By design, it reflects only one set of modelling techniques and concepts. Decide explicitly **which models** describe the System and **whose perspectives** shape them.

## 4. Modelling cycle

Working with a model involves two Operations that run in opposite directions:

| Operation | Direction | Result |
|----------|-------------|-----------|
| **Conceptualization** | From specific to general: observation → concept → relationship in the model | The model grows, and its abstractions become more compact |
| **Grounding** | From general to specific: concept from the model → concrete situation → check | You check the model against the physical world and revise or confirm it |

Sound thinking requires the **full cycle**: conceptualization → grounding → conceptualization. Stopping at conceptualization is the failure mode PD.FAIL.070: you turn everything into concepts without checking anything against the world.

See PD.FORM.101 (Grounding) for grounding as an Operation and a standard in its own right.

## 5. Worldview as the main model

A **worldview** is a specific but central type of model (see PD.FORM.097). It models **how the world works** in the areas relevant to the person's activity. The same properties apply:

- A worldview draws on concepts (systems concepts, Disciplines, and methodologies) and techniques (the systems approach, Work Rhythm (ORZ), and meme removal).
- Different worldviews are different models of the same world. Compare them by asking what each person sees, not who is right.
- Test a worldview through grounding: can the person apply it in situations unlike those they learned in?

FORM.097 and FORM.102 have different scopes: FORM.097 concerns the status of a worldview as executable code and an operational model. FORM.102 concerns how modelling works in general. Building a worldview is one case of modelling.

## 6. Mastery tests

| Test | What it checks |
|------|---------------|
| **Rebuilding test** | "Explain the same situation using a different model." If the learner can switch models, they have mastered the concept as part of a modelling technique. |
| **Novel application test** | "Apply the model to a situation that is not in the textbook." If the learner succeeds, they can use the model rather than just recite it. |
| **Explanation test** | "Explain it using your own example rather than definitions." If the learner succeeds, the model is grounded (see PD.FORM.101 §3, level 4). |
| **Disagreement test** | "Where do you disagree with the author of the concept?" A reasoned disagreement shows that the learner is building their own model rather than copying someone else's. |

The Personal Development Program develops thinking as modelling through all four tests, not just the first.

## 7. Related entries

- **PD.FORM.097** — Worldview as Executable Code: a specific case of modelling that focuses on the person and the world around them.
- **PD.FORM.101** — Grounding: the second Operation in the modelling cycle. Without formalizing grounding, the cycle remains incomplete.
- **D.158** — Distinction: thinking is modelling, not memorizing facts.
- **D.159** — A physical object is not its description. A model is a description. The goal of modelling is to describe the object so you can make predictions about it and change it.
- **PD.FAIL.070** — Conceptualization Without Grounding: a modelling failure mode.
- **PD.METHOD.035** — Anchor Question "Description of What?": a Practice that brings attention back to the object.

## 8. SoTA

`current` — Basis: the Seminar on 4D Ontology on 16 May 2026, which covered 4D Ontology and the use of multiple models through the example of a finance specialist, a marketer, and an engineer. The pack author ratified this formalization on 17 May 2026.

Revision criterion: Revisit this formalization if you identify Operations on models that cannot be reduced to conceptualization and grounding, such as synthesis as a separate Operation.

