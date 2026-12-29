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
summary: '"Compilation as neural route building: knowledge is a new connection, repetition
  strengthens it, compilation restructures weights, and worldview provides optimized
  routing. Three directions: compilation (knowledge → worldview), decompilation (worldview
  → knowledge), and discovery (worldview → new knowledge)."'
type: domain-entity
---

# Formalization: Compilation as Neural Route Building

## 1. Definition

Knowledge compilation turns declarative knowledge (descriptions and artifacts) into procedural knowledge (worldview and skills) that becomes part of the agent. The reverse process, decompilation, extracts tacit knowledge from the agent's worldview into a transferable form (descriptions).

Computer science analogy: a description (Pack) is the source code, the worldview is the compiled program, and learning is the compiler.

## 2. Three Directions

| Direction | From → To | Mechanism | Losses / Distinctive Features | Example |
|-------------|--------|----------|---------------------|--------|
| **Compilation** | Description → Worldview | Learning, practice, internalization | The agent adds its own context, so the result is unique | A student studies a Pack, practices, and “sees” solutions |
| **Decompilation** | Worldview → Description | Reflection, formalization, extraction | The process loses embodied, contextual, and somatic knowledge | An expert writes a book; the Knowledge Extractor identifies patterns |
| **Discovery** | Worldview → **New** knowledge | Compiled experience leads to an insight, which the agent then decompiles into a description | The agent generates new categories of thought rather than extracting existing ones | Mendeleev saw the periodic table; AlphaFold found protein structures (recombination) |

Decompilation is always **lossy** (Polanyi, 1966: “we know more than we can tell”). Discovery proceeds in the opposite direction from compilation: the worldview first generates a new insight, and the agent then decompiles it into a transferable description. AI can **recombine** existing information to find unexpected connections in data. Whether it can **generate** new categories of thought remains an open question (Q.009 in Strategy.md).

## 3. Neural-Level Correspondences

| Cognitive Level | Neural Mechanism | Recent Evidence |
|---------------------|-----------------------|-------------------|
| Knowledge | Activation of a new neural connection | Nelli et al. (2023, *Neuron*): humans can reorganize neural codes from a few examples |
| Repetition | Hebbian strengthening of a synapse | *Neuroscience & Biobehavioral Reviews* (2024): synaptic plasticity accounts for the effects of spacing, novelty, and prior knowledge |
| Compilation | Restructuring of synaptic weights (frequent use → automatic performance) | Anderson's ACT-R (1993, 2004): declarative → knowledge compilation → procedural |
| Worldview | Optimized signal routing that works under uncertainty | *Nature* (2025): the brain reuses cognitive “building blocks” and recombines them into new patterns |
| Thinking in Writing | Active strengthening of signals and creation of routes | — |

## 4. ACT-R Model: Three Stages of Compilation (Anderson, 1983, 1993, 2004)

| Stage | Characteristic | Memory Type | Analogy |
|--------|---------------|------------|----------|
| **Declarative** | Working memory holds the instructions, and the learner follows them step by step | Declarative | Interpreter (slow but flexible) |
| **Knowledge compilation** | Composition + proceduralization | Transitional | JIT compilation |
| **Procedural** | The learner performs the task automatically without relying on declarative memory | Procedural | Compiled program (fast but less flexible) |

Two mechanisms support compilation: **composition** (combining several rules into one) and **procedural strengthening** (strengthening procedures through repetition).

## 5. SECI Model (Nonaka & Takeuchi, 1995): Mapping

| SECI Mode | From → To | In Compilation Terms |
|------------|--------|----------------------|
| Socialization | Tacit → Tacit | People share a worldview by working together, without descriptions |
| **Externalization** | **Tacit → Explicit** | **Decompilation: worldview → Pack** |
| Combination | Explicit → Explicit | People organize knowledge within a Pack |
| **Internalization** | **Explicit → Tacit** | **Compilation: Pack → worldview** |

## 6. Dreyfus Model: Stages of Compilation (Dreyfus & Dreyfus, 1986)

| Stage | Type of Knowledge | Degree of Compilation |
|--------|-----------|-------------------|
| Novice | Relies entirely on explicit knowledge and follows rules | 0% — reads the Pack |
| Advanced Beginner | Recognizes situations based on experience | ~20% |
| Competent | Chooses a plan and sets priorities | ~50% — partially compiled |
| Proficient | Grasps the situation intuitively | ~80% |
| Expert | “Sees” what is right without deliberate reflection | ~100% — fully compiled |

Key takeaway: the transition from Competent to Expert is a **qualitative transformation**, not just an increase in knowledge.

## 7. Compilation in LLMs vs. Humans

| Aspect | Human | LLM |
|--------|---------|-----|
| Tacit knowledge | Three forms: codifiable knowledge, nuances, and **embodied knowledge** | Two forms, without embodied knowledge (Lu, 2025) |
| Knowledge assembly | Reorganizes knowledge from a few examples (Nelli et al., 2023) | Cannot do this without special modifications |
| Metacognition | Asymmetric (Steyvers & Peters, 2025) | Limited and symmetric |
| Compilation | Declarative → procedural (lasting change) | Parametric knowledge (fixed after training) |
| Decompilation | Partial (Polanyi: we know more than we can tell) | LLMs are beginning to help extract tacit knowledge (*Industry 5.0*, 2024) |

## 8. Key Observation

Without writing, signals remain weak and undergo pruning. Thinking in Writing does not simply record thoughts. It actively builds neural routes.

## 9. Implications for the Platform

| Component | Role in the Compilation Model |
|-----------|-------------------------|
| **Pack** | Source code: knowledge in a transferable form |
| **Bot (Feed)** | Compiler: delivers Pack excerpts in the right order for the learner's context |
| **Digital Twin** | Shows what the learner has and has not compiled |
| **Evaluator (I8)** | Checks compilation quality using Bloom's taxonomy: Can the learner remember, apply, or create? |
| **Knowledge Extractor** | Decompiler: extracts transferable knowledge from the expert's worldview |

## 10. Bibliography (Recent Sources)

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

