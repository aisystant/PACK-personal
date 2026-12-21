---
created: 2026-03-28
epistemic_stage: hypothesis
id: PD.FORM.082
related:
  consumed_by:
  - MIM.SOP.001
  - PD.FORM.080
  - PD.CAT.002
  refines:
  - PD.FORM.002
  - PD.FORM.081
  uses:
  - PD.FORM.001
  - PD.FORM.003
  - PD.FORM.042
status: draft
summary: 'Three Lifestyle Development Contexts: Self-Development, Work, and Leisure.
  These contexts replace the 29-rung ladder. Includes a dependency graph and a mapping
  to learner stages.'
trust:
  F: 3
  G: domain
  R: 0.5
type: domain-entity
updated: 2026-08-25
---

# Formalization: Three Lifestyle Development Contexts

## 1. Purpose

Development happens outside study as well. A person acts in **three contexts**, and in each context they develop both their worldview and their Mastery (PD.FORM.001 §5.1).

**Why it matters:** The Tailor (MIM.SOP.001) selects not only the area (FORM.081) and the type of intervention (worldview or Mastery), but also the **context** in which the learner practices. Without a context, the learner does not know when or where to do the assignment.

**What it replaces:** The three contexts **fully replace** the 29-rung ladder described in the July 2025 post “Ladder of Methods.” Each rung is a specific Practice within one of the contexts. There is no need for a separate ladder Artifact.

## 2. Three Contexts

| # | Context | What the person does | Target state | Methods (source of truth) |
|---|---------|----------------------|--------------|---------------------------|
| 1 | **Self-Development** | Builds Mastery by studying, reading, writing, and reflecting | New Competency (can-do) | 8 Practices: METHOD.001, METHOD.003–009 |
| 2 | **Work** | Applies Mastery by creating Work Products | Work Product, contribution | 14 elements of the work culture (DP.M.008) |
| 3 | **Leisure and Recovery** | Replenishes resources and has new experiences | A rested body and lasting memories | 10 leisure Practices (PD.CAT.002); managed through METHOD.006 from the Self-Development list |

**Knowledge** (the LR program, guides, and Packs) is not a fourth context. It is **content** that the learner encounters in Self-Development and compiles through Practice in all three contexts.

**Single list of eight Self-Development Methods:** METHOD.001, METHOD.003, METHOD.004, METHOD.005, METHOD.006, METHOD.007, METHOD.008, METHOD.009. METHOD.002 described the learner's meta-method for learning. It was not a ninth Practice in the Mastery catalog PD.CAT.003. The catalog dropped it on 15 December 2026 and documented recall Practice separately in METHOD.087.

## 3. Dependency Graph

```
Leisure and Recovery
  │  (without reserves, there is no energy for study)
  ▼
Self-Development
  │  (without Mastery, there is nothing to apply)
  ▼
Work
  │  (Work reveals sources of Dissatisfaction)
  └──▶ Strategizing ──▶ new cycle
```

**Consequences:**
- A bottleneck in Leisure → lapses in Self-Development → declining Work quality
- A bottleneck in Self-Development → stagnation in Work (the person keeps doing the same things)
- A bottleneck in Work → no results → falling motivation → the cycle stops

**Diagnosing bottlenecks** (Source: “Three Streams,” systemsworld.club/31419):

| Symptom | Bottleneck in |
|---------|---------------|
| I start a lot but have little to show for it | Work |
| I read a lot, but my thinking is fuzzy and I cannot explain what I read | Self-Development |
| I cannot remember the week. Life feels dull, and nothing stands out | Leisure (experiences) |
| I lose focus, feel foggy, or get tired for no apparent reason | Leisure (energy) |

## 4. Context 1: Self-Development

**What it covers:** Building Mastery through eight learner Practices.

| Layer | Practices | When to start |
|-------|-----------|---------------|
| 0 (foundation) | Time Tracking (METHOD.001) + Strategizing (METHOD.008) | Stage 1 |
| 1 (Infrastructure) | Planning (METHOD.009) + Leisure Planning (METHOD.006) | Stages 1–2 |
| 2 (pipeline) | Systematic Reading (METHOD.003) → Thinking Through Writing (METHOD.004) → Thinking Through Verbalization (METHOD.005) | Stages 2–3 |
| 3 (Environment) | Shaping Your Surroundings (METHOD.007) | Stages 3–4 |

**The layers follow a deliberate order.** Each successive layer builds on the previous one:
- Without Time Tracking (layer 0), the learner does not know where their time goes and cannot plan (layer 1).
- Without reading (layer 2), the learner has nothing to write about, so Thinking Through Writing stalls.
- Without writing, the learner has nothing to articulate, so verbalization stays superficial.

**Connection to FORM.081 (Five Development Areas):** Self-Development mainly involves Knowledge and Tools, but it also touches other areas. Strategizing addresses Constraints, and Shaping Your Surroundings addresses Surroundings.

## 5. Context 2: Work

**What it covers:** Applying Mastery through the work culture.

The IWE work culture has 14 elements (DP.M.008), including Work Rhythm (ORZ), the planning cascade, tracking, Capture, the Architecture Gate, and Exoskeleton Mode.

**Key point:** Work is not separate from development. It is the context in which the learner tests their Mastery. Without Work, Mastery remains theoretical (FAIL.055: Knowledge Without Compilation).

**For learners at every stage:** From day one, Work includes a real personal project tied to a Dissatisfaction. At stages 1–3, the project is small, safe, and reversible. The learner checks the result in the physical world without taking on high stakes. At stages 4–5, the project grows in scope, duration, and responsibility. What changes is the scale, not when project Practice begins.

## 6. Context 3: Leisure and Recovery

**What it covers:** Two substreams.

| Substream | Practices | Purpose |
|-----------|-----------|---------|
| **Energy** | Sleep, nutrition, self-regulation, movement, quiet time and unplugging, health checkups | Replenish physical and mental resources |
| **Experiences** | Replacing pleasures, microadventures, travel and a change of setting, recording experiences | Add meaning and memories to life |

**Management:** Leisure Planning (METHOD.006) belongs to context 1 (Self-Development), but it manages context 3 (Leisure). The guiding principle is to plan leisure Practices at every time scale: hour, day, week, month, and year.

**Time-Scale Rule:** Over shorter periods, **Energy** (physical recovery) takes priority. Over longer periods, **Experiences** (meaning and memories) take priority.

| Time scale | Dominant substream | Examples | What goes wrong without it |
|------------|--------------------|----------|---------------------------|
| Minutes to hours | **Energy** | A break between Pomodoro intervals, a walk, a breathing exercise | Fatigue builds up by evening |
| Day | **Energy** + Experiences | Sleep, movement, dinner with loved ones | Chronic fatigue, a dull day |
| Week | Energy + **Experiences** | An outing, a new route, sports, theater | “I cannot remember the week” |
| Month to quarter | **Experiences** | A trip, an event, a new hobby, seasonal rotation | Leisure loses its appeal through hedonic adaptation |
| Year to lifetime | **Experiences** | A major adventure, something to do at least once, a health checkup | “Life is passing me by” |

**Consequence:** A person who pays attention only to sleep and breaks (Energy) but does not plan Experiences on a weekly or longer time scale gets enough sleep, yet life feels dull. Conversely, one memorable vacation a year does not make up for daily exhaustion.

**Leisure Practices Catalog:** PD.CAT.002 lists 10 Practices with can-do statements, bottleneck diagnostics, and a mapping to learner stages.

## 7. Mapping to Learner Stages (FORM.003)

| Stage | Leading context | What happens |
|-------|-----------------|--------------|
| 1 → 2 (Casual → Practitioner) | **Leisure** + Self-Development + Work | The learner stabilizes their resources, starts their first Practices, and takes on a safe personal project with an observable result from day one. |
| 2 → 3 (Practitioner → Systematic) | **Self-Development** | The pipeline is running: reading → writing → planning. Leisure supports it. |
| 3 → 4 (Systematic → Disciplined) | **Self-Development** + Work | Strategizing connects study to projects. Work is the context for testing Mastery. |
| 4 → 5 (Disciplined → Proactive) | **Work** + Leisure | The learner works on real projects. Leisure becomes part of their lifestyle, not just a way to get by. Formal confirmation requires passing the full three-part gate in PD.FORM.089/.093. |

**Principle:** Project work starts on day one at every stage. At early stages, it takes up a small share of the learner's effort, and the stakes are low. The focus stays on Leisure (stabilizing resources) and Self-Development (building the pipeline). At later stages, Work grows in scope and Leisure matures to include Experiences, not just Energy.

## 8. How the Three Contexts Replace the 29-Rung Ladder

The “Ladder of Methods” post from July 2025 listed 29 supporting Practices grouped by rung, from sleep to health checkups. Each rung is a specific Practice within one of the three contexts:

| Former ladder group | Context | Where it now appears |
|---------------------|---------|----------------------|
| Sleep, nutrition, movement, health checkups | Leisure → Energy | PD.CAT.002 |
| Replacing pleasures, microadventures | Leisure → Experiences | PD.CAT.002 |
| Time Tracking, reading, writing, verbalization, Leisure Planning, Shaping Your Surroundings, Strategizing, Planning | Self-Development | Single list: METHOD.001, METHOD.003–009 |
| Work Rhythm (ORZ), planning cascade, Capture | Work | DP.M.008 |

**There is no need for a separate ladder Artifact.** The three contexts and the catalogs (METHOD, CAT.002, DP.M.008) cover all of its content.

## 9. Canonical Evolution Loop (B.4) Across Contexts

| # | Input | Action | Context |
|---|-------|--------|---------|
| 1 | Learner at stage N | **Observe:** Assess the Digital Twin against the standards for the Five Development Areas | — |
| 2 | Gap Report | **Refine:** The Tailor selects the area with the largest gap → intervention type → **context** → catalog item | — |
| 3 | Assignment | **Operate:** The learner completes the Adaptive Daily Assignment (ADI) in the specified context | Self-Development / Work / Leisure |
| 4 | Result | **Deploy:** The Diagnostician validates the result → updates the Digital Twin → checks the gate | — |

At Step 2, the Tailor selects (1) the area (FORM.081), (2) the intervention type (worldview or Mastery), and (3) the **context** (FORM.082). The Tailor then selects a specific item from that context's catalog.

## 10. Consumers

| Consumer | What it uses |
|----------|--------------|
| **Tailor** (MIM.SOP.001) | Step 2: select a context and an item from its catalog |
| **Diagnostician** | Diagnose bottlenecks across the three contexts using the symptom table in §3 |
| **Program v3** | Map Phases to contexts: stage → leading context → available items |
| **FORM.080** | Standards for each context: hours per week by context and stage |

## 11. Related Documents

- [PD.FORM.081 Five Development Areas](PD.FORM.081-five-development-areas.md) — areas and contexts are independent. The area tells you where the gap is; the context tells you when to practice.
- [PD.FORM.002 Six Development Directions](PD.FORM.002-development-directions.md)
- [PD.FORM.003 Learner Stages](PD.FORM.003-learner-maturity.md)
- [PD.CAT.001 Meme Catalog](../catalogs/PD.CAT.001-memes-catalog.md) — maps memes to contexts
- [PD.CAT.002 Leisure Practices Catalog](../catalogs/PD.CAT.002-leisure-practices.md) — the catalog for context 3
- [PD.FORM.042 Compilation](PD.FORM.042-compilation-as-neural-route-building.md) — the mechanism that turns Knowledge into worldview

