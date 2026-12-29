---
created: 2026-03-27
epistemic_stage: hypothesis
id: PD.FORM.081
related:
  consumed_by:
  - MIM.SOP.001
  - PD.FORM.080
  refines:
  - PD.FORM.002
  uses:
  - PD.FORM.001
  - PD.FORM.022
  - PD.FORM.042
status: draft
summary: Projection of six development directions (FORM.002) onto five thematic areas
  of the Personal Development (LR) program. An area answers “What develops?” and is
  distinct from a practice context in FORM.082.
trust:
  F: 3
  G: domain
  R: 0.5
type: domain-entity
updated: 2026-08-25
---

# Formalization: Five Application Areas of the LR Program

## 1. Purpose

This document maps six development directions (PD.FORM.002) to five areas for the LR program.

**Why:** The LR program develops two objects: worldview and mastery (PD.FORM.001 §5.1). The areas are **thematic projections of the content** that the Diagnostician uses to pinpoint the gap: what exactly needs to develop? The contexts in FORM.082 answer a different question: in what life situation does the practice take place? The Tailor (MIM.SOP.001) selects the area with the largest gap, then the type of intervention (worldview or mastery), and separately selects the practice context.

**Invariant:** area ≠ context. “Tools” or “Organism” describes what changes. “Self-Development,” “Work,” or “Leisure” describes the situation in which the person practices and tests the change.

**Comparison with other projections:**
- PD.FORM.079: 6 directions → 3 attention objects (for stages 1–2, in the level 1 UI)
- PD.FORM.081 (this document): 6 directions → 5 areas (for the LR program, without the redundant direction)

## 2. Why Five, Not Six

The projection drops the “Skills and Mastery” direction (FORM.002 §3.2) because it is redundant:

- **Method = knowledge (discipline) + tool.** Knowledge belongs in the “Knowledge” area. The tool belongs in the “Tools” area.
- **A skill reflects how well a person has mastered a method.** It is a characteristic (Characteristic Space, FPF C.2.2a), not an area.
- The content of the “Skills” direction (eight practices, rhythm, and work products) falls under “Knowledge” and “Tools.”

FORM.002 stays unchanged and remains the source of truth for the directions. FORM.081 provides a projection for a specific consumer: the LR program.

## 3. Five Areas

| # | Area | What it covers | From FORM.002 |
|---|---------|------------|-------------|
| 1 | **Knowledge** | Concepts, distinctions, theories, and method descriptions. Material to compile into a worldview (PD.FORM.042) | §3.1 World Models + part of §3.2 (disciplines) |
| 2 | **Tools** (development of the exobody: media + information content; the usual configuration is the exocortex) | IWE, exocortex, pipeline, and AI agents. Extends human capabilities by functioning as both an exo-organism and an exopersonality | §3.4 Exocortex + part of §3.2 (tools) |
| 3 | **Constraints** | States (Chaos / Ceiling / Pivot / Growth), triggers, bottlenecks, and dependencies | §3.3 Constraints |
| 4 | **Environment** | Social environment, culture, relationships, scope of vision, and surrounding systems | §3.5 Environment |
| 5 | **Organism** | Resource base: sleep, movement, recovery, and energy | §3.6 Organism |

## 4. Two Objects × Five Areas

In each area, the learner develops both objects (PD.FORM.001 §5.1):

| Area | Worldview (machine code) | Mastery (runtime) |
|---------|------------------------------|----------------------|
| **Knowledge** | Memes, compiled distinctions, and conceptual frameworks | Thinking in Writing, systematic reading, and refactoring assumptions |
| **Tools** | “IWE is an environment, not a set of tools” becomes automatic | Setting up and using the pipeline and IWE |
| **Constraints** | “Setbacks are normal. The skill is getting back on track” becomes automatic | Pausing, breaking things down, and breaking loops |
| **Environment** | A scope of vision that includes “us and the world,” and awareness of surrounding systems | Environment Formation (conscious shaping of one's social surroundings) and passing on culture |
| **Organism** | “Resources are a foundation, not a luxury” becomes automatic | Progression through methods and keeping a routine |

## 5. Leading Areas by Stage

| Transition | Leading areas | Key shift |
|---------|----------------|----------------|
| 1→2 (Sporadic → Practitioner) | Knowledge + Organism | “I do not see the point” → “This is interesting...” |
| 2→3 (Practitioner → Systematic) | Tools + Constraints | “I am trying it out” → “I do it every day” |
| 3→4 (Systematic → Disciplined) | Knowledge + Constraints + Environment | “I follow the process” → “I chart my own path” |
| 4→5 (Disciplined → Proactive) | Environment + Knowledge | “I chart my own path” → “We are changing the world” |

## 6. Consumers

| Consumer | What it uses |
|-------------|-----------|
| **Tailor** (MIM.SOP.001) | Step 3: select the area with the largest gap and the type of intervention (worldview or mastery) |
| **Diagnostician** | Gap report across five areas instead of six directions |
| **FORM.080** | Norms: 5 stages × 5 areas × 2 objects |
| **MCP tool** | `get_profile_by_areas()` [ARCHIVED]: aggregates digital twin data across five areas → 3_derived.profile_by_areas |

## 7. Related Documents

- [PD.FORM.002 Six Directions of Self-Development](PD.FORM.002-development-directions.md)
- [PD.FORM.079 Three Attention Objects for Beginners](PD.FORM.079-three-attention-objects-beginner.md)
- [PD.FORM.082 Three Lifestyle Development Contexts](PD.FORM.082-three-lifestyle-contexts.md) — a separate axis: “Where and when do I practice?”
- [PD.FORM.001 Development Programs](PD.FORM.001-development-programs.md)
- [PD.FORM.022 Worldview Structure](PD.FORM.022-worldview-structure.md)
- [PD.FORM.042 Compilation](PD.FORM.042-compilation-as-neural-route-building.md)

> On 17 December 2026, the pack author decided to assess caliber by what a person creates and therefore named the worldview parameter “scope of vision” (field of vision: PD.METHOD.086, Caliber Lens).

