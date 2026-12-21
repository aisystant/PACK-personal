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
summary: Projection of six development directions (FORM.002) into five thematic areas
  of the Personal Development Program. An area answers the question "What develops?"
  and is distinct from a practice context in FORM.082.
trust:
  F: 3
  G: domain
  R: 0.5
type: domain-entity
updated: 2026-08-25
---

# Formalization: Five Application Areas of the Personal Development Program

## 1. Purpose

This document projects six development directions (PD.FORM.002) into five areas for the Personal Development Program.

**Why:** The Personal Development Program develops two objects: worldview and Mastery (PD.FORM.001 §5.1). The areas are **thematic projections of the content**. The Diagnostician uses them to pinpoint a gap in what develops. The contexts in FORM.082 answer a different question: in what life situation does Practice take place? The Tailor (MIM.SOP.001) selects the area with the largest GAP, then the intervention type (worldview or Mastery), and selects the practice context separately.

**Invariant:** Area ≠ context. "Tools" and "Organism" describe what changes. "Self-Development," "Work," and "Leisure" describe where people practice and verify the change.

**Analogy with other projections:**
- PD.FORM.079: six directions → three attention objects (for stages 1–2, level 1 UI)
- PD.FORM.081 (this document): six directions → five areas (for the Personal Development Program, without the redundant direction)

## 2. Why Five, Not Six

The "Skills and Mastery" direction (FORM.002 §3.2) is redundant:

- **Method = Knowledge (Discipline) + tool.** Knowledge belongs in the "Knowledge" area. The tool belongs in the "Tools" area.
- **A Skill measures how well someone has mastered a Method.** It is a characteristic (Characteristic Space, FPF C.2.2a), not an area.
- The "Skills" content (eight practices, rhythm, and Work Products) falls into the "Knowledge" and "Tools" areas.

FORM.002 remains unchanged and serves as the source of truth for the directions. FORM.081 is a Projection for a specific consumer: the Personal Development Program.

## 3. Five Areas

| # | Area | What It Covers | From FORM.002 |
|---|------|----------------|---------------|
| 1 | **Knowledge** | Concepts, Distinctions, theories, and Method descriptions. Material to compile into a worldview (PD.FORM.042) | §3.1 World Models + part of §3.2 (Disciplines) |
| 2 | **Tools** (exobody development: carriers and information content; the usual configuration is the exocortex) | IWE, the exocortex, the pipeline, and AI agents. These extend human capabilities and function as an exo-organism and an exo-personality | §3.4 Exocortex + part of §3.2 (tools) |
| 3 | **Constraints** | States (Chaos / Ceiling / Pivot / Growth), triggers, bottlenecks, and dependencies | §3.3 Constraints |
| 4 | **Surroundings** | Social Environment, culture, relationships, scope of vision, and surrounding Systems | §3.5 Surroundings |
| 5 | **Organism** | Resource base: sleep, movement, recovery, and energy | §3.6 Organism |

## 4. Two Objects × Five Areas

Both objects develop in each area (PD.FORM.001 §5.1):

| Area | Worldview (Machine Code) | Mastery (Runtime) |
|------|--------------------------|-------------------|
| **Knowledge** | Memes, compiled Distinctions, and a conceptual toolkit | Thinking through writing, systematic reading, and Refactoring Assumptions |
| **Tools** | "IWE is an Environment, not a set of tools" becomes automatic | Setting up and using the pipeline and IWE |
| **Constraints** | "Setbacks are normal; getting back on track is the Skill" becomes automatic | Pausing, breaking things down, and breaking loops |
| **Surroundings** | Scope of vision: seeing "us and the world" and the Systems around us | Shaping the Environment and passing on culture |
| **Organism** | "Resources are a foundation, not a luxury" becomes automatic | Method ladder and regimen |

## 5. Leading Areas by Stage

| Transition | Leading Areas | Key Shift |
|------------|---------------|-----------|
| 1→2 (Casual → Practitioner) | Knowledge + Organism | "I do not see the point" → "This is interesting..." |
| 2→3 (Practitioner → Systematic) | Tools + Constraints | "I am trying it" → "I do it every day" |
| 3→4 (Systematic → Disciplined) | Knowledge + Constraints + Surroundings | "I follow the process" → "I build my own path" |
| 4→5 (Disciplined → Proactive) | Surroundings + Knowledge | "I build my own path" → "We are changing the world" |

## 6. Consumers

| Consumer | What It Uses |
|----------|--------------|
| **Tailor** (MIM.SOP.001) | Step 3: select the area with the largest GAP and the intervention type (worldview or Mastery) |
| **Diagnostician** | GAP report for five areas instead of six directions |
| **FORM.080** | Norms: five stages × five areas × two objects |
| **MCP tool** | `get_profile_by_areas()` [ARCHIVED]: digital twin aggregation across five areas → 3_derived.profile_by_areas |

## 7. Related Documents

- [PD.FORM.002 Six Self-Development Directions](PD.FORM.002-development-directions.md)
- [PD.FORM.079 Three Attention Objects for Beginners](PD.FORM.079-three-attention-objects-beginner.md)
- [PD.FORM.082 Three Lifestyle Development Contexts](PD.FORM.082-three-lifestyle-contexts.md) — the independent axis of where and when to practice
- [PD.FORM.001 Development Programs](PD.FORM.001-development-programs.md)
- [PD.FORM.022 Worldview Structure](PD.FORM.022-worldview-structure.md)
- [PD.FORM.042 Compilation](PD.FORM.042-compilation-as-neural-route-building.md)

> On 17 December 2026, the pack author named the worldview parameter "scope of vision" because caliber is measured by what a person creates. For field of vision, see Caliber Lens (PD.METHOD.086).

