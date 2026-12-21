---
created: 2026-03-11
epistemic_stage: formed
id: PD.FORM.054
related:
  uses:
  - PD.FORM.018
  - PD.D.044
  - PD.D.085
status: active
subtype: formalization
summary: 'Agent Operation Model: receive information → make a decision → act; agent
  = organism + Mastery'
type: domain-entity
---

# Formalization: Agent Operation Model (3 Steps)

## 1. Definition

An agent operates in three steps: it receives information, makes a decision based on its world model and self-model, and acts in the real world. Agent = organism (hardware) + Mastery (software). Context, state, and Emotions form the execution environment in which the agent applies its Mastery.

## 2. Structure

### 2.1 Three Steps of Agent Operation

| # | Step | Input | Output |
|---|-----|------|-------|
| 1 | Receive information | Signals from the Environment | Data for the world model |
| 2 | Make a decision | World model + self-model | Selected action |
| 3 | Act in the real world | Decision | Change in the Environment → new signals |

### 2.2 Agent Components

| Component | Analogy | What it includes |
|-----------|----------|-------------|
| Organism (hardware) | Physical body | Brain, nervous system, body |
| Mastery (software) | Programs | Skills, Knowledge, models |
| Execution environment | Execution context | State, Emotions, context |

Decision quality depends on how complete and accurate the world model is and how well calibrated the self-model is. The execution environment affects performance but does not change what the agent has mastered.

## 3. Related Documents

- [PD.FORM.018](./PD.FORM.018-agent-model.md) — agent model
- [PD.D.044](../../01-domain-contract/01B-distinctions.md#d044) — Distinction: organism versus Mastery
- [PD.D.085](../../01-domain-contract/01B-distinctions.md#d085) — Distinction: state versus context

