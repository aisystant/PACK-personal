---
created: 2026-02-19
epistemic_stage: formed
id: PD.FORM.042
last_updated: 2026-02-20
related:
  distinction:
  - PD.D.013
  - PD.D.015
  failure_mode:
  - PD.FAIL.007
  uses:
  - PD.FORM.004
  - PD.FORM.022
  - PD.METHOD.004
status: active
subtype: formalization
summary: 'Compilation as Neural Route Building: Knowledge = new connection, repetition
  = strengthening, compilation = weight restructuring, worldview = optimized routing.
  Three directions: compilation (Knowledge → worldview), decompilation (worldview
  → Knowledge), and discovery (worldview → new Knowledge)'
type: domain-entity
---

# Formalization: Compilation as Neural Route Building

## 1. Definition

Knowledge compilation turns declarative Knowledge (descriptions and Artifacts) into procedural Knowledge (worldview and Skills) embedded in an agent. The reverse process, decompilation, extracts tacit Knowledge from the agent's worldview into a form that others can use (descriptions).

Computer science analogy: a description (Pack) is the source code, the worldview is the compiled program, and learning is the compiler.

## 2. Three Directions

| Direction | From → To | Mechanism | Losses / Distinctive Features | Example |
|-----------|-----------|-----------|-------------------------------|---------|
| **Compilation** | Description → Worldview | Learning, Practice, internalization | The agent adds its own context, so the result is unique | A student studies a Pack, practices, and starts to “see” solutions |
| **Decompilation** | Worldview → Description | Reflection, formalization, extraction | The description loses embodied, contextual, and somatic Knowledge | An expert writes a book; the Knowledge Extractor extracts patterns |
| **Discovery** | Worldview → **New** Knowledge | Compiled Experience yields an insight, which the agent then decompiles into a description | The agent generates new categories of thought rather than extracting existing ones | Mendeleev saw the periodic table; AlphaFold found protein structures (recombination) |

Decompilation is always **lossy** (Polanyi, 1966: “we know more than we can tell”). Discovery goes in the other direction: the worldview first generates a new way of seeing, and the agent then decompiles it into a description that others can use. AI can **recombine** existing Knowledge by finding unexpected connections in data. Whether it can **generate** new categories of thought remains an open question (Q.009 in Strategy.md).

## 3. Neural-Level Correspondences

| Cognitive Level | Neural Mechanism | Current Evidence |
|-----------------|------------------|------------------|
| Knowledge | Activation of a new neural connection | Nelli et al. (2023, Neuron): Humans can reorganize neural codes from a few examples |
| Repetition | Hebbian strengthening of a synapse | Neuroscience & Biobehavioral Reviews (2024): Synaptic plasticity explains the effects of spacing, novelty, and prior Knowledge |
| Compilation | Restructuring of synaptic weights (frequent use → automatic execution) | Anderson's ACT-R (1993, 2004): declarative → knowledge compilation → procedural |
| Worldview | Optimized signal routing that works under uncertainty | Nature (2025): The brain reuses cognitive “building blocks” and recombines them into new patterns |
| Thinking in Writing | Active signal strengthening and creation of neural routes | — |

## 4. ACT-R Model: Three Stages of Compilation (Anderson, 1983, 1993, 2004)

| Stage | Characteristics | Memory Type | Analogy |
|-------|-----------------|-------------|---------|
| **Declarative** | The agent holds instructions in working Memory and performs the steps in sequence | Declarative | Interpreter (slow but flexible) |
| **Knowledge compilation** | Composition + proceduralization | Transitional | JIT compilation |
| **Procedural** | The agent acts automatically without consulting declarative Memory | Procedural | Compiled program (fast but less flexible) |

Compilation uses two mechanisms: **composition** (several rules → one rule) and **procedural strengthening** (strengthening through repetition).

## 5. SECI Model (Nonaka & Takeuchi, 1995): Mapping

| SECI Mode | From → To | In Compilation Terms |
|-----------|-----------|----------------------|
| Socialization | Tacit → Tacit | People pass on elements of their worldview by working together, without descriptions |
| **Externalization** | **Tacit → Explicit** | **Decompilation: worldview → Pack** |
| Combination | Explicit → Explicit | Organizing Knowledge within a Pack |
| **Internalization** | **Explicit → Tacit** | **Compilation: Pack → worldview** |

## 6. Dreyfus Model: Stages of Compilation (Dreyfus & Dreyfus, 1986)

| Stage | Type of Knowledge | Degree of Compilation |
|-------|-------------------|-----------------------|
| Novice | Uses only explicit Knowledge and follows rules | 0% — reads the Pack |
| Advanced Beginner | Recognizes situations through Experience | ~20% |
| Competent | Chooses a plan and sets priorities | ~50% — partially compiled |
| Proficient | Grasps the situation intuitively | ~80% |
| Expert | “Sees” the right action without deliberate Reflection | ~100% — fully compiled |

The key point: the transition from Competent to Expert is a **qualitative transformation**, not simply an increase in Knowledge.

## 7. Compilation in Humans and LLMs

| Aspect | Humans | LLMs |
|--------|--------|------|
| Tacit Knowledge | Three forms: codifiable Knowledge, nuance, and **embodied** Knowledge | Two forms, with no embodied Knowledge (Lu, 2025) |
| Knowledge assembly | Few-shot reorganization (Nelli et al., 2023) | Cannot reorganize from a few examples without special modifications |
| Metacognition | Asymmetric (Steyvers & Peters, 2025) | Limited and symmetric |
| Compilation | Ongoing shift from declarative to procedural Knowledge | Parametric Knowledge stays fixed after training |
| Decompilation | Partial (Polanyi: we know more than we can tell) | LLMs are starting to help extract tacit Knowledge (Industry 5.0, 2024) |

## 8. Key Observation

Without writing, signals remain weak, and the brain may prune the corresponding connections. Thinking in Writing does more than “record thoughts”: it actively builds neural routes.

## 9. Implications for the Platform

| Component | Role in the Compilation Model |
|-----------|-------------------------------|
| **Pack** | Source code: Knowledge in a form that others can use |
| **Bot (Feed)** | Compiler: delivers Pack excerpts in the right order for the learner's context |
| **Digital Twin** | Shows what the learner has and has not compiled |
| **Evaluator (I8)** | Checks compilation quality using Bloom's Taxonomy: Can the learner remember, apply, or create? |
| **Knowledge Extractor** | Decompiler: extracts Knowledge from an expert's worldview in a form that others can use |

## 10. Bibliography (Current Sources)

- Anderson, J.R. et al. (2004). An Integrated Theory of the Mind. *Psychological Review*, 111(4)
- Dell'Acqua, F. et al. (2023). Navigating the Jagged Technological Frontier. *HBS Working Paper 24-013*
- Dreyfus, H.L., Dreyfus, S.E. (1986). *Mind over Machine*. Free Press
- Lu, J. (2025). Tacit Knowledge in Large Language Models. *Review of Austrian Economics*
- Messeri, L. & Crockett, M.J. (2024). AI and illusions of understanding. *Nature*, 627, 49-58
- Nelli, S. et al. (2023). Neural knowledge assembly in humans and neural networks. *Neuron*, 111(10)
- Nonaka, I. & Takeuchi, H. (1995). *The Knowledge-Creating Company*. Oxford University Press
- Polanyi, M. (1966). *The Tacit Dimension*. Doubleday
- Steyvers, M. & Peters, M.A.K. (2025). Metacognition and Uncertainty Communication. *Current Directions in Psychological Science*

## 11. Related Documents

- [PD.FORM.004](./PD.FORM.004-agent-cognitive-layers.md) — Agent Cognitive Layers
- [PD.FORM.022](./PD.FORM.022-worldview-structure.md) — Worldview Structure
- [PD.METHOD.004](../../03-methods/PD.METHOD.004-thinking-in-writing.md) — Thinking in Writing
- [D.013 Description vs. Knowledge](../../01-domain-contract/01B-distinctions.md#d013-description-vs-knowledge)
- [D.015 Worldview vs. Description](../../01-domain-contract/01B-distinctions.md#d015-worldview-vs-description)
- [PD.FAIL.007 Description Confused with Knowledge](../../05-failure-modes/PD.FAIL.007-description-is-knowledge.md)

