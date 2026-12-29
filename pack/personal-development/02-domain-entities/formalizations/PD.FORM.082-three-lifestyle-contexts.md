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
summary: '"Three Lifestyle Development Contexts: self-development, work, and leisure.
  They replace the 29-stage ladder. Includes a dependency graph and a mapping to learner
  stages."'
trust:
  F: 3
  G: domain
  R: 0.5
type: domain-entity
updated: 2026-08-25
---

# Formalization: Three Lifestyle Development Contexts

## 1. Purpose

Development happens outside study as well. A person acts in **three contexts**. In each one, they develop both their worldview and their mastery (PD.FORM.001 §5.1).

**Why it matters:** The Tailor (MIM.SOP.001) selects the area (FORM.081), the target of the intervention (worldview or mastery), and the **context** in which the learner practices. Without a context, the learner does not know when or where to do the assignment.

**What this replaces:** The three contexts **fully absorb** the 29-stage ladder (the July 2025 post “Method Ladder”). Each of the 29 stages is a specific practice in one of the contexts. There is no need for a separate ladder artifact.

## 2. Three contexts

| # | Context | What the person does | Target state | Methods (source of truth) |
|---|----------|-------------------|-------------------|--------------------------|
| 1 | **Self-development** | Builds mastery: studies, reads, writes, and reflects | New competency (can-do) | 8 practices: METHOD.001, METHOD.003–009 |
| 2 | **Work** | Applies mastery: creates work products | A work product and a contribution | 14 elements of work culture (DP.M.008) |
| 3 | **Leisure and recovery** | Restores resources and has new experiences | A rested body and lasting memories | 10 leisure practices (PD.CAT.002); METHOD.006 from the self-development list guides their organization |

**Knowledge** from the Personal Development (LR) program, guides, and packs is not a fourth context. It is **content** that learners encounter in self-development and compile through practice in all three contexts.

**Single list of eight self-development methods:** METHOD.001, METHOD.003, METHOD.004, METHOD.005, METHOD.006, METHOD.007, METHOD.008, METHOD.009. METHOD.002 described a meta-method for learner study. It was not a ninth practice in the PD.CAT.003 mastery catalog. The catalog dropped it on 15 December 2026 and lists retrieval practice separately under METHOD.087.

## 3. Dependency graph

```
Leisure and recovery
  │  (without recovery, there is no energy to study)
  ▼
Self-development
  │  (without mastery, there is nothing to apply)
  ▼
Work
  │  (work reveals dissatisfactions)
  └──▶ Strategizing ──▶ new cycle
```

**Consequences:**
- A bottleneck in leisure → disruptions in self-development → decline in work
- A bottleneck in self-development → stagnation at work (the person keeps doing the same things)
- A bottleneck in work → no results → falling motivation → the cycle stops

**Diagnosing bottlenecks** (source: the post “Three Streams”, systemsworld.club/31419):

| Symptom | Bottleneck in |
|---------|---------|
| I start a lot but get few results | Work |
| I read a lot, but my thinking is fuzzy and I cannot explain what I read | Self-development |
| I cannot remember the week. Life feels dull, and nothing stands out | Leisure (experiences) |
| Lapses in attention, brain fog, and unexplained fatigue | Leisure (energy) |

## 4. Context 1: Self-development

**What it includes:** Building mastery through eight learner practices.

| Layer | Practices | When to start |
|------|----------|----------------|
| 0 (foundation) | Time Accounting (METHOD.001) + Strategizing (METHOD.008) | Stage 1 |
| 1 (infrastructure) | Planning (METHOD.009) + Leisure Organization (echeloned leisure) (METHOD.006) | Stages 1–2 |
| 2 (pipeline) | Systematic Slow Reading (METHOD.003) → Thinking in Writing (METHOD.004) → Thinking by Speaking (METHOD.005) | Stages 2–3 |
| 3 (environment) | Environment Formation (conscious shaping of one's social surroundings) (METHOD.007) | Stages 3–4 |

**The order matters.** Each layer builds on the previous one:
- Without time accounting (layer 0), the learner does not know where their time goes → they cannot plan (layer 1)
- Without reading (layer 2), the learner has nothing to write about → thinking in writing stalls
- Without writing, the learner has nothing to think through aloud → thinking by speaking stays superficial

**Relation to FORM.081 (five areas):** Self-development mainly involves the “Knowledge” and “Tools” areas, but it also reaches others. Strategizing addresses “Constraints”, and Environment Formation addresses “Environment”.

## 5. Context 2: Work

**What it includes:** Applying mastery through work culture.

The 14 elements of IWE work culture (DP.M.008) include the Work Rhythm (ORZ), the planning cascade, tracking, Capture, the Architecture Gate, and exoskeleton mode.

**Key point:** Work is not separate from development. It is the context in which the learner tests their mastery. Without work, mastery remains theoretical (FAIL.055: Knowledge Without Compilation).

**For learners at any stage:** Work includes a real personal project tied to a dissatisfaction from day one. At stages 1–3, the project is small, safe, and reversible. The learner checks the result in the physical world without taking on high stakes. At stages 4–5, the project grows in scope, duration, and responsibility. What changes is the scale, not when project practice begins.

## 6. Context 3: Leisure and recovery

**What it includes:** Two substreams.

| Substream | Practices | Purpose |
|----------|----------|------------|
| **Energy** | Sleep, nutrition, self-regulation, movement, quiet time and disconnecting, health checkups | Restore physical and mental resources |
| **Experiences** | Replacing sources of pleasure, micro-adventures, travel and changes of scenery, recording experiences | Give life meaning and create memories |

**Management:** METHOD.006 (Leisure Organization (echeloned leisure)) belongs to group 1 (self-development), but it manages context 3 (leisure). Echeloned leisure means organizing leisure practices at every timescale: hour, day, week, month, and year.

**How priorities shift with timescale:** At shorter timescales, **energy** takes priority (physical recovery). At longer timescales, **experiences** take priority (meaning and memories).

| Timescale | Dominant substream | Examples | What goes wrong without it |
|---------|----------------------|---------|----------------------|
| Minutes to hours | **Energy** | A break between pomodoros, a walk, breathing exercises | Fatigue builds up by evening |
| Day | **Energy** + experiences | Sleep, movement, dinner with loved ones | Chronic fatigue and dull days |
| Week | Energy + **experiences** | An outing, a new route, sports, theater | “I cannot remember the week” |
| Month to quarter | **Experiences** | A trip, an event, a new hobby, rotating activities by season | Leisure loses its appeal (hedonic adaptation) |
| Year to lifetime | **Experiences** | A big adventure, something to do at least once, a health checkup | “Life is passing me by” |

**Consequence:** A person who gets enough sleep and takes breaks (energy) but does not plan experiences a week or more ahead can be well rested and still find life dull. Conversely, a memorable vacation once a year does not make up for daily exhaustion.

**Catalog of leisure practices:** PD.CAT.002 (10 practices with can-do criteria, bottleneck diagnostics, and a mapping to learner stages).

## 7. Mapping to learner stages (FORM.003)

| Stage | Primary context | What happens |
|---------|-----------------|----------------|
| 1 → 2 (Occasional → Practitioner) | **Leisure** + self-development + work | The learner stabilizes their resources and begins their first practices and a safe personal project with an observable result from day one |
| 2 → 3 (Practitioner → Systematic) | **Self-development** | The learner starts the pipeline: reading → writing → planning. Leisure supports it |
| 3 → 4 (Systematic → Disciplined) | **Self-development** + work | Strategizing connects study to projects. The learner tests their mastery at work |
| 4 → 5 (Disciplined → Proactive) | **Work** + leisure | The learner works on real projects. Leisure becomes part of their lifestyle, not just a way to get by. Formal confirmation requires passing all three checks in PD.FORM.089/.093 |

**Principle:** Project work starts on day one at every stage. At early stages, projects take up a small share of the learner's activity and have low stakes. The focus stays on leisure (stabilizing resources) and self-development (building the pipeline). At later stages, work grows in scope, and leisure matures to include experiences as well as recovery.

## 8. How the three contexts absorb the 29-stage ladder

The Method Ladder (July 2025 post) contained 29 supporting practices grouped into “stages”, from sleep to health checkups. Each of the 29 stages corresponds to a specific practice in one of the three contexts:

| Former ladder group | Context | Where to find it |
|------------------------|----------|-------------|
| Sleep, nutrition, movement, health checkups | Leisure → Energy | PD.CAT.002 |
| Replacing sources of pleasure, micro-adventures | Leisure → Experiences | PD.CAT.002 |
| Time accounting, reading, writing, speaking, leisure organization, environment formation, strategizing, planning | Self-development | Single list: METHOD.001, METHOD.003–009 |
| Work Rhythm (ORZ), planning cascade, Capture | Work | DP.M.008 |

**There is no need for a separate ladder artifact.** The three contexts and their catalogs (METHOD, CAT.002, DP.M.008) cover all the content.

## 9. Canonical cycle (B.4 Canonical Evolution Loop) across contexts

| # | Input | Action | Context |
|---|------|----------|----------|
| 1 | Learner at stage N | **Observe:** Assess the digital twin against standards across five areas | — |
| 2 | Gap report | **Refine:** The Tailor selects the area with the largest gap → type → **context** → catalog item | — |
| 3 | Assignment | **Operate:** The learner completes the assignment in a specific context (ADI) | Self-development / Work / Leisure |
| 4 | Result | **Deploy:** The Diagnostician validates the result → updates the digital twin → checks the gate criteria | — |

At step 2, the Tailor selects (1) the area (FORM.081), (2) the target (worldview or mastery), and (3) the **context** (FORM.082). The Tailor then selects a specific item from that context's catalog.

## 10. Consumers

| Consumer | What it uses |
|-------------|-----------|
| **Tailor** (MIM.SOP.001) | Step 2: selection of the context and an item from its catalog |
| **Diagnostician** | Bottleneck diagnostics for the three contexts (symptom table in §3) |
| **Program v3** | Mapping of phases to contexts: stage → primary context → available items |
| **FORM.080** | Standards by context (hours per week in each context at each stage) |

## 11. Related documents

- [PD.FORM.081 Five development areas](PD.FORM.081-five-development-areas.md) — areas and contexts are independent: the area tells you where the gap is, and the context tells you when to practice
- [PD.FORM.002 Six development directions](PD.FORM.002-development-directions.md)
- [PD.FORM.003 Learner stages](PD.FORM.003-learner-maturity.md)
- [PD.CAT.001 Meme catalog](../catalogs/PD.CAT.001-memes-catalog.md) — maps memes to contexts
- [PD.CAT.002 Leisure practices](../catalogs/PD.CAT.002-leisure-practices.md) — catalog for context 3
- [PD.FORM.042 Compilation](PD.FORM.042-compilation-as-neural-route-building.md) — how knowledge becomes part of a worldview

